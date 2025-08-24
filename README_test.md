# Test – ETL + API (FastAPI) + Frontend (React CDN)

Este **README** explica el funcionamiento del proyecto contenido en `test.ipynb`. El cuaderno implementa un flujo completo **ETL → Base de datos SQLite → API con FastAPI → Frontend ligero en React (CDN)** usando como fuente pública la **PokeAPI**.

```
[API pública] → (requests) → [pandas] → normalización → [SQLite]
                                             │
                                    (FastAPI, uvicorn)
                                             │
                                       [index.html]
                                    React + Tailwind (CDN)
```

## 1) ¿Qué hace el proyecto?

1. **Extracción**: consulta la PokeAPI para obtener pokémon (lista y detalle).
2. **Transformación / Normalización**: convierte el JSON de la API a un **DataFrame** plano con columnas útiles (id, name, tipos, habilidades, stats, etc.).
3. **Carga**: guarda los datos en **SQLite** (`pokemon_etl.db`, tabla `pokemon`) e indexa columnas frecuentes.
4. **Servicio REST**: expone una **API** con **FastAPI** para listar, paginar, filtrar y consultar detalle por `id`.
5. **Frontend**: `index.html` (React + Tailwind via CDN) consume la API para **mostrar una tabla**, **buscar por palabra clave**, **ordenar**, **paginar** y **ver detalle**.

## 2) Requisitos

- **Python 3.10+**
- Librerías:
  - `requests`, `pandas`
  - `fastapi`, `uvicorn`
  - (*opcional / para extender*) `python-dateutil`, `sqlalchemy`
- No requiere Node: el frontend usa **React por CDN** en un único `index.html`.

> Recomendado: crear un entorno virtual.
```bash
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

Instalación de dependencias mínimas:
```bash
pip install requests pandas fastapi "uvicorn[standard]"
```

## 3) Generar la base de datos (ETL)

Tienes dos caminos:

### A) Usar el cuaderno `test.ipynb`
Ejecuta las celdas hasta la sección **“Generación de base de datos”**. El flujo:
- Te pedirá **nombres** o **una búsqueda de texto** (ej. “saur”, “pika”) y cuántos traer.
- Descarga y normaliza los registros.
- Crea `pokemon_etl.db` con una tabla `pokemon` e índices en `id` y `name`.

### B) (Alternativo) Script mínimo de ejemplo
Si prefieres un script rápido (sin abrir el cuaderno), puedes replicar la lógica con `requests` + `pandas` y guardar en SQLite. *(En el cuaderno ya está implementado con `sqlite3`.)*

## 4) Iniciar la API (FastAPI)

El cuaderno escribe un archivo **`app.py`** con la API. Para iniciarla localmente:
```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```
Variables de entorno disponibles (opcionales):
- `DB_PATH` (default: `pokemon_etl.db`)
- `TABLE`   (default: `pokemon`)

### Endpoints principales
- `GET /health` → estado del servicio y BD (`{"status":"ok","db":"pokemon_etl.db","table":"pokemon"}`)
- `GET /records` → lista/paginada/filtrada/ordenada  
  **Query params** principales:
  - `limit` (1–500, default 50), `offset` (>=0)
  - `q` (palabra clave que busca en `title`/`name`)
  - `date_from`, `date_to` (`YYYY-MM-DD`) *si existe columna `date` en la tabla*
  - `order_by` (columna válida, p.ej. `id`, `name`, `title`, `date`, `stat_attack`)
  - `order_dir` (`asc`/`desc`)
- `GET /records/{id}` → detalle por `id` (requiere que la tabla tenga columna `id`).

**Pruebas rápidas con cURL**:
```bash
curl http://127.0.0.1:8000/health
curl "http://127.0.0.1:8000/records?limit=10&offset=0&q=saur&order_by=id&order_dir=asc"
curl http://127.0.0.1:8000/records/1
```

## 5) Frontend (index.html)

El cuaderno también genera un **`index.html`** que puedes abrir directamente en el navegador (no necesita build).  
Funcionalidades:
- Conectar a la API pegando la **URL base** (local: `http://127.0.0.1:8000`).
- Buscar (`q`), ordenar (`order_by`, `order_dir`) y paginar (`limit`, `offset`).
- Ver **detalles** clic en **“Ver”**.

### Abrir el frontend
- **Opción sencilla**: doble clic en `index.html` (si tu navegador permite CORS con `http://127.0.0.1:8000`).  
- **Opción recomendada**: servir el archivo con un server estático:
  ```bash
  python -m http.server 8080
  # Luego visita: http://127.0.0.1:8080
  # En el panel del frontend, pega la URL de la API: http://127.0.0.1:8000
  ```

## 6) Esquema de datos (tabla `pokemon`)

Las columnas pueden variar según la normalización, pero típicamente incluyen:
- Identidad: `id`, `name`
- Tipos: `type_1`, `type_2`, `types`
- Habilidades: `abilities`, `ability_1`, `ability_2`
- Métricas: `base_experience`, `height`, `weight`, `moves_count`, `sprite_front`
- Stats: `stat_hp`, `stat_attack`, `stat_defense`, `stat_special_attack`, `stat_special_defense`, `stat_speed`

> Índices creados: `idx_pokemon_id`, `idx_pokemon_name` (si no existen, el cuaderno los crea).

## 7) Estructura esperada del proyecto

```
.
├─ test.ipynb            # Cuaderno con todo el flujo
├─ app.py                # API FastAPI (generado por el cuaderno)
├─ index.html            # Frontend React (generado por el cuaderno)
└─ pokemon_etl.db        # Base de datos SQLite (generada en la ETL)
```

## 8) Solución de problemas

- **CORS**: el backend permite CORS (`allow_origins="*"`). Si usas dominios distintos, revisa esa configuración.
- **Rate limiting de PokeAPI**: el cuaderno incluye `sleep` (delay cortés). Evita consultas masivas en poco tiempo.
- **Columnas para ordenar**: si pides `order_by` con una columna inexistente, la API cae a una columna válida (típicamente `id`).  
- **Columna `date`**: los filtros `date_from`/`date_to` solo aplican **si la tabla tiene** `date`.
- **Base de datos vacía**: asegúrate de ejecutar la parte ETL antes de iniciar la API.

## 9) Criterios de evaluación (si esto es un “test técnico”)

- Extracción confiable de fuente pública y manejo básico de errores.
- Normalización clara a columnas analíticas.
- Persistencia en SQLite con índices.
- API REST funcional (paginación, filtros, orden).
- Frontend utilizable: tabla, búsqueda, detalle.
- Código y estructura limpia, reproducible y documentada (este README).

---

## 10) Uso de IA en el desarrollo

La Inteligencia Artificial (IA) se empleó exclusivamente como apoyo en la redacción de documentación y explicaciones (este README, comentarios de código, guías de instalación).

El código, lógica de negocio, conexión con fuentes de datos y repositorios fueron diseñados, implementados y probados directamente por el autor.

La IA no sustituyó la construcción técnica del proyecto (extracción, normalización, persistencia, API REST, frontend, etc.), únicamente complementó la presentación y claridad del material.

Esto garantiza que la evaluación del test refleje las habilidades reales de programación y diseño del autor, mientras que la IA actúa como herramienta de mejora en comunicación técnica y documentación.

**Autoría / Créditos**  
Fuente de datos: [PokeAPI](https://pokeapi.co/).  
Frontend: React + Tailwind (CDN).  
Backend: FastAPI + Uvicorn.  
BD: SQLite.
Oscar Rivera
