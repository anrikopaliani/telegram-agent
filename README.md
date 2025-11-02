# Telegram AI Agent - "Karan"

A sophisticated AI-powered Telegram bot that roleplays as a Machine Learning Engineer named Karan. The bot uses LangGraph for conversational AI, retrieval-augmented generation (RAG) for personality consistency, and supports multimodal interactions including text, voice, and images.

## Features

- **🤖 AI-Powered Conversations**: Uses GPT-4o-mini for natural, context-aware responses
- **🎤 Voice Messages**: Generates realistic voice messages using ElevenLabs Text-to-Speech
- **📸 Image Generation**: Creates contextually relevant images using OpenAI's DALL-E
- **🖼️ Image Understanding**: Processes incoming images using GPT-4 Vision
- **🎙️ Voice Recognition**: Transcribes voice messages using Whisper
- **🧠 Memory Management**: 
  - Short-term memory using SQLite checkpointer
  - Long-term memory using ChromaDB vector store for biographical information
  - Automatic conversation summarization for context management
- **📚 RAG Integration**: Retrieves relevant biographical information from a PDF document
- **🔄 Adaptive Responses**: Intelligently routes between text, audio, and image responses

## Architecture

The bot is built using LangGraph with a state machine workflow that manages conversation flow, memory, and multimodal responses.

![Workflow Graph](workflow_graph.png)

### Key Components

1. **Router Node**: Analyzes incoming messages and determines the appropriate response type (text, audio, or image)
2. **Text Generation Node**: Generates conversational responses using GPT-4o-mini with access to retrieval tools
3. **Tool Node**: Retrieves relevant biographical information from the vector store
4. **Final Response Node**: Generates audio or images based on the response type
5. **Summarization Node**: Condenses conversation history when it exceeds 30 messages

## Prerequisites

- Python 3.12+
- OpenAI API key
- ElevenLabs API key
- Telegram Bot Token
- Google Drive (for downloading the biography PDF)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd telegram-agent
```

2. Install dependencies using `uv` (recommended) or `pip`:
```bash
uv sync
```

3. Create a `.env` file in the project root with the following variables:
```env
OPENAI_API_KEY=your_openai_api_key
ELEVENLABS_API_KEY=your_elevenlabs_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
```

## Setup

The notebook automatically handles:
- Loading environment variables from `.env`
- Downloading Karan's biography PDF from Google Drive
- Setting up ChromaDB vector store with biographical embeddings
- Initializing SQLite for conversation checkpointing

## Usage

### Running the Bot

Open the Jupyter notebook and run all cells:

```bash
jupyter notebook telegram-agent.ipynb
```

Or run the notebook in VS Code/Cursor IDE.

The bot will start with the message: "Karan is waking up ..."

### Interacting with the Bot

Once running, the bot can handle:

- **Text messages**: Natural conversation
- **Voice messages**: Automatically transcribed and processed
- **Images**: Analyzed and discussed in conversation
- **Voice requests**: Ask for voice messages and the bot will respond with audio
- **Image requests**: Ask for pictures and the bot will generate relevant images

### Example Interactions

```
User: "Hey! What's up buddy?"
Bot: [Responds as Karan with casual, friendly text]

User: "Can you send me a voice note?"
Bot: [Sends an audio message with realistic voice]

User: "Show me a picture of yourself"
Bot: [Generates and sends an image]
```

## Configuration

### Voice Settings

Modify the voice parameters in the notebook:
```python
voice_id = 'T8lgQl6x5PSdhmmWx42m'  # ElevenLabs voice ID
model_id = 'eleven_flash_v2_5'      # ElevenLabs model
```

### LLM Model

Change the OpenAI model:
```python
llm = ChatOpenAI(model="gpt-4o-mini")  # or "gpt-4o", "gpt-4", etc.
```

### Memory Settings

Adjust conversation summarization threshold:
```python
if len(messages) > 30:  # Summarize after 30 messages
    return "summarize_conversation_node"
```

## Project Structure

```
telegram-agent/
├── telegram-agent.ipynb      # Main Jupyter notebook
├── pyproject.toml            # Project dependencies
├── uv.lock                   # Dependency lock file
├── karan_biography.pdf       # Biographical information (downloaded)
├── workflow_graph.png        # LangGraph workflow visualization
├── short_term_memory.db      # SQLite conversation checkpoints
├── long_term_memory/         # ChromaDB vector store (created at runtime)
├── .env                      # Environment variables (create this)
└── README.md                 # This file
```

## Technical Details

### Dependencies

- **LangChain/LangGraph**: Orchestration and workflow management
- **OpenAI**: GPT-4o-mini for chat, DALL-E for images, Whisper for transcription
- **ElevenLabs**: Text-to-speech for voice messages
- **ChromaDB**: Vector database for biographical information
- **python-telegram-bot**: Telegram Bot API wrapper
- **PyPDF**: PDF document loading
- **Tenacity**: Retry logic for API calls

### Memory Architecture

- **Short-term**: SQLite-based checkpointing for conversation continuity
- **Long-term**: ChromaDB vector store with 1000-character chunks and 200-character overlap
- **Embeddings**: OpenAI `text-embedding-3-large` model

### Error Handling

The bot includes retry logic with exponential backoff:
- 3 retry attempts
- Exponential wait (2-10 seconds)
- Graceful error handling for API failures



## Limitations

- Response types are limited to text, audio, and images
- Voice generation requires ElevenLabs API credits

---

**Note**: This is an experimental project demonstrating advanced AI agent capabilities. Use responsibly and ensure compliance with all relevant terms of service for the APIs used.

