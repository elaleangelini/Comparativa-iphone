# Plan de Implementación — Comparativa de iPhone (para Emergent)

## Contexto

Construir una **herramienta web de comparativa de modelos de iPhone** para
lanzarla vía Emergent (plataforma de generación de apps con IA), con los
siguientes objetivos:

1. Comparar visualmente múltiples modelos de iPhone lado a lado.
2. Cada iPhone debe ser un **componente atómico reutilizable** (no hardcodeado
   en la vista de comparativa).
3. Todo **factorizado/parametrizado por datos** para que agregar un modelo o
   una característica nueva en el futuro sea trivial — idealmente mediante
   **botones en la UI** ("Agregar modelo", "Agregar característica") además de
   editar un archivo de datos.
4. Consultar una **base de datos de precios** por modelo y mostrar **precio
   mínimo y máximo** disponibles, diferenciando **nuevo vs usado**.
5. Dataset inicial: 26 modelos desde iPhone 11 (2019) hasta iPhone 17 Pro Max
   (2025), con ~10 campos cada uno (pantalla, Dynamic Island, body, botón de
   acción, procesador, video, cámara frontal/trasera, zoom, conector).

---

## Stack recomendado (Emergent default)

- **Frontend**: React + Vite + TypeScript + TailwindCSS + shadcn/ui
- **Backend**: FastAPI (Python)
- **DB**: MongoDB (colecciones `iphone_models`, `prices`). Alternativa: SQLite + SQLAlchemy.
- **Scraping de precios** (opcional fase 2): endpoint backend que consulta una
  API externa o scrapea marketplaces (MercadoLibre, Amazon, eBay) y cachea
  resultados.

---

## Arquitectura / Factorización

### 1. Capa de datos (fuente de verdad)

`backend/data/iphone_models.json` — array de objetos. **Cada campo del
iPhone es una entrada de un diccionario `specs`**, no propiedades fijas. Esto
permite agregar características nuevas sin cambiar el schema.

```json
{
  "id": "iphone-17-pro-max",
  "name": "iPhone 17 Pro Max",
  "year": 2025,
  "image": "/images/iphone-17-pro-max.png",
  "specs": {
    "pantalla": "Super Retina XDR OLED 6.9\" ProMotion...",
    "dynamic_island": true,
    "body": "Aluminio unibody · Ceramic Shield 2...",
    "boton_accion": true,
    "procesador": "A19 Pro · CPU 6 núcleos...",
    "video_reproduccion_horas": 39,
    "camara_frontal": "Center Stage 18 MP · ƒ/1.9...",
    "camara_trasera": "48 MP Pro Fusion...",
    "zoom_optico": "8x optical-quality · Rango 16x...",
    "conector": "USB-C (USB 3 / 10 Gb/s · DisplayPort)"
  }
}
```

`backend/data/features_schema.json` — define el catálogo de características,
su etiqueta para UI, tipo (`text | boolean | number`), e icono.

```json
[
  { "key": "pantalla", "label": "Pantalla", "type": "text", "icon": "monitor" },
  { "key": "dynamic_island", "label": "Dynamic Island", "type": "boolean", "icon": "circle" },
  { "key": "boton_accion", "label": "Botón de Acción", "type": "boolean", "icon": "button" },
  { "key": "procesador", "label": "Procesador", "type": "text", "icon": "cpu" }
]
```

### 2. Backend (FastAPI)

Endpoints:

- `GET /api/models` — lista todos los modelos (id, name, year, image)
- `GET /api/models/{id}` — detalle completo con specs
- `GET /api/features` — catálogo de características
- `POST /api/models` — agregar un modelo nuevo
- `POST /api/features` — agregar una característica nueva (actualiza schema y
  opcionalmente añade el campo vacío a todos los modelos existentes)
- `GET /api/prices/{model_id}` — devuelve `{ new: { min, max, currency, sources }, used: { min, max, currency, sources }, updated_at }`
  - Fase 1: lee de colección `prices` en MongoDB (seed manual o mock)
  - Fase 2: scraper async (BeautifulSoup/httpx) con cache TTL 24h

### 3. Frontend — componente atómico `<IphoneCard />`

Ubicación: `frontend/src/components/IphoneCard.tsx`

**Props**:
```ts
interface IphoneCardProps {
  model: IphoneModel;          // datos completos
  features: FeatureSchema[];   // qué filas renderizar y en qué orden
  priceInfo?: PriceInfo;       // min/max nuevo y usado
  onRemove?: () => void;       // botón X para quitar de la comparativa
}
```

Renderiza:
- Header con imagen, nombre, año
- Una fila por cada `feature` del schema (usando `model.specs[feature.key]`)
- Sección de precios: "Nuevo: $X – $Y" / "Usado: $A – $B"
- Botón de eliminar

