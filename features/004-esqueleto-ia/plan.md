# Plan · Feature 004: Esqueleto de la capa de IA

## Decisiones técnicas

- **Gestor de entorno: uv** en lugar de pip con `requirements.txt`. Con uv, `pyproject.toml` declara las dependencias y `uv.lock` fija las versiones exactas, así que `uv sync` reconstruye el mismo entorno en cualquier ordenador con un solo comando. Además, uv es mucho más rápido que pip.
- **Una sola fuente de verdad para las dependencias:** `pyproject.toml` + `uv.lock`. `requirements.txt` se elimina para que no se desincronice con el tiempo.
- **Versión de Python:** `>=3.12`.
- **Paquete propio para la IA:** el código nuevo va en `fundmix_ai/`, separado de `skills/`, para poder importarlo desde cualquier parte del proyecto y probarlo por piezas.
- **pytest como dependencia de desarrollo:** solo lo necesita quien desarrolla, no quien únicamente usa la app.

## Archivos que se crean o se modifican

| Archivo | Acción | Motivo |
|---|---|---|
| `pyproject.toml` | Nuevo | Declara el proyecto, sus dependencias y la configuración de pytest |
| `uv.lock` | Nuevo (generado por uv) | Fija las versiones exactas. No se edita a mano, pero sí se sube a git |
| `fundmix_ai/__init__.py` | Nuevo | Convierte la carpeta en paquete y define `__version__ = "0.1.0"` |
| `tests/test_paquete.py` | Nuevo | Primer test: comprueba que el paquete se importa y tiene versión |
| `requirements.txt` | Se elimina | Sustituido por `pyproject.toml` y `uv.lock` |
| `README.md` | Se modifica | Instrucciones de instalación con `uv sync` |
| `features/roadmap.md` | Se modifica | Estado de la Feature 004 |

No se toca `optimizer.py`, `app.py` ni nada de `skills/`.

## Dependencias nuevas

| Paquete | Tipo | Para qué sirve |
|---|---|---|
| pydantic | Normal | Definir el esquema de un dato y validar que lo que entra lo cumple (Feature 005: validación de fichas) |
| python-dotenv | Normal | Leer las claves de API desde un archivo `.env`, sin escribirlas en el código |
| fastapi | Normal | Exponer las funciones de `fundmix_ai` como una API web |
| uvicorn | Normal | Servidor que ejecuta la API de FastAPI |
| httpx | Normal | Peticiones HTTP a servicios externos; además, FastAPI lo usa para probar la API en los tests |
| pytest | Desarrollo | Ejecutar los tests |

Las dependencias que ya estaban en `requirements.txt` (pandas, cvxpy, streamlit, plotly...) se importan tal cual.

## Cómo se crea el entorno

**Migración, una sola vez, desde la raíz de FundMix:**

```powershell
uv init --bare                                     # crea pyproject.toml sin archivos de ejemplo
uv add -r requirements.txt                         # importa las dependencias actuales
uv add pydantic python-dotenv fastapi uvicorn httpx
uv add --dev pytest
```

Y al final de `pyproject.toml`, para que pytest encuentre `fundmix_ai` y los tests:

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["tests"]
```

**Cualquier persona que clone el repositorio:**

```powershell
git clone https://github.com/JorgedDios/FundMix.git
cd FundMix
uv sync                          # crea .venv con las versiones exactas de uv.lock
uv run streamlit run app.py      # arranca la app
uv run pytest                    # ejecuta los tests
```

## Cómo se comprueba

- `uv run python -c "import fundmix_ai; print(fundmix_ai.__version__)"` imprime `0.1.0`.
- `uv run pytest` pasa.
- `uv run streamlit run app.py` arranca y la app funciona igual que antes de la migración.

## Riesgos

- **Versiones distintas al migrar:** si `requirements.txt` no fija versiones, `uv add -r` instalará las últimas disponibles, que pueden diferir de las que se usaban. Mitigación: comprobar que la app arranca justo después de importar las dependencias, antes de añadir nada más.
- **Dos entornos en el ordenador:** el taller y FundMix tienen cada uno su `.venv`. Mitigación: usar siempre `uv run ...` o activar el entorno del proyecto en el que se está trabajando.

