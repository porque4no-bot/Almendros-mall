# Almendros Mall Berlin — Documento de Contexto Completo

> Este documento describe la arquitectura completa del sistema de gestión de obra para cimentación profunda (caissons) del proyecto Almendros Mall Berlin. Está diseñado para que una IA pueda entender la estructura, lógica y restricciones del proyecto sin necesidad de leer cada archivo.

---

## 1. VISIÓN GENERAL

**Almendros Mall Berlin** es una aplicación web para gestionar la construcción de 26 caissons de cimentación profunda. Permite:

- **Registro diario** de avance por caisson (excavación, anillos, armado, vaciado, remate)
- **Simulación de cronograma** con algoritmo día-a-día que respeta restricciones reales
- **Análisis Monte Carlo** para estimación probabilística de fecha de finalización
- **Planificación de materiales** (cemento, mixto, piedra, acero) con entregas JIT
- **Gestión de cuadrillas** (parejas de excavación)
- **Línea Base** para comparar plan vs ejecución real
- **Exportación Excel** profesional con Gantt visual y KPIs
- **Incidencias** (bloqueos por roca, etc.)

---

## 2. STACK TECNOLÓGICO

| Componente | Tecnología |
|---|---|
| Frontend | React 18.2 + Vite 5 |
| Estilos | Tailwind CSS 3.3 (tema oscuro) |
| Backend | Firebase (Auth + Firestore) |
| Iconos | Lucide React |
| Excel | ExcelJS 4.4 + FileSaver |
| Hosting | GitHub → build manual (`npm run build`) |

---

## 3. ESTRUCTURA DE ARCHIVOS

```
src/
├── App.jsx                          # Componente principal, estado global
├── main.jsx                         # Entry point React
├── index.css                        # Tailwind + estilos globales
│
├── config/
│   └── firebase.js                  # Configuración Firebase (apiKey, etc.)
│
├── context/
│   └── AuthContext.jsx              # Autenticación (Google + email/password)
│
├── data/
│   └── constants.js                 # Geometría caissons, coordenadas, items de facturación
│
├── hooks/
│   ├── useFirebaseData.js           # Sync real-time con Firestore
│   └── useSimulation.js             # Hook wrapper del motor de simulación + Monte Carlo
│
├── utils/
│   ├── caissonUtils.js              # Cálculos de estado por caisson (calcC, defEntry)
│   ├── exportGanttExcel.js          # Exportación Excel con ExcelJS
│   └── engine/
│       ├── simulation.js            # ★ MOTOR PRINCIPAL — simulación día a día
│       ├── calendar.js              # Calendario laboral colombiano 2026
│       ├── config.js                # Secuencia, geometría, rendimientos, estado base
│       ├── quantities.js            # Volumetría y dosificación por caisson
│       └── procurement.js           # Planificación de pedidos de materiales
│
├── components/
│   ├── auth/
│   │   └── Login.jsx                # Pantalla de login/registro
│   ├── layout/
│   │   └── Header.jsx               # Barra superior con tabs y controles
│   ├── dashboard/
│   │   └── DashboardKPIs.jsx        # Tarjetas KPI del dashboard
│   ├── charts/
│   │   └── ProgressChart.jsx        # Gráfico de avance histórico
│   ├── caissons/
│   │   ├── InteractiveMap.jsx       # Mapa interactivo de planta
│   │   ├── CaissonDetailPanel.jsx   # Panel lateral de edición por caisson
│   │   ├── CaissonTable.jsx         # Tabla resumen de todos los caissons
│   │   └── IncidenciasPanel.jsx     # Gestión de incidencias/bloqueos
│   ├── modules/
│   │   ├── ProgramacionModule.jsx   # ★ Módulo de programación (Gantt, MC, KPIs)
│   │   ├── CuadrillasManager.jsx    # CRUD de cuadrillas
│   │   ├── GanttChartVisual.jsx     # Visualización Gantt interactiva
│   │   └── InventarioModule.jsx     # Gestión de inventario y pedidos
│   └── ui/
│       ├── BerlinLogo.jsx           # Logo SVG
│       ├── CaissonDraw.jsx          # Dibujo SVG de sección de caisson
│       ├── ExcBar.jsx               # Barra de excavación
│       └── StatCard.jsx             # Tarjeta de estadística
│
└── firestore.rules                  # Reglas de seguridad Firestore
```

