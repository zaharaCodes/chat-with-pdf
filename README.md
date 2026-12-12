# Chat with your PDF

A Retrieval-Augmented Generation (RAG) app that runs **entirely in your browser**. Upload a PDF, ask a question, and get an answer grounded in the document, with page citations and a view of the exact passages used.

**Live demo:** https://zaharacodes.github.io/AI-projects/chat_with_pdf.html

> Single HTML file, no backend, nothing to install. Your PDF is processed on your machine. Only the few retrieved passages are sent to the AI provider, and only if you add an API key.

## Features

- **Grounded answers.** The model is told to answer only from the retrieved passages and to say "I couldn't find this in the document" otherwise.
- **Page citations.** Every claim is tagged like `[Page 12]`, and each answer has a "Sources used" panel showing the exact chunks, similarity scores, and highlighted keywords.
- **Works without a key.** With no API key you still get the real retrieval: the most relevant passages from your PDF.
- **Free or paid LLM.** Google Gemini (free tier, with automatic retry and fallback models) or Anthropic Claude.
- **Streaming answers** (Server-Sent Events) for both providers.
- **Instant reloads.** Chunks and embeddings are cached in IndexedDB, keyed by a SHA-256 hash of the file.
- **Honest refusals.** If the best match is weak (cosine similarity below 0.2), it says so without calling the LLM.

## How it works

```mermaid
flowchart LR
  A["PDF upload"] --> B["PDF.js<br/>extract text per page"]
  B --> C["Clean + chunk<br/>800 chars, 150 overlap<br/>page number kept"]
  C --> D["Sentence embeddings<br/>MiniLM, 384 dims, in-browser"]
  D --> E[("IndexedDB cache")]
  Q["Your question"] --> F["Embed question"]
  F --> G["Cosine similarity<br/>top-k chunks"]
  D --> G
  G --> H["Grounded prompt<br/>passages + page labels"]
  H --> I["Gemini or Claude<br/>streamed answer"]
  I --> J["Answer with [Page N] citations<br/>+ sources panel"]
```

1. **Extract.** PDF.js reads the text page by page. Each page keeps its number so citations are possible later.
2. **Clean and chunk.** Fixes broken hyphenation and split accents, removes running headers and table-of-contents noise, then splits into about 800-character chunks with 150 characters of overlap, preferring sentence boundaries. Every chunk remembers its page.
3. **Embed.** The `all-MiniLM-L6-v2` sentence-embedding model (via Transformers.js) turns each chunk into a 384-number vector, locally in the browser.
4. **Search.** The question is embedded the same way, and cosine similarity ranks every chunk. The top-k (default 4) are kept.
5. **Prompt.** The chunks are passed as `[Page N] text`, with rules to use only these passages and to cite pages.
6. **Answer.** The reply streams in, with `[Page N]` badges and a collapsible list of the sources used.

## Tech stack

| Part | Choice |
|---|---|
| PDF text extraction | PDF.js 3.11 |
| Embeddings | `Xenova/all-MiniLM-L6-v2` via Transformers.js (runs in the browser) |
| Vector search | Cosine similarity over an in-memory array |
| LLMs | Google Gemini (free tier) or Anthropic Claude, called directly from the browser |
| Caching | IndexedDB, keyed by SHA-256 of the file |
| Frontend | Vanilla JavaScript, HTML and CSS, no framework or build step |

## Run locally

1. Clone the repo and open the folder in VS Code.
2. Start a local server, either with the **Live Server** extension or by running `python -m http.server`.
3. Open `http://localhost:8000` (or the Live Server address).

The first load downloads the embedding model (about 23 MB), which the browser then caches. Opening the file directly with `file://` can work, but a local server is more reliable.

## Using an API key

- **Gemini (free):** create a key in Google AI Studio and paste it into the key box.
- **Claude:** create a key in the Anthropic Console (API usage is paid) and switch the provider.

The key stays in the page and is never stored or sent anywhere except to the provider you chose. Don't commit a key to the repo.

## Design decisions

- **Page numbers travel with every chunk.** That one decision is what makes citations possible.
- **Overlap prevents cut-off sentences.** A fact that sits on a chunk boundary still appears whole in one chunk.
- **Noise filtering matters.** Table-of-contents lines and repeated page headers matched almost any keyword, so removing them improved the retrieved results.
- **A similarity threshold stops hallucinations.** Below it, the app refuses instead of asking the LLM to guess.
- **Safe rendering.** Model output is built with DOM nodes, never inserted as raw HTML.

## Limitations and next steps

- **Scanned PDFs** have no text layer, so they need OCR, which isn't included.
- **Math and layout** are flattened by PDF text extraction, so equations can look garbled.
- **Fixed chunking.** A smarter splitter could follow headings and sections.
- **Ranking can be improved** with hybrid keyword and vector search, or a re-ranking step.
- **Single document.** Multi-PDF search with `[file, page]` citations is the next feature.
- **Keys in the browser** are fine for a personal demo, but a production app should call the LLM through a backend.

## Author

Fathima Zahara · [GitHub](https://github.com/zaharaCodes)
