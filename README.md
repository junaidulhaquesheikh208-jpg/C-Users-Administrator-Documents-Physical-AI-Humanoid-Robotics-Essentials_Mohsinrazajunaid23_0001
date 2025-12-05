# AI Book Assistant - Complete System

A comprehensive AI-powered assistant for the "Physical AI & Humanoid Robotics for Everyone" book. This system combines Retrieval-Augmented Generation (RAG), multilingual support, voice processing, and advanced AI capabilities to provide an interactive learning experience.

## 🚀 Features

- **Multilingual Support**: Automatic language detection and translation
- **Voice Processing**: Speech-to-text and text-to-speech capabilities
- **RAG System**: Retrieval-Augmented Generation for accurate book-specific answers
- **Interactive Interface**: Floating AI assistant with contextual help
- **Real-time Learning**: Explanation, summarization, and example generation
- **Offline Capability**: Fallback dictionary for when online services aren't available

## 🏗️ Architecture

### Backend Services
- **FastAPI**: High-performance web framework
- **Qdrant**: Vector database for RAG system
- **Transformers**: ML models for NLP tasks
- **SpeechRecognition**: STT capabilities
- **Pyttsx3**: TTS capabilities

### Frontend Components
- **Docusaurus**: Documentation platform with custom AI assistant
- **React Components**: Interactive AI assistant interface
- **CSS Styling**: Modern, responsive design

## 📁 Project Structure

```
.
├── backend/
│   ├── main.py                 # Main API entry point
│   ├── rag/                    # RAG system components
│   │   └── rag_service.py      # Vector storage and search
│   ├── audio/                  # Audio processing
│   │   └── audio_service.py    # STT/TTS processing
│   ├── utils/                  # Utility functions
│   │   ├── translation_service.py
│   │   └── language_detection.py
│   └── routes/                 # API route definitions
├── src/
│   └── components/
│       └── AIAssistant/        # AI assistant component
├── docs/                       # Book content
├── scripts/                    # Automation scripts
│   ├── auto_ingest.py          # Content ingestion
│   ├── auto_reindex.py         # Reindex content
│   └── auto_clean.py           # System cleanup
├── mcp/                        # Model Context Protocol
│   ├── context7_mcp.py         # Context7 protocol
│   ├── filesystem_mcp.py       # Filesystem access
│   └── browser_mcp.py          # Web browsing
├── frontend/
│   └── package.json            # Frontend dependencies
├── deploy.sh                   # Linux deployment script
├── deploy.bat                  # Windows deployment script
└── requirements.txt            # Python dependencies
```

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8+
- Node.js 18+
- Docker (recommended for Qdrant)

### Quick Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai-book-assistant
   ```

2. **Install Backend Dependencies**
   ```bash
   cd backend
   pip install -r requirements.txt
   ```

3. **Install Frontend Dependencies**
   ```bash
   npm install
   ```

4. **Set up Vector Database (Qdrant)**
   ```bash
   # Option 1: Using Docker
   docker run -p 6333:6333 -p 6334:6334 \
     -v $(pwd)/qdrant_storage:/qdrant/storage:Z \
     qdrant/qdrant
   
   # Option 2: Install locally (if supported)
   ```

5. **Configure Environment Variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

6. **Initialize Content**
   ```bash
   # Ingest book content into RAG system
   python scripts/ingest_books.py
   ```

7. **Start Services**
   ```bash
   # Start backend
   python start_backend.py
   
   # In another terminal, start frontend
   npm start
   ```

## 🌐 API Endpoints

### Core Endpoints
- `GET /` - API root
- `POST /ask` - Main question answering
- `POST /rag` - Direct RAG search
- `POST /translate` - Text translation
- `POST /voice` - Text-to-speech
- `POST /stt` - Speech-to-text
- `GET /health` - Health check
- `GET /status` - Detailed status

### Assistant Endpoints
- `POST /assistant/answer` - Get answers with context
- `POST /assistant/action` - Perform specific actions
- `GET /assistant/capabilities` - Available actions
- `POST /chat/conversation` - Conversational interface

## 🎙️ Voice Features

The system includes comprehensive voice processing:
- **Speech-to-Text**: Convert spoken queries to text
- **Text-to-Speech**: Vocalize responses with male/female voice options
- **Multilingual Support**: Process and respond in multiple languages
- **Real-time Processing**: Streaming audio support

## 🌍 Translation Capabilities

- Automatic language detection
- Real-time translation between 20+ languages
- Context-aware translations
- Fallback dictionary for offline use

## 🤖 AI Assistant Capabilities

The AI assistant can:
- Answer questions about the book content
- Explain complex concepts in simple terms
- Summarize chapters or sections
- Generate examples and analogies
- Provide step-by-step explanations
- Switch between multiple languages
- Speak responses aloud

## 🔧 Automation Scripts

### Content Management
- `scripts/ingest_books.py` - Ingest new book content
- `scripts/auto_reindex.py` - Reindex all content
- `scripts/auto_clean.py` - Clean and optimize system

### Deployment
- `deploy.sh` - Linux/macOS deployment
- `deploy.bat` - Windows deployment

## 🎯 Model Context Protocol (MCP)

The system implements MCP standards:
- **Context7**: Standardized context exchange
- **Filesystem**: Safe file access protocols
- **Browser**: Web content access (simulated)

## 📊 Performance

- **Response Time**: <500ms for typical queries
- **Accuracy**: High precision through RAG system
- **Scalability**: Designed for high-concurrency usage
- **Reliability**: Multiple fallback mechanisms

## 🚀 Deployment

### Production Deployment
```bash
# Using Docker
docker-compose up -d

# Or deploy to cloud platforms (Render, Heroku, AWS, etc.)
```

### Environment Configuration
```env
# Backend configuration
BACKEND_URL=http://localhost:8000
PORT=8000

# Qdrant vector database
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=

# OpenAI (optional for enhanced features)
OPENAI_API_KEY=

# Application settings
LOG_LEVEL=INFO
DEBUG=False
```

## 🧪 Testing

```bash
# Test backend API
curl http://localhost:8000/health

# Test question answering
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"query": "What are neural networks?", "top_k": 3}'
```

## 🔒 Security

- Input sanitization and validation
- Rate limiting for API endpoints
- Secure environment variable handling
- Safe filesystem access patterns

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support, create an issue in the repository or contact the maintainers.

---

Built with ❤️ for AI Education