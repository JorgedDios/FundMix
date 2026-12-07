# Feature 004: Esqueleto de la capa de IA

## Objetivo
FundMix va a tener una capa de IA (extracción de PDFs, búsqueda, agentes). Ese código necesita un sitio propio que se pueda importar y probar por partes, y un entorno que se reconstruya igual en cualquier ordenador. Esta feature prepara ese terreno sin añadir todavía ninguna funcionalidad de IA.

## Contexto
Ahora mismo disponemos de la carpeta skills/ con scripts sueltos que resuelven tareas concretas, sin tests. Y necesitamos el paquete para las features que vienen después: extractor de datos, RAG, agente...
Hasta ahora para reproducibilidad he utilizado el requeirements.txt, pero  hay que cambiarlo a uv, ya que es la herramienta mas actual y poderosa para que el proeycto sea reproducible en cualquier ordenador.

## Alcance
- Crear el paquete fundmix_ai con __version__ = "0.1.0"
- Migrar las dependencias de requirements.txt a pyproject.toml y uv.lock, y borrar requirements.txt.
- Añadir las dependencias para la capa de IA.
- Crear tests/ con un test que compruebe la versión, y configurar pytest.
- Actualizar en el README las instrucciones de instalación.

## Fuera de alcance
- Cualquier llamada a un modelo de IA
- Código de validación de fichas (FichaFondo), que va en la Feature 005.
- Cambios en optimizer.py, app.py o skills/: tienen que seguir funcionando exactamente igual.
- Mover los scripts de skills/ al paquete.
- Automatizar los tests en GitHub (CI) o Docker.

Irán en features futuras.

# Criterios de aceptación
- uv sync en una copia limpia del repositorio crea el entorno sin errores.
- requirements.txt ya no está en el repositorio; pyproject.toml y uv.lock sí.
- uv run python -c "import fundmix_ai; print(fundmix_ai.__version__)" imprime 0.1.0.
- uv run pytest pasa.
- uv run streamlit run app.py sigue arrancando como antes.
- El README explica cómo instalar el proyecto con uv sync.

