# 🍳 Asistente de Cocina Inteligente (RAG Local)

**Asignatura:** Agentic AI  
**Universidad:** Universidad de Concepción — Facultad de Ingeniería  
**Autor:** Matías Tirado López

---

## 📖 Descripción del Proyecto

Este proyecto implementa un sistema RAG (*Retrieval-Augmented Generation*) diseñado para actuar como un asistente de cocina inteligente. El objetivo principal es recuperar recetas relevantes basadas en consultas de usuarios, por ejemplo:

- estofados
- restricciones dietéticas como intolerancia al gluten
- recetas basadas en ingredientes sobrantes

Luego, el sistema genera una respuesta conversacional precisa apoyándose en el contexto recuperado.

Para garantizar la privacidad y el rendimiento en hardware limitado, todo el pipeline se ejecuta 100% de forma local, sin dependencias de APIs de pago ni servicios en la nube externos.

## ⚙️ Arquitectura y Pila Tecnológica

El sistema sigue un flujo clásico de RAG e interactúa con las siguientes tecnologías:

- **Python:** Lenguaje principal del pipeline.
- **Ollama:** Motor para la ejecución local de los modelos, aprovechando la aceleración por hardware.
- **mxbai-embed-large:** Modelo de embeddings eficiente y de bajo consumo de memoria.
- **ChromaDB:** Base de datos vectorial utilizada para la persistencia local en disco en `./chroma_db`.
- **llama3.2:3b:** Modelo de lenguaje (LLM) ligero de 3 billones de parámetros, seleccionado para inferencia rápida en GPUs de gama media.
- **Dataset:** Archivo `recipes.csv`. Las recetas se truncan a 1500 caracteres para optimizar la ventana de contexto de los embeddings.

## 🚀 Instalación y Requisitos Previos

### 1. Instalar Ollama y modelos

Primero, asegúrate de tener [Ollama](https://ollama.com/) instalado en tu sistema. Luego, descarga los modelos necesarios ejecutando en tu terminal:

```bash
ollama pull mxbai-embed-large
ollama pull llama3.2:3b
```

### 2. Entorno de Python

Se recomienda utilizar un entorno virtual. Instala las dependencias necesarias:

```bash
pip install -r requirements.txt
```

Si prefieres instalar manualmente, al menos asegúrate de contar con `chromadb`, `pandas` y las librerías adicionales que utilice el notebook.

## 🛠️ Uso

1. Asegúrate de que el archivo `recipes.csv` se encuentre en el directorio raíz.
2. Ejecuta el script principal o abre el Jupyter Notebook del proyecto.
3. El sistema realizará el procesamiento inicial:
   - lectura y truncado de recetas
   - generación de embeddings
   - guardado en ChromaDB local
4. Ingresa tu consulta en inglés, por ejemplo: `I want to make a chicken stew. What recipe do you recommend?`
5. El sistema recuperará los 3 fragmentos más relevantes ($k=3$) y el LLM generará una respuesta basada estrictamente en ese contexto para evitar alucinaciones.

## 📊 Casos de Uso Soportados

El *system prompt* ha sido diseñado para evitar alucinaciones. El asistente es capaz de:

- recomendar recetas directas
- sugerir alternativas para restricciones dietéticas, por ejemplo masas de coliflor para dietas sin gluten
- consolidar recetas basadas en un ingrediente específico
- rechazar educadamente consultas fuera de dominio, por ejemplo intentar cocinar rocas espaciales

## 📝 Notas de Desarrollo

- El modelo de embeddings tiene un límite estricto de 512 tokens. Por ello, las recetas se limitan a sus primeros 1500 caracteres.
- Ante consultas con ingredientes incompatibles que no existen en la base de datos, el modelo de 3B parámetros puede intentar ser más creativo de lo deseado (*alignment tax*). El prompt está diseñado para mitigar esto en la mayor medida posible.
