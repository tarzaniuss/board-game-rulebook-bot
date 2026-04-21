# 🎲 Board Game Rulebook Bot

A Telegram bot that answers questions about board game rules using RAG (Retrieval-Augmented Generation). Built entirely in N8N without writing backend code — the entire pipeline from PDF ingestion to AI response is orchestrated visually.

**Try it live:** [@board_game_rulebook_bot](https://t.me/board_game_rulebook_bot)

---

## Demo

| Bot Profile | Game Search | Q&A Session | Exit |
|:-----------:|:-----------:|:-----------:|:----:|
| ![Profile](assets/screenshot-1.png) | ![Search](assets/screenshot-2.png) | ![QA](assets/screenshot-3.png) | ![Exit](assets/screenshot-4.png) |

---

## Tech Stack

| Category | Technology |
|----------|-----------|
| Automation | N8N (self-hosted via Docker) |
| LLM | Groq — llama-3.3-70b-versatile |
| Embeddings | Cohere — embed-multilingual-v3.0 (1024D) |
| Vector Database | Pinecone |
| Session & Cache | Redis Cloud |
| Rulebook Source | rule-book.org API |
| Messaging | Telegram Bot API |
| Infrastructure | AWS EC2 + Nginx + Let's Encrypt |
| AI Framework | LangChain (Agent, Vector Store, Embeddings, Text Splitter) |

---

## Architecture

```
User Message / Callback
        ↓
   Telegram Bot API
        ↓
   N8N Workflow
   ┌──────────────────────────────────────┐
   │  Message Branch   │  Callback Branch  │
   │  ─────────────    │  ─────────────── │
   │  Session check    │  Spam protection  │
   │  AI Agent (RAG)   │  PDF download     │
   │  Search flow      │  Pinecone index   │
   └──────────────────────────────────────┘
        ↓                      ↓
   Groq LLM              Cohere Embeddings
   Pinecone Search        Pinecone Upsert
   Redis Session          Redis Locks
```

---

## How RAG Works in This Bot

RAG (Retrieval-Augmented Generation) means the bot doesn't rely on the LLM's general knowledge — it retrieves the actual rulebook content and uses it as context for the answer. Here's the full flow:

**Indexing phase** (happens once per game):
1. User selects a game from the inline keyboard
2. Bot downloads the official PDF from rule-book.org
3. PDF is parsed and split into 500-character chunks with 50-character overlap
4. Each chunk is converted into a 1024-dimensional vector using Cohere Multilingual embeddings
5. Vectors are stored in Pinecone with `game_id` as metadata for filtering

**Query phase** (happens on every question):
1. User asks a question (e.g. "How do monasteries score points?")
2. The question is converted into a vector using the same Cohere embedding model
3. Pinecone performs a similarity search — finds the top 5 chunks most semantically similar to the question
4. Retrieved chunks + user question are passed to Groq LLM as context
5. LLM generates an answer based **only** on the retrieved rulebook content
6. If no relevant chunks are found, bot responds: "I couldn't find this in the rulebook"

This approach ensures the bot never invents rules — every answer is grounded in the actual PDF document.

---

## What Was Built

### External API Integration — rule-book.org
The entire content layer of this bot depends on the rule-book.org API. Without it there would be no game data and no PDFs to index. The API provides two key endpoints: a search endpoint that accepts a game name and returns a list of matching games with their IDs and display names, and a rules endpoint that returns the official PDF rulebook for a given game ID. When a user types a game name, the bot queries the search endpoint and formats the results as a Telegram inline keyboard with up to 5 options. Once the user selects a game, the rules endpoint is called to download the PDF binary, which then enters the indexing pipeline.

### RAG Pipeline
The full RAG pipeline is built using LangChain components orchestrated in N8N — Default Data Loader for PDF parsing, Recursive Character Text Splitter for chunking, Cohere Embeddings for vectorization, and Pinecone Vector Store for storage and retrieval. The AI Agent uses a ReAct pattern — it first calls the Pinecone search tool, receives the relevant chunks, then generates a final answer. The metadata filter (`game_id`) ensures the agent only retrieves chunks from the currently selected game, not from other games stored in the same index.

### Session Management
User sessions are stored in Redis with a 10-minute TTL. Each time the bot responds to a question, the session TTL is refreshed — so active conversations never expire mid-session. A separate `searching:user_id` key tracks whether the user is in game search mode or Q&A mode, which solves the UX problem of expired sessions sending questions to the search engine instead of showing a proper "session expired" message.

### Anti-Spam & Concurrency Protection
Telegram resends `callback_query` events if it doesn't receive a response quickly enough — which caused duplicate indexing and message spam during long PDF processing. This was solved by storing a `processing:user_id:game_id` key in Redis immediately after receiving the callback. Any subsequent duplicate callbacks check this key first and stop if processing is already in progress.

### UX: Edit Message Instead of Spam
Initially, the bot sent a new "Rulebook loaded!" message after indexing — but during long operations Telegram would resend the callback multiple times, flooding the chat. The solution was to send a single "⏳ Loading..." message at the start, save its `message_id` in Redis, and then edit that same message to "✅ Rulebook loaded!" after indexing completes. This gives the user a clean, single-message experience with no spam.

### Correct State Ordering
An important bug was identified where the "✅ Loaded!" message appeared before the session was actually set in Redis. This meant users who immediately asked a question received "No games found" because their session wasn't ready yet. The fix was reordering the nodes: `SET session` → `Edit message`, ensuring the session exists before the user is notified they can ask questions.

### Language Detection
The AI Agent prompt instructs the LLM to detect the user's language from their question and respond in that same language — including error messages. This makes the bot usable without any language configuration.

### PDF Size Guard
Large PDFs (over 5.6MB) caused failures in the Pinecone indexing pipeline. A file size check was added before indexing begins — oversized files are rejected with a clear user-facing error message.

### Game Caching
Once a game's rulebook is indexed in Pinecone, the `game:game_id = indexed` key is stored in Redis permanently (no TTL). Subsequent users selecting the same game skip the entire download and indexing process — they get an instant session with no wait time.

---

## Technical Challenges & Solutions

**Challenge:** Telegram resends callback_query during long operations, causing duplicate processing.  
**Solution:** Redis lock (`processing:user_id:game_id`) checked before any work begins.

**Challenge:** "Loaded" message appearing before session was ready, causing first question to fail.  
**Solution:** Reordered pipeline — SET session before editing the loading message.

**Challenge:** No way to distinguish expired session from new user — both triggered game search.  
**Solution:** `searching:user_id` state key — set after `/start`, `/exit`, or session expiry message. Only cleared after game selection.

**Challenge:** Static IP changing after AWS EC2 stop/start, breaking Telegram webhook.  
**Solution:** AWS Elastic IP allocated and associated with the instance for a permanent static address.

**Challenge:** N8N interface slow on t3.micro (1GB RAM).  
**Solution:** Separated development (local Docker + ngrok) from production (AWS EC2). All changes made locally, then exported JSON imported to production.

---

## Workflow

![N8N Workflow](assets/workflow.png)

The entire bot runs as a single N8N workflow with two main branches triggered by the Telegram Trigger node. The message branch handles user text input — checking session state, routing to AI Agent or game search. The callback branch handles inline keyboard selections — managing the full PDF download, parsing, embedding, and indexing pipeline.

---

## What I Learned

- How to design and implement a full RAG pipeline — from document ingestion to vector search to LLM response generation
- How vector databases work in practice — embedding dimensions, metadata filtering, similarity search
- Practical session management patterns using Redis — TTL, locks, state keys
- Telegram Bot API edge cases — callback_query resending, edit vs send message, chat actions
- AWS EC2 deployment — security groups, Elastic IP, Nginx reverse proxy, SSL with Let's Encrypt
- The importance of operation ordering in async workflows — a subtle bug where message appeared before session was set caused real UX issues
- No-code/low-code orchestration with N8N as a serious tool for building production AI pipelines
