# wikicoach
supplementary materials for WikiCoach (UMAP 2026)


## Project Structure

### `example_interaction.py`
This script shows an example user interface utilizing Streamlit.

- **Left panel**: Users complete a task (e.g., editing or answering questions)  
- **Right panel**: The chatbot (*WikiCoach* or the baseline) provides guidance and support  

---

### `groups.py`
This module defines prompt templates for different experimental conditions and interaction stages.

It includes:
- **Group-specific prompts**
  - Baseline (e.g., direct answers)
  - Treatment (e.g., scaffolded guidance via WikiCoach)
- **Stage-specific prompts**
  - *Before*: Pre-task introduction  
  - *During*: Real-time support  
  - *After*: Reflection and feedback  

---

### `rag/`

This folder contains components for the Retrieval-Augmented Generation (RAG) pipeline, which grounds chatbot responses in external knowledge (e.g., Wikipedia policies).

#### `rag/static.py`
Preprocesses documents by:
- Splitting text into chunks  
- Computing embeddings for each chunk  
- Storing embeddings locally for efficient reuse  

---

#### `rag/rag.py`
Handles retrieval during interaction by:
- Taking a user query as input  
- Computing its embedding  
- Comparing it against stored embeddings  
- Retrieving the most semantically similar chunks  
