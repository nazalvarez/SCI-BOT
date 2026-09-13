# SCI-BOT

SCI-BOT es un asistente virtual académico desarrollado como prototipo para estudiantes de Bioinformática y Biotecnología de UADE.

El sistema utiliza una arquitectura RAG (Retrieval-Augmented Generation) que recupera información relevante desde una base de conocimiento construida a partir de un dataset académico y la utiliza como contexto para generar respuestas mediante un modelo de lenguaje local.

## Objetivo

El objetivo de SCI-BOT es brindar apoyo académico en consultas relacionadas con contenidos de laboratorio, bioinformática, biología molecular, genética, química y otras áreas vinculadas a las carreras de Bioinformática y Biotecnología.

## Arquitectura

El flujo general del sistema es:

1. El usuario realiza una consulta.
2. La consulta se transforma en un embedding mediante `paraphrase-multilingual-MiniLM-L12-v2`.
3. ChromaDB realiza una búsqueda semántica sobre el dataset.
4. Se recuperan los registros más relevantes.
5. Los fragmentos recuperados se incorporan al prompt como contexto.
6. Mistral-7B-Instruct genera una respuesta utilizando únicamente la información recuperada.
7. La respuesta se muestra mediante una interfaz desarrollada con Gradio.

## Tecnologías utilizadas

- Python
- Pandas
- Sentence Transformers
- ChromaDB
- llama-cpp-python
- Mistral-7B-Instruct Q4_K_M (GGUF)
- Gradio

## Archivos del repositorio

- `SciBot.ipynb`: notebook principal con la implementación del prototipo.
- `Dataset_FINAL.csv`: base de conocimiento utilizada por SCI-BOT.
- `requirements.txt`: dependencias principales del proyecto.

## Ejecución

El proyecto fue desarrollado y probado principalmente en Google Colab.

Para ejecutarlo:

1. Descargar o clonar este repositorio.
2. Instalar las dependencias indicadas en `requirements.txt`.
3. Ejecutar las celdas del notebook en orden.
4. Descargar el modelo Mistral-7B-Instruct Q4_K_M en formato GGUF.
5. Ejecutar la interfaz de Gradio.

El archivo del modelo GGUF no se incluye en este repositorio debido a su tamaño. El notebook contiene la instrucción utilizada para descargarlo desde Hugging Face.

## Consideraciones

SCI-BOT es un prototipo académico. Las respuestas dependen de la información disponible en su base de conocimiento y de la calidad de la recuperación semántica.

El sistema no utiliza información en tiempo real ni acceso a Internet para responder consultas académicas.

## Autora

Nazarena Alvarez  
Licenciatura en Bioinformática  
UADE

## Proyecto Final Integrador

Este repositorio forma parte del Proyecto Final Integrador correspondiente a la Licenciatura en Bioinformática.
