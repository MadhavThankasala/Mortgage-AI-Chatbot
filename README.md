# Mortgage AI Chatbot

Ask questions about a stack of mortgage documents (pay stubs, fee worksheets, certificates of eligibility, contracts) and get answers grounded in the source pages.

## How it works

```
PDFs ─► text extraction (PyMuPDF) ─► OCR fallback for sparse/scanned pages (Tesseract)
     ─► document-type tagging + structured field extraction (OpenAI)
     ─► chunking (400 words, 80 overlap) ─► embeddings (BAAI/bge-small-en-v1.5)
     ─► FAISS index (cosine) ─► top-k retrieval with optional doc-type filter ─► LLM answer
```

- **OCR fallback:** pages with under 50 characters of digital text are rasterized at 200 DPI and OCR'd, so scanned pages still get indexed.
- **Structured extraction:** each document type has its own field schema (e.g., pay stub → employee, pay date, gross/net pay), pulled out as JSON.
- **Filtered retrieval:** questions can be scoped to one document type, which cuts irrelevant chunks from other forms.
- **UI:** Gradio app for uploading PDFs, picking a document filter, and chatting.

## Run it

Open `AI_Chatbot.ipynb` in Colab or Jupyter, then:

```bash
export OPENAI_API_KEY=sk-...
```

Run the cells top to bottom; the last cell launches the Gradio interface. Sample documents are not included; use your own PDFs.

## Stack

PyMuPDF · Tesseract · sentence-transformers · FAISS · OpenAI API · Gradio

## Next steps

- [ ] Hybrid retrieval (BM25 + dense with reciprocal rank fusion)
- [ ] Small eval set of question/answer pairs to measure retrieval hit rate
- [ ] Move from notebook to a `src/` package + `requirements.txt`