Como la lista de filas viene del schema, **agregar un campo nuevo al schema
automáticamente lo renderiza en todas las tarjetas** sin tocar el componente.

### 4. Vista de comparativa `<ComparisonView />`

Ubicación: `frontend/src/pages/ComparisonView.tsx`

- Estado: `selectedModelIds: string[]` (persistido en URL query params)
- Selector multi-modelo (dropdown con búsqueda y checkboxes)
- Renderiza un `<IphoneCard />` por cada modelo seleccionado, en grid
  horizontal scrollable
- Botón flotante **"+ Agregar modelo"** → modal con form → `POST /api/models`
- Botón flotante **"+ Agregar característica"** → modal con form → `POST /api/features`
- Fetch de precios en paralelo con `Promise.all` por cada modelo seleccionado

### 5. Seed inicial

Script `backend/scripts/seed.py` que inserta los 26 modelos y precios mock
realistas en MongoDB.

---

## Archivos críticos a crear

```
backend/
  main.py                      # FastAPI app + rutas
  models.py                    # Pydantic: IphoneModel, FeatureSchema, Price
  routers/
    models.py                  # CRUD modelos
    features.py                # CRUD schema de features
    prices.py                  # lectura precios + (fase 2) scraper
  data/
    iphone_models.json         # seed 26 modelos
    features_schema.json       # ~11 features iniciales
  scripts/seed.py
  requirements.txt             # fastapi, uvicorn, motor, httpx

frontend/
  src/
    components/
      IphoneCard.tsx           # ← COMPONENTE ATÓMICO
      FeatureRow.tsx           # renderiza 1 fila según type
      PriceBadge.tsx           # min-max nuevo/usado
      ModelSelector.tsx        # multi-select
      AddModelDialog.tsx
      AddFeatureDialog.tsx
    pages/
      ComparisonView.tsx
    api/client.ts
    types.ts
  index.html, vite.config.ts, tailwind.config.js
```

---

## Prompt listo para pegar en Emergent

```
Construye una aplicación web "Comparativa de iPhone" con React + Vite +
TypeScript + Tailwind + shadcn/ui en el frontend y FastAPI + MongoDB en el
backend.

FUNCIONALIDAD:
El usuario selecciona N modelos de iPhone desde un dropdown con búsqueda y se
muestran lado a lado en tarjetas comparativas. Cada tarjeta muestra todas las
especificaciones del modelo y el rango de precios mínimo/máximo tanto para
estado NUEVO como USADO.

REQUISITOS DE ARQUITECTURA (CRÍTICOS):
1. Cada iPhone debe renderizarse por un único componente atómico reutilizable
   <IphoneCard /> — nada hardcodeado por modelo.
2. La lista de características (pantalla, chip, cámara, etc.) debe venir de un
   schema declarativo en JSON (features_schema.json), no estar hardcodeada en
   el componente. Agregar un campo al schema debe bastar para que aparezca en
   todas las tarjetas.
3. Incluir dos botones visibles en la UI:
   - "+ Agregar modelo" → formulario que hace POST y persiste un nuevo iPhone
   - "+ Agregar característica" → formulario que añade una fila al schema
4. Endpoint GET /api/prices/{model_id} que devuelva
   { new: {min, max}, used: {min, max} }. Para la v1, leer de una colección
   prices seedeada con valores mock realistas; dejar preparada la interfaz
   para conectar un scraper/API externa después.
5. Seedear la base de datos con los 26 modelos desde iPhone 11 (2019) hasta
   iPhone 17 Pro Max (2025) con las specs que pego al final.

ESTRUCTURA DE DATOS:
- iphone_models.json: array con { id, name, year, image, specs: {...} }
  donde specs es un diccionario abierto (no propiedades fijas).
- features_schema.json: array con { key, label, type: text|boolean|number, icon }

ENTREGABLES:
- App funcional con frontend y backend
- Script de seed con los 26 modelos
- README con instrucciones de ejecución

DATOS DE LOS 26 MODELOS:
[pegar acá las tablas markdown del archivo de especificaciones]
```

---

## Verificación end-to-end

1. `docker compose up` levanta frontend + backend + DB
2. `curl localhost:8000/api/models` devuelve 26 modelos
3. `curl localhost:8000/api/features` devuelve ~11 entradas del schema
4. `curl localhost:8000/api/prices/iphone-17-pro-max` devuelve min/max
   nuevo+usado
5. En el navegador: seleccionar 3 modelos → se renderizan 3 `<IphoneCard />`
   con todas las filas del schema y precios
6. Click en "+ Agregar característica" → crear "RAM" → refrescar → aparece una
   fila "RAM" (vacía) en todas las tarjetas
7. Click en "+ Agregar modelo" → crear un iPhone ficticio → aparece en el
   selector y se puede comparar
8. Verificar que quitar una tarjeta (X) la retira de la vista y de la URL
