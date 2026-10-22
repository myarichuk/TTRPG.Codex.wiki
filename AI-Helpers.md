# AI Helpers

TTRPG.Codex can use an AI chat model to draft things for you. It is **entirely optional**, and **nothing
is sent to any model until you click an AI button**. You bring your own model: there is no built-in
service and no subscription.

## What it can do

| Where | Button | What it does |
|---|---|---|
| **Cast** | **Create with AI** | Turns a one-line concept into a draft character or NPC, using only the classes, species and items in your Library |
| **Character sheet → History** | **Write with AI / Rewrite with AI** | Writes or polishes a character's backstory (what players can read) |
| **Character sheet → DM notes** | **Draft with AI** | Drafts private notes about an NPC without contradicting the sheet |
| **Character sheet → Level up** | **Suggest level N** | Advice on the next level: what it brings and which picks fit |
| **A session's page** | **Draft with AI** (once for the recap, once for the DM summary) | A player-facing recap from the log and notes, and a private DM summary that also sees secrets |
| **Wiki editor** | **Expand with AI** | Expands rough notes into a linked wiki page |

What the AI writes is a **draft**: a character it creates opens in the sheet for you to check, and bios
come back into the editor until you press **Save changes**. It can only pick things that really exist in
your Library, and values it gets wrong (an unknown id, a number out of range) are dropped rather than
saved.

Player-facing drafts are built only from what players can see. Secret rolls and private notes are used
only for the DM's own summaries.

## Setting it up

Click your name in the header, then **AI settings**.

![AI settings](images/app-ai-settings.png)

Choose a **Service**:

| Service | Good for |
|---|---|
| **OpenRouter** (pre-selected) | One key, hundreds of models. A good default |
| **OpenAI**, **Groq**, **Mistral** | Their own models and keys |
| **Ollama (local)**, **LM Studio (local)** | A model running on your own computer: free, private, no key |
| **Custom (OpenAI-compatible)** | Any server that speaks the `/v1/chat/completions` format |

Fill in the **Base URL** (pre-filled for the presets), the **Model** name and, for online services, your
**API key**, then **Save provider**. **Test** checks that it answers.

Each person sets up their own provider, so the DM can use AI without the players seeing the key. Keys are
stored **encrypted** on the computer running TTRPG.Codex.

### Costs

Online services charge you (usually fractions of a cent per draft). Local models are free but need a
reasonably capable computer. If you do not set anything up, the AI buttons just tell you no provider is
configured.

## Privacy

When you click an AI button, the text it needs (a concept, a sheet summary, session notes) is sent to the
service **you** chose. Use a local model if you do not want anything to leave your computer. The AI never
sees anything on its own.
