# Multimodal Retrieval-Augmented Generation for Operator Guidance Systems

A production-ready Retrieval-Augmented Generation (RAG) system designed for industrial machine operators. This multimodal assistant intelligently indexes official equipment manuals, links relevant technical imagery, and delivers step-by-step operational procedures through an interactive chat interface.

![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![Docker](https://img.shields.io/badge/docker-required-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## Overview

This system transforms dense technical manuals into accessible, context-aware guidance for machine operators. By combining text and vision embeddings with large language models, it provides real-time assistance directly on the shop floor.

### Key Capabilities

- 🔍 **Multimodal Retrieval**: Simultaneously searches text and visual content from technical documentation
- 🖼️ **Intelligent Image Matching**: Automatically identifies and displays relevant component diagrams and control panels
- 📋 **Structured Guidance**: Delivers numbered, step-by-step instructions tailored to specific equipment
- 💬 **Real-Time Assistance**: Interactive chat interface powered by Chainlit for immediate operator support
- 🏢 **Enterprise-Ready**: Dockerized deployment with GPU acceleration support for production environments
- 🔄 **Hot Reload**: Development-friendly with automatic code refresh

## Architecture

The system consists of two coordinated services running from a unified Docker environment:

```
┌─────────────────────────────────────────────────────────────┐
│                    Operator Query                            │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                 RAG Backend Engine                           │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Text      │  │    Vision    │  │   Hybrid     │      │
│  │ Embeddings  │  │  Embeddings  │  │   Retrieval  │      │
│  │  (FAISS)    │  │   (FAISS)    │  │   (Fusion)   │      │
│  └─────────────┘  └──────────────┘  └──────────────┘      │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│             Prompt Engineering & LLM                         │
│  • Context injection with retrieved documents                │
│  • Template-based structured output (Jinja2)                 │
│  • JSON response with steps + image references               │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              Chainlit UI Response                            │
│  • Formatted step-by-step instructions                       │
│  • Inline technical diagrams and component images            │
│  • Interactive clarification and follow-up questions         │
└─────────────────────────────────────────────────────────────┘
```

### Core Components

| Service | Purpose | Access |
|---------|---------|--------|
| **RAG Backend** | Jupyter/Gradio workspace for development and monitoring | http://localhost:8888 |
| **Chat Assistant** | Chainlit interface for operator interactions | http://localhost:8000 |

## Features

### 📚 Document Processing
- **PDF Ingestion**: Automated parsing of technical manuals and operator guides
- **Image Extraction**: Intelligent deduplication and cataloging of technical diagrams
- **Dual Indexing**: Separate FAISS vector stores for text (semantic) and vision (visual similarity)

### 🔎 Retrieval System
- **Hybrid Search**: Combines BM25 keyword matching with semantic vector search
- **Image Boosting**: Prioritizes visual content when diagrams enhance understanding
- **Machine-Specific Filtering**: Scopes retrieval to relevant equipment models

### 🤖 Response Generation
- **Structured Output**: Enforces JSON schema for consistent, parseable responses
- **Multimodal Grounding**: Links each instruction to relevant technical imagery
- **Safety Compliance**: Optional injection of domain-specific safety rules and guardrails

### 💻 User Interface
- **Chainlit Integration**: Modern, responsive chat interface optimized for industrial environments
- **Inline Image Display**: Automatic rendering of referenced diagrams within conversation
- **Session Management**: Persistent conversation history with context awareness

### 🛠️ Development & Operations
- **Hot Reload**: Real-time code updates without container restart
- **Comprehensive Logging**: Structured debug logs in JSONL format for analysis
- **Notebook Support**: Jupyter environment for experimentation and pipeline debugging
- **GPU Acceleration**: Optional CUDA support for faster embedding generation

## Technology Stack

| Category | Technologies |
|----------|-------------|
| **LLM Integration** | OpenAI API (GPT-4, GPT-4o-mini), LangChain |
| **Embeddings** | Sentence Transformers, OpenCLIP (multimodal) |
| **Vector Search** | FAISS (CPU & GPU variants) |
| **Web Framework** | Chainlit, Gradio |
| **Containerization** | Docker, Docker Compose |
| **Document Processing** | PyMuPDF, PDFPlumber |
| **Template Engine** | Jinja2 |

## Project Structure

```
multimodal-rag-operator-guidance/
├── app.py                           # Chainlit entry point
├── rag_backend.py                   # Core RAG engine (indexing, retrieval, generation)
├── main.py                          # Alternative CLI/API entry point
├── docker-compose.yml               # Multi-service orchestration
│
├── config/                          # Configuration files
│   └── system_prompt.txt           # LLM system instructions and guardrails
│
├── templates/                       # Jinja2 prompt templates
│   └── operator_prompt.j2          # Structured JSON output template
│
├── docker/                          # Dockerfile variants
│   ├── Dockerfile-cpu              # CPU-only build
│   ├── Dockerfile-cuda11           # CUDA 11.x GPU support
│   └── Dockerfile-cuda12           # CUDA 12.x GPU support
│
├── artifacts/                       # Generated assets (gitignored)
│   ├── manuals/                    # Source PDF documents
│   ├── images/                     # Extracted technical diagrams
│   ├── catalog.json                # Consolidated image metadata
│   ├── text_index.faiss            # Text embeddings vector store
│   └── vision_index.faiss          # Image embeddings vector store
│
├── notebooks/                       # Development notebooks
│   └── RAG_Operator_Guide.ipynb    # Full pipeline walkthrough
│
├── logs/                           # Runtime logs (gitignored)
│   └── debug_log_*.jsonl          # Per-session structured logs
│
├── references/                      # Legacy/reference implementations
│
├── .env.template                   # Environment variable template
├── .gitignore                      # Git exclusions
├── requirements_openai.txt         # Python dependencies
└── README.md                       # This file
```

## Quick Start

### Prerequisites

- **Docker** and **Docker Compose** installed
- **OpenAI API Key** (or compatible endpoint like Azure OpenAI, LocalAI)
- **Optional**: NVIDIA GPU + [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/) for GPU acceleration

### 1. Clone the Repository

```bash
git clone https://github.com/Sallamhamza/Multimodal-RAG-Operator-Guidance.git
cd Multimodal-RAG-Operator-Guidance
```

### 2. Configure Environment

Copy the template and configure your settings:

```bash
cp .env.template .env
```

Edit `.env` with your configuration:

```bash
# OpenAI Configuration
OPENAI_API_KEY=sk-your-key-here
LLM_MODEL=gpt-4o-mini
LLM_TEMPERATURE=0.2

# Machine Configuration
MACHINE_NAMES=SIF-400,SIF-410
DEFAULT_MACHINE_NAME=SIF-400

# Paths (container-relative)
PDF_DIR=artifacts/manuals
OUT_DIR=artifacts
IMAGES_DIR_NAME=images
CATALOG_JSON=artifacts/catalog.json

# Retrieval Settings
TOP_K=6
IMAGE_BOOST=1.4
DIMS=768

# Device Selection: cpu, cuda11, or cuda12
DEVICE=cpu
```

### 3. Build the Docker Image

```bash
# Build with default settings (CPU)
docker compose build

# Or rebuild from scratch
docker compose build --no-cache
```

### 4. Launch the Services

```bash
docker compose up
```

Access the interfaces:
- **Chat Assistant**: http://localhost:8000
- **Jupyter Backend**: http://localhost:8888

### 5. Add Your Manuals

Place PDF manuals in `artifacts/manuals/` directory. The system will automatically:
1. Extract and deduplicate images
2. Build FAISS indexes for text and vision
3. Generate a consolidated catalog

### 6. Start Chatting

Navigate to http://localhost:8000 and ask operator-focused questions:

```
"How do I reset the emergency stop on the SIF-400?"
"What does the red warning light on panel B mean?"
"Show me the startup procedure for machine SIF-410"
```

## Usage Examples

### Example 1: Troubleshooting

**User**: "The SIF-400 is showing error code E-302. What should I do?"

**Assistant Response**:
- Step-by-step troubleshooting guide
- Inline images of error location
- Sensor diagrams and wiring schematics
- Safety precautions

### Example 2: Routine Procedure

**User**: "What's the daily startup checklist for the SIF-410?"

**Assistant**:
- Numbered startup steps
- Control panel images with labeled buttons
- Safety equipment verification
- System health check procedures

## Configuration

### Environment Variables

Key settings in `.env`:

| Variable | Description | Default |
|----------|-------------|---------|
| `OPENAI_API_KEY` | OpenAI API authentication key | Required |
| `LLM_MODEL` | Model to use for generation | `gpt-4o-mini` |
| `LLM_TEMPERATURE` | Sampling temperature (0-1) | `0.2` |
| `TOP_K` | Number of documents to retrieve | `6` |
| `IMAGE_BOOST` | Multiplier for image relevance scores | `1.4` |
| `DIMS` | Embedding dimension | `768` |
| `DEVICE` | Compute device (cpu, cuda11, cuda12) | `cpu` |

### Prompt Customization

**Edit `templates/operator_prompt.j2`** to modify:
- Output JSON schema
- Instruction formatting
- Tone and verbosity
- Safety disclaimers

**Edit `config/system_prompt.txt`** for:
- Domain-specific guardrails
- Compliance requirements
- Behavioral constraints

## Development

### Local Development Without Docker

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements_openai.txt

# Run Chainlit locally
chainlit run app.py -w
```

### Debugging

**View Logs**:
```bash
docker compose logs -f rag-assistant
```

**Inspect Debug Logs**:
```bash
tail -f logs/debug_log_*.jsonl | jq
```

**Jupyter Notebook**:
- Access: http://localhost:8888
- Open: `notebooks/RAG_Operator_Guide.ipynb`
- Test individual pipeline components

### Hot Reload

Code changes are automatically reflected without restart since the repository is mounted into containers.

## Deployment

### Production Considerations

1. **Environment Isolation**: Use separate `.env` files for dev/staging/prod
2. **API Key Security**: Store secrets in secure vault (AWS Secrets Manager, Azure Key Vault)
3. **GPU Acceleration**: Use CUDA builds for faster embedding generation at scale
4. **Load Balancing**: Deploy multiple Chainlit instances behind nginx/traefik
5. **Monitoring**: Integrate with Prometheus/Grafana for metrics
6. **Logging**: Forward structured logs to Elasticsearch/Splunk

### Scaling

- **Horizontal**: Run multiple `rag-assistant` replicas behind a load balancer
- **Vertical**: Increase Docker resource limits for memory-intensive operations
- **Caching**: Implement Redis for frequently accessed embeddings/responses

## Troubleshooting

### Common Issues

**Issue**: CUDA out of memory
```bash
# Solution: Switch to CPU mode or reduce batch size
DEVICE=cpu docker compose up
```

**Issue**: OpenAI API rate limits
```bash
# Solution: Implement exponential backoff (already built-in)
# Or reduce concurrent requests
```

**Issue**: Slow embedding generation
```bash
# Solution 1: Use GPU acceleration
DEVICE=cuda12 docker compose up

# Solution 2: Reduce embedding dimensions
DIMS=384
```

**Issue**: Images not displaying in Chainlit
```bash
# Verify image paths in catalog.json match extracted images
# Check container volume mounts in docker-compose.yml
```

## Performance

### Benchmarks

- **Indexing**: ~50 pages/minute (CPU), ~200 pages/minute (GPU)
- **Query Latency**: 2-5 seconds end-to-end (depends on LLM provider)
- **Retrieval Time**: <100ms for 10K documents (FAISS)

### Optimization Tips

1. **Pre-build indexes** for production deployments
2. **Cache embeddings** for frequently queried documents
3. **Use GPU** for batch embedding operations
4. **Tune `TOP_K`** based on manual complexity
5. **Adjust `IMAGE_BOOST`** for visual content importance

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Development Workflow

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-capability`
3. Make changes and test thoroughly
4. Submit a pull request with clear description

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## Citation

If you use this system in research or production, please cite:

```bibtex
@software{multimodal_rag_operator_guidance,
  title={Multimodal Retrieval-Augmented Generation for Operator Guidance Systems},
  author={Hamza Sallam},
  year={2025},
  url={https://github.com/Sallamhamza/Multimodal-RAG-Operator-Guidance}
}
```

## Acknowledgments

- Built with [LangChain](https://github.com/langchain-ai/langchain) for LLM orchestration
- [Chainlit](https://github.com/Chainlit/chainlit) for the interactive UI
- [FAISS](https://github.com/facebookresearch/faiss) for efficient vector search
- [OpenCLIP](https://github.com/mlfoundations/open_clip) for vision embeddings

## Support

For questions, issues, or feature requests:
- Open an issue on [GitHub](https://github.com/Sallamhamza/Multimodal-RAG-Operator-Guidance/issues)
- Review existing documentation
- Contact the maintainers

## Roadmap

- [ ] Multi-language support for international deployments
- [ ] Voice interface for hands-free operation
- [ ] Offline mode with local LLM deployment
- [ ] Mobile application for tablet use
- [ ] Integration with CMMS systems
- [ ] AR overlay for visual component identification

---

**Built for the shop floor. Powered by AI.**
