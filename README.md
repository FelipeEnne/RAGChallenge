# RAG Challenge with *Os Sertões*

This challenge compares three approaches to answering the same five questions about *Os Sertões*, by Euclides da Cunha. Each approach has its own notebook.

| Notebook | Approach |
| --- | --- |
| `01_naive_rag.ipynb` | Naive RAG |
| `02_parent_rag.ipynb` | Parent RAG |
| `03_rerank_rag.ipynb` | Rerank RAG |

## Running JupyterLab on WSL

With Docker available in WSL, save the [PDF of *Os Sertões*](https://fundar.org.br/wp-content/uploads/2021/06/os-sertoes.pdf) as `os-sertoes.pdf` in the repository root. Open a WSL terminal in that directory and run:

```bash
docker run --rm -it \
  --name desafio-rag \
  --publish 127.0.0.1:8888:8888 \
  --mount "type=bind,source=$PWD,target=/workspace" \
  --workdir /workspace \
  --user "$(id -u):$(id -g)" \
  --env HOME=/tmp \
  python:3.12-slim \
  sh -c 'python -m venv /tmp/rag-env &&
    /tmp/rag-env/bin/pip install -q jupyterlab pypdf &&
    exec /tmp/rag-env/bin/jupyter lab --ip=0.0.0.0 --port=8888 --no-browser'
```

In your Windows browser, open the tokenized URL shown in the terminal, which starts with `http://127.0.0.1:8888/`.

In the notebook, use `/workspace/os-sertoes.pdf` as the PDF path. Notebooks saved in `/workspace` will be stored in the project directory in WSL. `jupyterlab` and `pypdf` are reinstalled each time you run the command.
