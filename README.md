# Chatbot using RAG

This project implements a chatbot using the Retrieval-Augmented Generation (RAG) architecture. It uses a local PDF document as a knowledge base, creates a vector store using FAISS, and answers user queries using a Hugging Face model.

## How to Run

### 1. Setup the Environment

**a. Create a virtual environment**

It is recommended to use a virtual environment to manage project dependencies.

```bash
python -m venv venv
```
Activate the virtual environment:
- On Windows:
  ```bash
  .\venv\Scripts\activate
  ```
- On macOS/Linux:
  ```bash
  source venv/bin/activate
  ```

**b. Install dependencies**

Install the required Python packages using the `requirements.txt` file:

```bash
pip install -r requirements.txt
```

**c. Set up Hugging Face API Token**

The project requires a Hugging Face API token to use the Mistral-7B model.

1.  Get your token from the [Hugging Face website](https://huggingface.co/settings/tokens).
2.  Create a `.env` file in the root of the project.
3.  Add your token to the `.env` file:

    ```
    HF_TOKEN=your_hugging_face_token_here
    ```

The application will load this token automatically.

### 2. Add Your Data

Place the PDF files you want to use as a knowledge base into the `data/` directory. By default, it includes "The_GALE_ENCYCLOPEDIA_of_MEDICINE_SECOND.pdf", but you can add more or replace it.

### 3. Create the Vector Store

Run the `creatememoryforllm.py` script to process the PDFs in the `data/` directory and create a FAISS vector store.

```bash
python creatememoryforllm.py
```

This will create a `vectorstore/db_faiss` directory containing the vector index. You only need to run this script once, or whenever you update the files in the `data/` directory.

### 4. Run the Chatbot

Now you can run the main application to start asking questions.

```bash
python connect_memory_with_llm.py
```

The script will prompt you to "Write Query Here: ". Type your question and press Enter. The chatbot will provide an answer based on the information in the documents.

## Project Structure

- `connect_memory_with_llm.py`: The main script that runs the RAG chain and allows you to chat with the model.
- `creatememoryforllm.py`: Script to create the FAISS vector store from PDF documents.
- `data/`: Directory to store your PDF documents.
- `vectorstore/`: Directory where the FAISS vector store is saved.
- `requirements.txt`: A list of the Python dependencies for the project.
- `.env`: File to store your Hugging Face API token (you need to create this). 