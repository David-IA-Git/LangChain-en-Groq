# LangChain en Groq
Se explora el uso avanzado de LangChain con LLMs de Groq para implementar Agentes Inteligentes con memoria (LangGraph), Structured Output en clasificación de texto y se construye un sistema de Generación Aumentada por Recuperación (RAG).


[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/11XNLUdJFGoXDVCYftUPlqy8S84m_8GYy?usp=sharing)
> **Nota:** Haz clic en el botón de arriba para abrir el notebook directamente en Google Colab.

---

## Introducción y Objetivo

Este proyecto explora la implementación de **arquitecturas avanzadas de Large Language Models (LLMs)** utilizando la potencia y la velocidad de inferencia de la plataforma **Groq**. El trabajo se centra en tres componentes críticos de la Ingeniería de LLMs, demostrando el uso de **LangChain** y **LangGraph** para:

1.  **Garantizar la salida estructurada (Structured Output).**
2.  **Construir agentes conversacionales con memoria (LangGraph).**
3.  **Crear un sistema de Generación Aumentada por Recuperación (RAG) completo.**

## Tecnología Clave

* **LLM Backend:** **Groq** (se utilizan modelos como Llama 3.1-8B Instant y GPT-OSS 20B).
* **Framework principal:** **LangChain** (para cadenas y parsers).
* **Framework de agentes:** **LangGraph** (para estados y memoria persistente).
* **Vectorización/DB:** **HuggingFace Embeddings** y **ChromaDB**.

---

## Arquitecturas Implementadas

### 1. Structured Output para Clasificación (Análisis de Sentimientos)

Se resuelve el problema de la **clasificación de texto (análisis de sentimientos)** de forma determinista:

* **Modelos:** Se compara el rendimiento de Llama 3 con GPT-OSS.
* **Componente clave:** **`StructuredOutputParser` de LangChain.** Este componente inyecta automáticamente las instrucciones de formato JSON al `system prompt`, obligando al LLM a devolver una salida que puede ser mapeada directamente a una estructura de datos Python (lista de diccionarios), eliminando errores de parsing.

### 2. Agentes Conversacionales con Memoria (LangGraph)

Se implementa un **chatbot con personalidad** que mantiene el contexto de la conversación:

* **Framework:** **LangGraph** y su clase `StateGraph`. 
* **Manejo de Memoria:** Se utiliza la clase `MessagesState` con la anotación `Annotated[list, add_messages]`, lo que garantiza que todo el historial conversacional se mantenga en el estado del grafo y se envíe en cada nueva consulta.
* **Checkpointer:** Se emplea `InMemorySaver` para persistir el estado de la conversación (memoria).

### 3. Generación Aumentada por Recuperación (RAG)

Se construye un sistema RAG para generar respuestas fundamentadas en una fuente externa, mitigando el riesgo de alucinaciones:

* **Carga de Datos:** `WebBaseLoader` y `RecursiveCharacterTextSplitter`.
* **Vectorización:** Se utilizan **HuggingFace Embeddings** para crear representaciones vectoriales del texto.
* **Recuperación:** Se almacena el índice en **ChromaDB** y se utiliza un `retriever` para obtener los fragmentos de contexto más relevantes para la pregunta del usuario.
* **Generación:** **`create_retrieval_chain`** combina el contexto recuperado con un prompt restrictivo (que exige basarse *únicamente* en la fuente) y el LLM para generar la respuesta. 

---

## Estructura del Notebook

1.  Carga de librerías y configuración de API Key.
2.  Análisis de Sentimientos con Llama 3.
3.  Comparación con GPT-OSS y uso del **StructuredOutputParser**.
4.  Implementación de Agente Conversacional con **Memoria persistente (LangGraph)**.
5.  Implementación de la arquitectura **RAG** (Carga, Vectorización, Retrieval y Generación).
