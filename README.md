# wikicoach
supplementary materials for WikiCoach (UMAP 2026)


## 📁 Project Structure

### `example_interaction.py`
This script implements a user interface using Streamlit to simulate the full interaction workflow.

- **Left panel**: Users complete a task (e.g., editing or answering questions)  
- **Right panel**: The chatbot (*WikiCoach*) provides guidance and support  

This file serves as the main entry point for demonstrating how users interact with the system in an experimental setup.

---

### `groups.py`
This module defines prompt templates for different experimental conditions and interaction stages.

It includes:
- **Group-specific prompts**
  - Baseline (e.g., direct answers)
  - Treatment (e.g., scaffolded guidance via WikiCoach)
- **Stage-specific prompts**
  - *Before*: Pre-task guidance  
  - *During*: Real-time support  
  - *After*: Reflection and feedback  

This structure enables controlled comparisons across conditions and supports stage-adaptive prompting.

---

### 📂 `rag/` (Retrieval-Augmented Generation)

This folder contains components for the Retrieval-Augmented Generation (RAG) pipeline, which grounds chatbot responses in external knowledge (e.g., Wikipedia policies).

#### `rag/static.py`
Preprocesses documents by:
- Splitting text into chunks  
- Computing embeddings for each chunk  
- Storing embeddings locally for efficient reuse  

This reduces runtime computation and improves performance.

---

#### `rag/rag.py`
Handles retrieval during interaction by:
- Taking a user query as input  
- Computing its embedding  
- Comparing it against stored embeddings  
- Retrieving the most semantically similar chunks  

The retrieved content is used to augment the chatbot’s responses, enabling more accurate and context-aware guidance.