---

## 4. MODELO DE DATOS

### 4.1 Geometría de Caissons (`constants.js`)

26 caissons con posiciones en planta según ejes X (1-8) y Y (A-D):

```
Eje A: K4   K8   K12  K16  K20  K24  K25  K26
Eje B: K3   K7   K11  K15  K19  K23
Eje C: K2   K6   K10  K14  K18  K22
Eje D: K1   K5   K9   K13  K17  K21
```

Cada caisson tiene:
- `k`: identificador numérico (1-26)
- `prof`: profundidad nominal (7m para todos)
- `campana`: diámetro de campana (1.8, 2.0, 2.2, 2.4 m)
- `profCampana`: altura de campana según diámetro
- `profFuste`: profundidad del fuste = prof - profCampana
- `peso`: peso del acero del castillo (kg)

### 4.2 Grupos Especiales

| Grupo | Caissons | Profundidad Total |
|---|---|---|
| SACRIFICE_3 | 1, 5, 9, 13, 17, 21 | 10.0 m |
| SACRIFICE_15 | 2, 6, 10, 14, 18, 22 | 8.5 m |
| Normales | resto | 7.0 m |

Los caissons de sacrificio requieren +0.5 días de preparación de terraplén si no han sido iniciados.

### 4.3 Secuencia de Ejecución (SEQUENCE)

```javascript
[7, 8, 12, 11, 15, 16, 23, 24, 25, 26, 20, 19, 6, 10, 14, 18, 22, 21, 17, 13, 9, 5, 1, 2, 3, 4]
```

Esta secuencia define el orden óptimo de ejecución basado en proximidad física y logística.

### 4.4 Estado en Firestore

**Documento principal:** `proyecto/almendros-mall`

```javascript
{
  dailyLog: {
    "2026-03-26": {
      7:  { exc: 6.8, anillos: 5, restante: 7.58, desplante: 0.58, ... },
      8:  { exc: 5.8, ... },
      // ... todos los 26 caissons
    },
    "2026-03-27": { ... },
  },
  actas: ["2026-03-26", "2026-04-01", ...],  // fechas de corte para facturación
  incidencias: [
    { id: "...", caissonK: 7, tipo: "roca", estado: "abierta", ... }
  ],
  cuadrillas: [
    { id: "abc123", nombre: "Pareja 1 · Juan y Pedro", especialidad: "Excavación", activa: true }
  ],
  lastUpdated: "2026-04-03T..."
}
```

**Documento de Línea Base:** `proyecto/lineaBase`

```javascript
{
  gantt: [{ k: 7, startExc, endShaft, campanaAceroDay, vaciadoDay, pair, ... }],
  summary: { startDate, projectedEndDate, totalCalDays, totalWorkDays, ... },
  criticalPath: [7, 8, 12, ...],
  pairSchedules: { A: [...], B: [...] },
  generatedAt: "2026-04-03T...",
  generatedBy: "Admin",
}
```

### 4.5 Entrada por Caisson (defEntry)

```javascript
{
  exc: 0,              // metros excavados del fuste
  anillos: 0,          // número de anillos colocados
  restante: 7.58,      // metros restantes hasta la superficie (prof + desplante)
  desplante: 0.58,     // profundidad del desplante
  sueloNatural: 0,     // metros de suelo natural
  preop: false,        // preoperacional completado
  armado: false,       // castillo de acero instalado
  remate: false,       // remate completado
  excManualComplete: false,  // excavación marcada manualmente como completa
  bloqueadoRoca: false,      // bloqueado por roca (requiere compresor)
  observaciones: "",
  imagenBase64: "",
  barrasColocadas: 0,
  vueltasChipa: 0,
  cuadrillaId: null,         // ID de cuadrilla asignada
  remateChecks: {
    nivelacion: false, plomada: false, recubrimiento: false,
    superficie: false, curado: false
  }
}
```

---

## 5. MOTOR DE SIMULACIÓN (`simulation.js`)

### 5.1 Filosofía

El motor es una simulación **día a día** que replica cómo funciona la obra en la realidad:
- N parejas excavan en paralelo (típicamente 4)
- Solo se puede instalar 1 castillo (acero) por día → **cuello de botella**
- El vaciado de concreto DEBE ser al día calendario siguiente de la campana (riesgo de colapso)

