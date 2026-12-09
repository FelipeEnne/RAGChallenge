# RAG Challenge with *Os Sertões*

This challenge compares three approaches to answering the same five questions about *Os Sertões*, by Euclides da Cunha. Each approach has its own notebook.

**Status: Desafio RAG concluído.**

| Notebook | Approach |
| --- | --- |
| `01_naive_rag.ipynb` | Naive RAG |
| `02_parent_rag.ipynb` | Parent RAG |
| `03_rerank_rag.ipynb` | Rerank RAG |

## Running JupyterLab on WSL

With Docker available in WSL, save the [PDF of *Os Sertões*](https://fundar.org.br/wp-content/uploads/2021/06/os-sertoes.pdf) as `content/os-sertoes.pdf`. Open a WSL terminal in the repository directory and build the image and start JupyterLab:

```bash
docker build -t desafio-rag . && \
docker run --rm -it \
  --name desafio-rag \
  --publish 127.0.0.1:8888:8888 \
  --mount "type=bind,source=$PWD,target=/workspace" \
  --user "$(id -u):$(id -g)" \
  --env HOME=/tmp \
  desafio-rag
```

In your Windows browser, open the tokenized URL shown in the terminal, which starts with `http://127.0.0.1:8888/`.

In the notebook, use `/workspace/content/os-sertoes.pdf` as the PDF path. Notebooks saved in `/workspace` will be stored in the project directory in WSL.
