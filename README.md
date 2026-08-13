# Gov Contract Testing Engine

An automated validation and compliance testing tool for government contracts. This engine validates contracts against federal acquisition regulations and generates detailed compliance reports with actionable insights.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Scope](#project-scope)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Compliance Rules](#compliance-rules)
- [Architecture](#architecture)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

Government contracts must comply with complex federal regulations including the Federal Acquisition Regulation (FAR) and Defense Federal Acquisition Regulation Supplement (DFARS). Manual compliance checking is time-consuming and error-prone.

The **Gov Contract Testing Engine** automates this process by:
- Parsing government contracts in multiple formats
- Validating against regulatory compliance rules
- Identifying violations and risk indicators
- Generating comprehensive compliance reports
- Providing audit trails for compliance verification

## ✨ Features

### Core Capabilities

#### **1. Contract Ingestion**
- Upload and parse contracts in multiple formats:
  - PDF documents
  - Microsoft Word (.docx)
  - Plain text (.txt)
  - JSON/structured data
- Extract key contract metadata (parties, dates, amounts, effective dates)
- Support batch processing of multiple contracts
- Automatic text normalization and preprocessing

#### **2. Compliance Rules Engine**
- Comprehensive rules library based on:
  - Federal Acquisition Regulation (FAR) clauses
  - Defense Federal Acquisition Regulation Supplement (DFARS)
  - Agency-specific requirements
  - Industry best practices
- Rule categories:
  - **Required Clauses** — Must be present in contract
  - **Prohibited Clauses** — Must not be present
  - **Term & Condition Validation** — Verify specific terms
  - **Financial Thresholds** — Check monetary limits and constraints
  - **Risk Indicators** — Flag potentially problematic language

#### **3. Validation & Testing**
- Clause presence/absence verification
- Text pattern matching using regex
- Compliance scoring and grading
- Multi-severity violation detection (Critical, High, Medium, Low)
- Automated risk assessment
- Detailed violation diagnostics with line references

#### **4. Reporting**
- Overall compliance score and grade (A-F)
- Detailed violation list with severity levels
- Recommended remediation steps
- Contract summary and metadata
- Audit trail with timestamps
- Export formats:
  - PDF reports (formatted)
  - JSON (machine-readable)
  - CSV (spreadsheet-compatible)

#### **5. Integration & Access**
- **REST API** for programmatic integration
- **CLI Tool** for command-line usage
- **Dashboard** (optional, Phase 2)
- Webhook support for automated workflows

## 📊 Project Scope

### In Scope (MVP - Phase 1)
- Federal government contracts (US focus)
- Contract document analysis and parsing
- Rule-based compliance checking engine
- Compliance reporting and audit trails
- Multi-rule execution framework
- 20+ standard FAR/DFARS compliance rules
- Support for 3+ contract formats (PDF, DOCX, TXT)
- REST API and CLI interfaces

### Out of Scope (Future Phases)
- Contract drafting and generation
- Electronic signatures and workflow management
- Full document versioning and change tracking
- Advanced NLP/ML-based analysis
- Multi-language support
- Official compliance certification
- Real-time collaboration features

## 🛠 Tech Stack

### Suggested Technology

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Language** | Python 3.9+ | Core engine and API development |
| **Web Framework** | FastAPI | REST API and request handling |
| **PDF Parsing** | PyPDF2 / pdfplumber | Extract text from PDF documents |
| **Office Documents** | python-docx | Parse Word (.docx) files |
| **Rules Engine** | Custom rule processor | Flexible compliance rule execution |
| **Database** | SQLite / PostgreSQL | Store rules, results, and audit logs |
| **Testing** | pytest | Unit and integration testing |
| **Reporting** | Jinja2 + ReportLab | Generate PDF and formatted reports |
| **CLI** | Click | Command-line interface |
| **Documentation** | Sphinx / MkDocs | Auto-generated documentation |

## 📦 Installation

### Prerequisites
- Python 3.9 or higher
- pip or poetry package manager
- Git

### Setup

```bash
# Clone the repository
git clone https://github.com/bones1925/gov-contract-testing-engine.git
cd gov-contract-testing-engine

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run tests
pytest tests/

# Start the API server
uvicorn app.main:app --reload
```

## 🚀 Usage

### Command Line Interface

```bash
# Validate a single contract
gcte validate contract.pdf --output report.json

# Test against specific rules
gcte validate contract.pdf --rules far.json --severity high

# Batch process contracts
gcte batch-validate contracts/ --output results/

# View compliance rules
gcte rules list --category FAR

# Generate report
gcte report contract.pdf --format pdf --output compliance-report.pdf
```

### REST API

```bash
# Start API server
uvicorn app.main:app --host 0.0.0.0 --port 8000

# POST a contract for validation
curl -X POST http://localhost:8000/api/validate \
  -F "contract=@contract.pdf" \
  -F "rules=far.json"

# Get compliance results
curl http://localhost:8000/api/results/{contract_id}

# List available rules
curl http://localhost:8000/api/rules?category=FAR
```

### Python SDK

```python
from gcte import ContractValidator, ComplianceRules

# Initialize validator
rules = ComplianceRules.load('far_rules.json')
validator = ContractValidator(rules)

# Validate a contract
result = validator.validate('contract.pdf')

# Check results
print(f"Compliance Score: {result.score}")
print(f"Violations: {result.violation_count}")
print(f"Severity: {result.severity_level}")

# Export report
result.to_pdf('compliance_report.pdf')
result.to_json('compliance_data.json')
```

## 📖 API Documentation

### Endpoints

#### Validate Contract
```
POST /api/validate
Content-Type: multipart/form-data

Parameters:
- contract (file): Contract document to validate
- rules (file, optional): Custom rules JSON
- severity_filter (string, optional): Filter violations (critical, high, medium, low)

Response:
{
  "contract_id": "uuid",
  "timestamp": "2024-08-13T10:30:00Z",
  "compliance_score": 87.5,
  "grade": "B",
  "violation_count": 3,
  "violations": [
    {
      "rule_id": "FAR-52.212-1",
      "severity": "high",
      "message": "Required clause FAR 52.212-1 not found",
      "recommendation": "Add clause FAR 52.212-1 to contract"
    }
  ]
}
```

#### Get Results
```
GET /api/results/{contract_id}
```

#### List Rules
```
GET /api/rules?category=FAR&status=active
```

#### Generate Report
```
POST /api/report/{contract_id}
Parameters:
- format: pdf | json | csv
```

## 📋 Compliance Rules

### Rule Categories

#### **FAR (Federal Acquisition Regulation) Rules**
- Clause presence validation
- Flowdown requirements
- Small business requirements
- Competition requirements

#### **DFARS (Defense FAR Supplement) Rules**
- Defense-specific clause requirements
- Security and cybersecurity clauses
- Subcontractor flow-down obligations
- Military-specific compliance

#### **Agency-Specific Rules**
- Custom rules by federal agency
- Department-specific requirements
- Industry-specific compliance

### Rule Definition Format

```json
{
  "rule_id": "FAR-52.212-1",
  "category": "FAR",
  "severity": "critical",
  "type": "required_clause",
  "description": "Instructions to Offerors - Commercial Products and Commercial Services",
  "regulation_reference": "FAR 52.212-1",
  "validation_type": "clause_presence",
  "search_pattern": "52\\.212-1|instructions to offerors",
  "remediation": "Add the complete text of FAR clause 52.212-1 to the contract",
  "applicability": "All commercial contracts"
}
```

## 🏗 Architecture

### System Components

```
┌─────────────────────────────────────────────────────┐
│           Gov Contract Testing Engine                │
├─────────────────────────────────────────────────────┤
│                                                      │
│  ┌──────────────────────────────────────────────┐   │
│  │       REST API / CLI Interface                │   │
│  └──────────────┬───────────────────────────────┘   │
│                 │                                    │
│  ┌──────────────▼──────────────┐                    │
│  │   Contract Parser           │                    │
│  │  (PDF, DOCX, TXT, JSON)     │                    │
│  └──────────────┬──────────────┘                    │
│                 │                                    │
│  ┌──────────────▼──────────────┐                    │
│  │   Compliance Rules Engine   │                    │
│  │  (Rule Execution & Scoring) │                    │
│  └──────────────┬──────────────┘                    │
│                 │                                    │
│  ┌──────────────▼──────────────┐                    │
│  │  Report Generator           │                    │
│  │ (PDF, JSON, CSV Export)     │                    │
│  └──────────────┬──────────────┘                    │
│                 │                                    │
│  ┌──────────────▼──────────────┐                    │
│  │  Database / Audit Trail     │                    │
│  │ (Results, Rules, History)   │                    │
│  └──────────────────────────────┘                    │
│                                                      │
└─────────────────────────────────────────────────────┘
```

### Module Structure

```
gov-contract-testing-engine/
├── src/
│   ├── gcte/
│   │   ├── parser/           # Contract parsing
│   │   ├── rules/            # Compliance rules engine
│   │   ├── validator/        # Validation logic
│   │   ├── report/           # Report generation
│   │   ├── api/              # REST API
│   │   └── cli/              # CLI interface
├── tests/                    # Test suite
├── docs/                     # Documentation
├── rules/                    # Rule definitions (JSON)
├── requirements.txt          # Python dependencies
├── setup.py                  # Package configuration
└── README.md                 # This file
```

## 🧪 Testing

### Run Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=gcte tests/

# Run specific test file
pytest tests/test_parser.py

# Run with verbose output
pytest -v
```

### Test Categories

- **Unit Tests** — Individual component testing
- **Integration Tests** — Multi-component workflows
- **Compliance Tests** — Validation against known contracts
- **Performance Tests** — Parsing and rule execution speed

## 📈 Success Criteria (MVP)

- ✅ Validate contracts against 20+ standard FAR/DFARS clauses
- ✅ Support 3+ contract formats (PDF, DOCX, TXT)
- ✅ Generate accurate compliance reports with 95%+ precision
- ✅ Process standard contracts in <30 seconds
- ✅ Provide clear, actionable violation messages
- ✅ 90%+ test code coverage
- ✅ Complete API documentation

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Guidelines

- Follow PEP 8 style guide
- Add tests for new features
- Update documentation
- Write clear commit messages
- Reference related issues in PRs

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For questions, issues, or suggestions:

- **Issues**: [GitHub Issues](https://github.com/bones1925/gov-contract-testing-engine/issues)
- **Discussions**: [GitHub Discussions](https://github.com/bones1925/gov-contract-testing-engine/discussions)
- **Email**: (Add contact info)

## 🗺 Roadmap

### Phase 1 (MVP - Current)
- Core validation engine
- FAR/DFARS compliance rules
- CLI and REST API
- Basic reporting

### Phase 2
- Web dashboard
- Advanced reporting and analytics
- User authentication
- Rule customization UI

### Phase 3
- NLP/ML-based analysis
- Document versioning
- Automated remediation suggestions
- Agency-specific compliance modules

---

**Status**: 🚀 In Active Development

Last Updated: August 2024
