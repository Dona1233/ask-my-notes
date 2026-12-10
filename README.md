# Ask My Notes

Upload your PDFs, ask questions in a chat page, and get answers drawn only from your notes, with the source file and page shown. If the answer isn't in your notes, it says so.

## How it works

1. **Find**: PDFs are cut into small overlapping pieces and stored in ChromaDB. A question retrieves the 4 best-matching pieces.
2. **Add**: The pieces and the question are combined into one prompt.
3. **Answer**: Groq's LLM answers using only those pieces.

```
React (chat UI) -> FastAPI (/ask, /upload) -> ChromaDB (search) -> Groq (answer)
```

## Tech stack

| Part | Tool |
|------|------|
| Frontend | React + Vite |
| Backend | FastAPI + Uvicorn |
| Vector store | ChromaDB |
| LLM | Groq (`openai/gpt-oss-120b`) |
| PDF parsing | pypdf |

## Features

- Answers grounded in your PDFs, with source file and page
- Honest "Not found in your notes." for off-topic questions
- Upload PDFs from the web page
- Notes counter, clear chat, dark mode

## Project structure

```
ask-my-notes/
├── backend/
│   ├── docs/             # your PDFs
│   ├── ingest.py         # reads PDFs, chunks, saves to ChromaDB
│   ├── test_search.py    # tests search without the AI
│   ├── main.py           # FastAPI server
│   └── requirements.txt
└── frontend/
    └── src/
        ├── App.jsx
        └── App.css
```

## Setup

**Requirements:** Python 3.11 or 3.12 (64-bit), Node.js 22.12+ (24 or 26 LTS recommended), a free [Groq API key](https://console.groq.com).

### Backend (Windows, Command Prompt)

```
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Create `backend/.env`:

```
GROQ_API_KEY=your_key_here
```

Put 1 to 3 text-based PDFs in `backend/docs`, then:

```
python ingest.py
uvicorn main:app --reload
```

Check `http://localhost:8000` shows `{"status":"running","pieces":...}`.
Interactive API docs: `http://localhost:8000/docs`.

On Mac/Linux use `python3` and `source venv/bin/activate`.

### Frontend

In a second terminal:

```
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## API

| Method | Route | Purpose |
|--------|-------|---------|
| GET | `/` | Status and number of stored pieces |
| POST | `/ask` | Body `{"question": "..."}`. Returns `answer` and `sources` |
| POST | `/upload` | Upload a PDF and add it to the notes box |

## Troubleshooting

- **500 on `/ask`**: check the uvicorn terminal. Most common cause is a retired Groq model name. Check [Groq deprecations](https://console.groq.com/docs/deprecations) and update `model=` in `main.py`.
- **0 pieces or "Not found"**: make sure PDFs are in `backend/docs` and run `python ingest.py`. Scanned image PDFs have no text and won't work.
- **401 / Invalid API key**: check `.env` has no quotes or spaces, then restart uvicorn.

## Notes

- Never commit `.env`. It is listed in `.gitignore`.
- `notes_db/` (the vector store) is rebuilt by running `python ingest.py`.

## Credits

Built following the "Build Your Own AI App" workshop guide, then extended with upload, clear chat, notes counter and dark mode.