### 5.2 Flujo por Caisson

```
Excavación (N días hábiles, 1.4 m/día)
  → [día hábil siguiente]
  → Campana + Acero (1 día hábil)
  → [día calendario siguiente, que DEBE ser hábil]
  → Vaciado de concreto (1 día)
```

### 5.3 Reglas Críticas de Días Hábiles

1. **`addWorkDays(start, N)`**: `start` es el primer día de trabajo, retorna el ÚLTIMO día de trabajo.
   - `addWorkDays("lunes", 1)` = `"lunes"` (1 día = empieza y termina el mismo día)
   - `addWorkDays("lunes", 3)` = `"miércoles"` (lun + mar + mié = 3 días)

2. **Pareja libre**: Una pareja que termina excavación el día D queda libre el día `nextWorkDay(D)`. **Nunca** el mismo día.

3. **Castillo ready**: Un caisson listo para castillo tiene `readyDate = nextWorkDay(endShaft)` = `pairFreeOn[pid]`.

4. **`ensurePairSlot(date)`**: Encuentra el primer día hábil >= date donde el día CALENDARIO siguiente también sea hábil. Necesario porque el vaciado debe ser al día siguiente.

5. **Calendario colombiano 2026**: Excluye domingos, 19 festivos nacionales, y sábados alternantes (4-Abr y 11-Abr off, luego alterno desde 18-Abr: trabaja/off/trabaja/off...).

### 5.4 Algoritmo Principal

```
ENTRADA: caissonsData, startDate, cuadrillas, opciones
SALIDA:  { gantt, summary, criticalPath, pairSchedules, pairNames, pairPerformance }

1. CLASIFICAR parejas de excavación (de cuadrillas activas, o 4 por defecto)

2. BLOQUEADOS: solo desde incidencias reales, NO hardcodeados

3. ESTADO ACTUAL: fusionar baseline con datos reales del dailyLog
   - currentExc[k] = metros ya excavados
   - currentTotal[k] = profundidad total medida

4. PREPARACIÓN:
   - excDaysFor(k) = ceil(remainingShaft / RATE * weatherFactor)
   - Cola de excavación:
     - 1° Parcialmente excavados (menos días restantes primero → alimentan castillo rápido)
     - 2° Sin iniciar (en orden SEQUENCE)
   - Caissons ya terminados → directo a cola de castillo

5. SIMULACIÓN DÍA A DÍA (solo días hábiles, max 500 iteraciones):
   Para cada día hábil:

   STEP 1 — LIBERAR PAREJAS:
     Si pairFreeOn[pid] <= hoy → la pareja se liberó
     Su caisson va a readyForCastillo con readyDate = pairFreeOn[pid]

   STEP 2 — PROGRAMAR CASTILLO:
     Si castilloFreeOn <= hoy Y hay cola con readyDate <= hoy:
       campanaDay = ensurePairSlot(hoy)
       Si campanaDay == hoy → programar campana hoy, vaciado mañana calendario
       castilloFreeOn = nextWorkDay(campanaDay)

   STEP 3 — ASIGNAR EXCAVACIÓN:
     Parejas libres toman el siguiente caisson de excQueue
     startExc = hoy
     endShaft = addWorkDays(hoy, excDays)
     pairFreeOn[pid] = nextWorkDay(endShaft)

   TERMINAR cuando: todas asignadas + todas libres + cola vacía + todos castillos hechos

6. BACKLOG: procesar caissons que quedaron en cola de castillo

7. BLOQUEADOS: se programan al final, asignados a la pareja más temprana disponible

8. ENSAMBLAR: para cada caisson → pair, startExc, endShaft, campanaAceroDay, vaciadoDay, etc.

9. CPM: Holgura Total = workDaysBetween(vaciadoDay, projectedEnd) - 1 - countAfter
   Ruta crítica = caissons con TF ≤ 0
```

### 5.5 Resultado del Motor

```javascript
{
  gantt: [{
    k, pair, pairName, startExc, endShaft,
    campanaAceroDay, vaciadoDay,
    excDays, terraplen, totalDepth, shaft, remaining,
    isBlocked, isSacrifice3, isSacrifice15,
    totalFloat, floatEndDate,
    quantities: { cemTotal, mixtoTotal, volPiedra, aceroKg, ... }
  }],
  summary: {
    startDate, projectedEndDate,
    totalCalDays, totalWorkDays,
    caissonCount, pairCount
  },
  criticalPath: [7, 8, 12, ...],  // caissons con holgura ≤ 0
  pairSchedules: {
    "A": [{ k, startExc, endShaft }],
    "B": [...], ...
  },
  pairNames: { "A": "Pareja A", ... },
  pairPerformance: {}
}
```

