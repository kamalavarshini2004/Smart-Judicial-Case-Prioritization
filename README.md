# Multi-Agent LLM System for Smart Judicial Case Prioritization

An intelligent decision-support system that assists judicial administrators in prioritizing court cases objectively, transparently, and efficiently using a Multi-Agent LLM architecture.

## Overview

This system models the judicial ecosystem as a cooperative multi-agent system, where specialized AI agents collaborate to analyze cases and generate prioritization recommendations. The system does not replace judges but acts as an AI-assisted scheduling and analysis layer.

## Architecture

The system consists of 5 specialized agents:

1. **Case Analysis Agent**: Analyzes legal documents to extract key attributes (case type, parties, deadlines, relief sought)
2. **Urgency Assessment Agent**: Evaluates time sensitivity based on legal mandates
3. **Complexity Evaluation Agent**: Estimates legal complexity by analyzing documents and precedents
4. **Backlog Optimization Agent**: Balances workload across judges and courtrooms
5. **Fairness & Compliance Agent**: Ensures adherence to legal rules and detects bias

## Features

- **Multi-Agent Architecture**: Cooperative agents using LangChain for orchestration
- **Local LLM Support**: Optimized for Legal-BERT, LLaMA-3, and Mistral models
- **Document Processing**: PDF/DOC parsing with OCR support
- **Vector Storage**: FAISS or ChromaDB for semantic search and precedent matching
- **Explainable AI**: Natural language explanations for prioritization decisions
- **Mock Data Generator**: Synthetic legal documents for testing and development
- **RESTful API**: FastAPI-based API for integration

## Requirements

- Python 3.9+
- NVIDIA GPU with CUDA support (recommended, NVIDIA T4 or better)
- 16GB+ RAM
- 50GB+ disk space (for models)

## Installation

1. **Clone the repository** (or navigate to the project directory):
```bash
cd "smart judicial case prioritization"
```

2. **Create a virtual environment**:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**:
```bash
pip install -r requirements.txt
```

4. **Set up environment variables**:
```bash
cp .env.example .env
# Edit .env and add your HuggingFace token if needed
```

5. **Install Tesseract OCR** (for document OCR):
   - Windows: Download from [GitHub](https://github.com/UB-Mannheim/tesseract/wiki)
   - Linux: `sudo apt-get install tesseract-ocr`
   - macOS: `brew install tesseract`

6. **Download models** (models will be downloaded automatically on first use):
   - Legal-BERT: `nlpaueb/legal-bert-base-uncased`
   - Mistral: `mistralai/Mistral-7B-Instruct-v0.2` (or use LLaMA-3 if available)

## Configuration

Edit configuration files in the `config/` directory:

- `config/config.yaml`: Main system configuration (models, paths, API settings)
- `config/agent_config.yaml`: Agent-specific parameters and scoring weights

## Usage

### Running the API Server

```bash
python -m src.api.main
```

The API will be available at `http://localhost:8000`

### API Endpoints

- `POST /prioritize`: Submit a case for prioritization
- `POST /batch_prioritize`: Process multiple cases
- `GET /explain/{case_id}`: Get explanation for a priority decision
- `GET /health`: System health check

### Using Mock Data

Generate synthetic legal documents for testing:

```python
from src.data.mock_data_generator import MockDataGenerator

generator = MockDataGenerator()
case_doc = generator.generate_case(
    case_type="criminal",
    urgency_level="high",
    complexity="medium"
)
```

### Example: Prioritizing a Case

```python
from src.orchestration.agent_orchestrator import AgentOrchestrator

orchestrator = AgentOrchestrator()
result = orchestrator.prioritize_case(
    document_path="path/to/case.pdf",
    case_id="CASE-2024-001"
)

print(f"Priority Score: {result.priority_score}")
print(f"Explanation: {result.explanation}")
```

## Project Structure

```
smart-judicial-case-prioritization/
├── src/
│   ├── agents/           # Agent implementations
│   ├── document_processing/  # PDF/DOC parsing and OCR
│   ├── feature_extraction/   # Legal NER and entity extraction
│   ├── orchestration/        # Multi-agent coordination
│   ├── explainability/       # Explanation generation
│   ├── vector_store/         # Vector database integration
│   ├── models/              # LLM management
│   ├── data/                # Data loaders and generators
│   └── api/                 # FastAPI application
├── config/                  # Configuration files
├── tests/                   # Unit tests
├── data/                    # Data directories
└── requirements.txt
```

## Development

### Running Tests

```bash
pytest tests/ -v
```

### Code Structure

- **Agents**: Implemented in `src/agents/` with a base class and specialized agent subclasses
- **Document Processing**: Handles PDF/DOC parsing and OCR in `src/document_processing/`
- **LLM Integration**: Model loading and inference in `src/models/`
- **Orchestration**: Multi-agent coordination using LangChain in `src/orchestration/`

## UN SDG Alignment

This project aligns with **UN Sustainable Development Goal 16** (Peace, Justice and Strong Institutions):
- **Target 16.3**: Promote the rule of law and ensure equal access to justice for all
- **Expected Impact**: 25-35% reduction in average case pendency (simulation-based)
- **Transparency**: Explainable AI ensures transparent decision-making

## Limitations and Ethics

- This system **does not replace judges** but assists in administrative prioritization
- All decisions should be reviewed by judicial administrators
- The system is designed to reduce bias, but regular audits are recommended
- Model performance depends on training data quality and relevance

## License

[Add your license here]

## Contributing

[Add contributing guidelines here]

## Contact

[Add contact information here]

