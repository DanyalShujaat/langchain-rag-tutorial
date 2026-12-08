# LangChain RAG Tutorial

A learning fork of [Pixegami's LangChain RAG tutorial](https://github.com/pixegami/langchain-rag-tutorial). The example indexes Markdown chapters from *Alice's Adventures in Wonderland* in Chroma and uses OpenAI to answer questions with passages from the book.

## Install dependencies

Use a Python virtual environment, then run:

```sh
python -m pip install -r requirements.txt
python -m pip install "unstructured[md]==0.14.4"
```

Set `OPENAI_API_KEY` in your shell or an untracked `.env` file before running the scripts. Both indexing and querying call OpenAI.

If ONNX Runtime fails to install on macOS, see [the ONNX Runtime installation discussion](https://github.com/microsoft/onnxruntime/issues/11037) for the Conda workaround. If a Windows build asks for a C++ compiler, install the [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/).

## Index the book and ask a question

```sh
python create_database.py
python query_data.py "How does Alice meet the Mad Hatter?"
```

[create_database.py](create_database.py) rebuilds the local `chroma` directory from [data/books](data/books). [query_data.py](query_data.py) retrieves matching chunks and prints the answer with source paths. [compare_embeddings.py](compare_embeddings.py) is a separate example of comparing two embeddings.

See [Pixegami's original walkthrough](https://www.youtube.com/watch?v=tcqEUSNCn8I) for the full tutorial.