---

## 6. CALENDARIO LABORAL (`calendar.js`)

### API Pública

| Función | Descripción |
|---|---|
| `isWorkDay(dateStr)` | ¿Es día hábil? Excluye dom, festivos, sáb-off |
| `nextWorkDay(dateStr)` | Próximo día hábil DESPUÉS de dateStr |
| `ensureWorkDay(dateStr)` | Si no es hábil, avanza al próximo hábil |
| `addWorkDays(start, n)` | Suma n días hábiles. start=1er día, retorna último |
| `prevWorkDay(dateStr)` | Día hábil anterior |
| `workDaysBetween(d1, d2)` | Cuenta días hábiles inclusive |
| `parseDate(str)` | 'YYYY-MM-DD' → Date local (evita desfase UTC) |
| `formatDate(d)` | Date → 'YYYY-MM-DD' |
| `addCalDays(dateStr, n)` | Suma n días calendario |
| `dateMax(a, b)` | Mayor de dos fechas ISO |

### Festivos Colombia 2026

19 festivos hardcodeados (Año Nuevo, Semana Santa, festivos con traslado al lunes, etc.)

### Sábados

- 4-Abr y 11-Abr: OFF
- Desde 18-Abr: alterno (18=trabaja, 25=off, 2-May=trabaja, 9-May=off, ...)

---

## 7. VOLUMETRÍA Y CANTIDADES (`quantities.js`)

### Profundidades

```
totalDepth(k) = override real > sacrificio (10/8.5m) > default 7m
shaftDepth(k) = totalDepth - altCampana
remainingShaft(k) = max(0, shaftDepth - metrosExcavados)
```

### Días de Excavación

```
calcExcDays(k) = ceil(remainingShaft / RATE + terraplen)
  RATE = 1.4 m/día
  terraplen = 0.5 si sacrificio no iniciado, 0 si no
```

### Cantidades por Caisson

```javascript
calcQuantities(k) → {
  totalDepth, shaft, campanaD, campanaH, campanaVol,
  shaftFill,          // metros de fuste con relleno (shaft - 1m superior)
  volCiclopeo,        // campanaVol + shaftFill × 0.953 m³/ml
  volMezcla,          // 70% del ciclópeo
  volPiedra,          // 30% del ciclópeo
  volPiedraAcopio,    // volPiedra / 0.70 (factor vacíos)
  volAnillos,         // shaft × 0.377 m³/ml
  volExc,             // shaft × 1.33 m³/ml + campanaVol
  cemAnillos,         // (shaft/RATE) × 2.5 bultos/anillo
  cemCiclopeo,        // volMezcla × 7.8 bultos/m³
  cemTotal,           // cemAnillos + cemCiclopeo
  mixtoAnillos,       // volAnillos × 1.0
  mixtoCiclopeo,      // volMezcla × 1.02
  mixtoTotal,
  isoflow,            // volMezcla × 2.33 L/m³
  airtoc,             // volMezcla × 0.50 L/m³
  agua,               // volMezcla × 175.5 L/m³
  debris,             // volExc × 1.30 (factor expansión)
  aceroKg,            // peso del castillo (de constants.js)
}
```

---

## 8. PLANIFICACIÓN DE MATERIALES (`procurement.js`)

### Sistema Demand-Driven Zero-Deficit

El motor recorre día a día el Gantt simulado y calcula consumos por actividad:

| Actividad | Consumos |
|---|---|
| Excavación (por día) | 2.5 bultos cemento + 0.528 m³ mixto + escombro |
| Campana+Acero | Peso acero del caisson |
| Vaciado | cemCiclopeo + mixtoCiclopeo + piedra + aditivos |

### Reglas de Pedido

