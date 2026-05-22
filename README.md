# AI Kitchen Assistant - RAG Project

Tarea 1 de Agentic-AI, Universidad de Concepción.
Matías Tirado López — Mayo 2026.

## De que trata

Un asistente de cocina con RAG (Retrieval-Augmented Generation). 
Le haces preguntas sobre recetas, y te responde basado en los datos del archivo recipes.csv.
No alucina (bueno, intenta no hacerlo) porque solo usa el contexto que recupera de la base vectorial.

## Requisitos

- Python 3.13 (o 3.10+, deberia funcionar igual)
- Ollama instalado en el sistema (https://ollama.com)
- Los modelos:
  - `mxbai-embed-large` (para los embeddings)
  - `llama3.2:3b` (para las respuestas)

## Instalacion

1. Clona o descarga la carpeta.

2. Instala las dependencias:

```bash
pip install -r requirements.txt
```

3. Descarga los modelos con Ollama (esto pesa como 2GB aprox cada uno):

```bash
ollama pull mxbai-embed-large
ollama pull llama3.2:3b
```

4. Abri el notebook:

```bash
jupyter notebook Tarea_1.ipynb
```

5. Ejecuta las celdas en orden. La primera vez crea la base de datos vectorial en la carpeta `chroma_db/`, asi que si la corres de nuevo ya la va a encontrar y no tarda tanto.

## Estructura de archivos

```
Tarea_1.ipynb      # el notebook con todo el codigo
recipes.csv        # las recetas (id, content)
chroma_db/         # se genera solo al ejecutar
requirements.txt   # las librerias necesarias
README.md          # esto
```

## Notas

- Los prompts estan en ingles porque las recetas estan en ingles, pero el codigo en si tiene comentarios en español.
- Si sale error de "model not found", fue porque no corriste `ollama pull`.
- La base vectorial se guarda en disco para no tener que regenerar los embeddings cada vez.
- Mi python es 3.13.9 por si preguntan en la correccion.