| Material | Regla |
|---|---|
| **Cemento** | Vida útil 6 días calendario. FIFO. Pedido cuando stock < consumo del día. Cubre SHELF_LIFE días. ≥117 bultos → CEMENTERA, <117 → COORD. EXTERNA |
| **Mixto** | JIT. Pedido cuando stock < consumo. Cubre 7 días. Viajes de 8 m³ |
| **Piedra** | JIT. Pedido cuando stock < consumo. Cubre 5 días. Viajes de 8 m³ |
| **Acero** | Agrupado por semana de uso. Pedido 2 días hábiles antes |
| **Escombro** | Acumulación → viajes de 8 m³ cuando se llena |

### Stocks Iniciales (26/03/2026)

- Cemento: 40 bultos
- Mixto: 6 m³
- Piedra: 8 m³
- Escombro: 4 m³

---

## 9. HOOK DE SIMULACIÓN (`useSimulation.js`)

Wrapper React del motor:

```javascript
const { runSim, result, loading, error, clear } = useSimulation();

// Corrida determinista
runSim(processed, '2026-03-26', cuadrillas);

// Con Monte Carlo
runSim(processed, '2026-03-26', cuadrillas, {
  today: '2026-03-29',
  monteCarlo: 100,
  mcSigma: 0.08,
});
// result.monteCarlo → { runs, p50, p80, p90, p95, min, max, histogram }
```

**Monte Carlo**: Varía `weatherFactor ~ N(1, σ²)` clamped a [0.50, 1.80]. Cada corrida es una simulación completa. Las curvas de aprendizaje (performanceFactors) se reusan de la corrida base.

---

## 10. CÁLCULOS DE ESTADO (`caissonUtils.js`)

### `calcC(caisson, input)` — El Cálculo Central

Transforma la entrada cruda del dailyLog en un objeto completo con:

- **Volumetría**: excavación por segmento (0-3m, 3-6m, 6-9m), campana, anillos, fuste, concreto
- **Estado**: `excD` (excavación completa), `vacP` (% vaciado), `allD` (todo completo)
- **Status**: `"completed"` | `"active"` | `"idle"`
- **Progreso global** (`gP`): 5% preop + 45% excavación + 15% campana + 15% armado + 20% vaciado + 5% remate
- **Bill de cantidades** para facturación: `{ e03, e36, e69, vEC, vA, vF, vC, acero }`
- **Coordenadas** para el mapa interactivo

### Regla de pTR (Profundidad Total Real)

```
pTR = prof + desplante = 7.0 + 0.58 = 7.58 m (por defecto)
```

La excavación se considera completa cuando `exc >= pTR` o `excManualComplete === true`.

---

## 11. AUTENTICACIÓN (`AuthContext.jsx`)

### Flujo

1. **Google Login**: Popup → crea doc en `usuarios/{uid}` si no existe → `approved: true` si email es `@constructoraberlin.com`
2. **Email Registration**: Crea usuario → perfil → doc Firestore → envía verificación → cierra sesión. NO entra al sistema hasta verificar.
3. **Email Login**: Verifica que `emailVerified === true`, si no, cierra sesión y lanza error.

### Roles

| Rol | Permisos |
|---|---|
| `admin` | Todo: leer, escribir, fijar línea base, gestionar usuarios |
| `editor` | Leer + escribir datos del proyecto |
| `viewer` | Solo lectura |

### Protección anti-race-condition

`isRegisteringRef` (useRef): evita que `onAuthStateChanged` cierre sesión del usuario recién creado antes de que se complete el registro (ya que el email no está verificado aún).

---

## 12. FIRESTORE RULES

```
usuarios/{uid}: read autenticados; create propio uid; update/delete solo admin
proyecto/{docId}: read autenticados; write admin/editor
proyectos/{projectId}/**: read autenticados; write admin/editor
todo lo demás: denegado
```

---

## 13. FLUJO DE DATOS EN LA APLICACIÓN

```
Firebase Firestore
  ↕ (real-time sync via onSnapshot)
useFirestoreSync → App.jsx (dailyLog, actas, incidencias, cuadrillas)
  ↓
calcC() por caisson → processed[] (estado completo de cada caisson)
  ↓
┌─────────────┬──────────────────┬─────────────────┐
│ Dashboard   │ Programación     │ Inventario      │
│ (KPIs,      │ (Simulación,     │ (Pedidos,       │
│  mapa,      │  Gantt, MC,      │  stocks)        │
│  tabla)     │  Excel export)   │                 │
└─────────────┴──────────────────┴─────────────────┘
```

### Flujo de Simulación

```
ProgramacionModule monta → useEffect → runSim(processed, startDate, cuadrillas, opciones)
  ↓
useSimulation.runSim() → setTimeout(16ms) para ceder hilo
  ↓
runSimulation() (simulation.js) → resultado determinista
  ↓ (si monteCarlo > 0)
N corridas con weatherFactor variable → estadísticas P50/P80/P90/P95
  ↓
setResult(simResult) → ProgramacionModule renderiza
  ↓
onSimResult(simResult) → App.jsx almacena para "Fijar Línea Base"
```

### Flujo de Línea Base

```
Admin hace click en "Fijar Línea Base"
  ↓
handleFijarLineaBase() usa simResult almacenado (NO re-ejecuta simulación)
  ↓
saveBaseline() → setDoc('proyecto/lineaBase', data) sin merge (reemplaza completo)
  ↓
useBaselineData() onSnapshot → baselineData actualizado
  ↓
caissonsComparison: plan vs real → excDelay, vacDelay para cada caisson
  ↓
DashboardKPIs muestra desvío del proyecto
```

---

## 14. EXPORTACIÓN EXCEL (`exportGanttExcel.js`)

### 5 Hojas

1. **Resumen**: KPIs del proyecto (fechas, duración, caissons, parejas, ruta crítica)
2. **Programación**: Tabla detallada con auto-filtro (k, pareja, fechas, días, profundidades, holgura)
3. **Gantt Visual**: Barras de colores con eje temporal, festivos sombreados, frozen panes
4. **Cuadrillas**: Agrupado por pareja con filas separadoras
5. **Leyenda**: Colores y significados

### Paleta Berlin

| Nombre | Hex | Uso |
|---|---|---|
| Negro | #111111 | Headers |
| Rojo | #D32237 | Ruta crítica, alertas |
| Sage | #80AF96 | Excavación, completado |
| Amarillo | #FBC602 | Campana/acero |
| Naranja | #F68000 | Vaciado |

---

## 15. COMPONENTES PRINCIPALES

### App.jsx

Estado global de la aplicación. Maneja:
- dailyLog, actas, incidencias, cuadrillas (synced con Firestore)
- processed[] (caissons calculados para la fecha seleccionada)
- dash (KPIs agregados)
- baselineComparison (plan vs real)
- simResult (resultado actual de ProgramacionModule)
- Handlers: handleUpdate, handleSave, handleFijarLineaBase, etc.

Tabs principales: `dashboard` | `programacion` | `inventario`

### ProgramacionModule.jsx

Módulo más complejo. Contiene:
- **KPIs de alto impacto**: desviación vs línea base, progreso de vaciado, % ruta crítica completada
- **Simulación automática**: se ejecuta al montar o cuando cambian props (con signature hash para evitar re-runs idénticos)
- **Panel Monte Carlo**: configurable (runs, sigma), muestra percentiles e histograma mensual
- **Gantt visual**: renderizado inline con barras de colores
- **Logística**: estado de caissons (excavados/pendientes/bloqueados), carga por pareja, restricciones del modelo
- **Exportación**: botón Excel que llama a `exportGanttToExcel()`

### InteractiveMap.jsx

Mapa SVG de planta con:
- Ejes X e Y dibujados
- Caissons como círculos coloreados por estado
- Click para seleccionar y abrir panel de detalle

### CaissonDetailPanel.jsx

Panel lateral para editar datos de un caisson:
- Sliders/inputs para excavación, anillos, restante
- Checkboxes: preop, armado, remate, excManualComplete
- Foto (base64), observaciones
- Checklist de remate (5 ítems)

---

## 16. CONSTANTES CLAVE DE RENDIMIENTO

| Constante | Valor | Significado |
|---|---|---|
| RATE | 1.4 m/día | Rendimiento de excavación de fuste |
| CEM_ANILLO_BLT | 2.5 bultos | Cemento por anillo (cada 1.4m) |
| CEM_CICL_BLT_M3 | 7.8 bultos/m³ | Cemento por m³ de mezcla ciclópea |
| MIX_CICL_M3 | 1.02 m³/m³ | Mixto por m³ de mezcla |
| ISOFLOW_L_M3 | 2.33 L/m³ | Aditivo Isoflow por m³ |
| AIRTOC_L_M3 | 0.50 L/m³ | Aditivo Airtoc por m³ |
| AGUA_L_M3 | 175.5 L/m³ | Agua por m³ de mezcla |
| VOL_ANILLO_ML | 0.377 m³/ml | Volumen de anillo por metro lineal |
| VOL_FUSTE_ML | 0.953 m³/ml | Volumen de fuste por metro lineal |
| VOL_EXC_ML | 1.33 m³/ml | Volumen excavado por metro lineal |
| SHELF_LIFE | 6 días cal. | Vida útil del cemento |

---

## 17. ESTADO BASELINE DE EXCAVACIÓN (26/03/2026)

Caissons con excavación parcial al inicio del proyecto:

| Caisson | Excavado (m) | Prof. Total (m) | Restante |
|---|---|---|---|
| K7 | 6.8 | 7.8 | 0.2 m |
| K8 | 5.8 | 7.5 | 0.6 m |
| K12 | 2.6 | 7.6 | 3.9 m |
| K11 | 5.6 | 7.5 | 0.8 m |
| K15 | 1.2 | 7.6 | 5.3 m |
| K16 | 6.7 | 7.7 | 0.3 m |

Todos los demás caissons: 0 metros excavados.

---

## 18. PROGRESO GLOBAL — PESOS POR FASE

```
Progreso Global = 5% preop + 45% excavación + 15% campana + 15% armado + 20% vaciado + 5% remate
```

Donde:
- **Excavación**: proporción de metros excavados vs pTR (máx 100% por caisson)
- **Campana**: flag booleano (excD) → 15% si excavación completa
- **Armado**: flag booleano → 15% si castillo instalado
- **Vaciado**: (pTR - restante) / pTR × 100 → ponderado al 20%
- **Remate**: flag booleano → 5%

---

## 19. RESTRICCIONES DEL MODELO DE SIMULACIÓN

1. **1 castillo por día**: Solo se puede instalar un castillo de acero al día (cuello de botella principal)
2. **Vaciado al día siguiente**: El vaciado DEBE ocurrir el día CALENDARIO siguiente a la campana. Si ese día no es hábil, la campana se pospone.
3. **Excavación paralela**: N parejas excavan simultáneamente, cada una un caisson
4. **Sin multitarea**: Una pareja solo puede estar en un caisson a la vez
5. **Liberación al día siguiente**: Una pareja que termina el día D NO puede empezar otro caisson ese mismo día D
6. **Prioridad de asignación**: Parcialmente excavados (menos días restantes) → sin iniciar (en orden SEQUENCE)
7. **Bloqueados al final**: Caissons con incidencias activas se programan después de todos los demás

---

## 20. NOTAS PARA DESARROLLO

### Build
```bash
npm run build    # genera dist/ para deploy
npm run dev      # servidor de desarrollo en localhost:5173
```

### Dependencias críticas
- `exceljs`: Genera Excel con estilos (NO usar `xlsx` legacy)
- `file-saver`: Para descargar el Excel generado
- `firebase`: Auth + Firestore real-time

### Precauciones
- Todas las fechas son strings `'YYYY-MM-DD'` para evitar desfases de zona horaria
- `parseDate()` usa `new Date(y, m-1, d)` (hora local), NUNCA `new Date('YYYY-MM-DD')` (UTC)
- El motor de simulación es síncrono puro JS, corre en < 5ms para 26 caissons
- Monte Carlo (100 corridas) toma < 200ms total
- ExcelJS funciona con Web Workers implícitos vía `workbook.xlsx.writeBuffer()`

### Estructura de config.js vs constants.js
- `constants.js`: datos de geometría originales (profCampana ligeramente diferente)
- `config.js`: valores del motor de simulación (ported de Python), campana heights pueden diferir ligeramente
- El motor usa SIEMPRE `config.js` para coherencia interna

---

## 21. ARCHIVOS FIREBASE

### `firebase.js` (config)
Contiene apiKey, authDomain, projectId, etc. para la app Firebase.

### Colecciones Firestore
- `proyecto/almendros-mall`: documento principal con dailyLog, actas, incidencias, cuadrillas
- `proyecto/lineaBase`: snapshot del cronograma planeado (línea base)
- `usuarios/{uid}`: perfil de usuario con role y approved

---

*Documento generado el 2026-04-03 para transferencia de contexto entre sesiones de IA.*
