# LexGuard

LexGuard is a multi-agent contract risk review system designed to analyze commercial contracts, identify potential legal and negotiation risks, verify relevant legal grounds through controlled web search, and generate structured review reports.

The current version focuses on building and testing the agent workflow first. Backend, database, and user interface integration will be added in later development phases.

---

## 1. Project Overview

LexGuard aims to support contract review by combining document parsing, multi-agent reasoning, legal source verification, and structured report generation.

The system receives a contract file, extracts its content, analyzes key clauses, verifies legal concerns using a whitelist-based legal search tool, and produces a report containing identified risks, legal references, negotiation guidance, and suggested clause revisions.

This project is intended as a practical prototype for experimenting with agent workflows on Gemini Enterprise Agent Platform (GEAP).

---

## 2. Main Objectives

The main objectives of this project are:

* Build a multi-agent workflow for contract risk analysis.
* Extract and structure contract clauses from PDF or DOCX files.
* Detect potentially risky or unfavorable clauses.
* Verify legal concerns using trusted legal sources through a controlled search tool.
* Generate structured outputs in JSON and Markdown.
* Keep source logs for traceability and review.
* Prepare the system for future backend and database integration.

---

## 3. Current Scope

The current implementation does not include a full backend or frontend. The system is designed to run as a local or remote agent pipeline.

Current scope:

* Input contract files from a local folder.
* Extract text from PDF or DOCX files.
* Split contract content into clauses.
* Run a multi-agent analysis pipeline.
* Use a legal search tool with whitelisted legal sources.
* Generate review reports as JSON and Markdown files.
* Store outputs in a local `outputs/` directory.

Out of scope for the current phase:

* Web-based upload interface.
* User authentication.
* Full database storage.
* Dashboard or frontend UI.
* Large-scale document management.
* Full legal knowledge base.

These features are planned for later phases.

---

## 4. System Architecture

The system follows a multi-agent workflow:

```text
User Contract File
→ Main Agent: Legal Orchestrator
→ Subagent 1: Verification & Compliance Agent
→ Legal Search Tool
→ Subagent 2: Solution & Revision Provider
→ Main Agent: Report Aggregation
→ JSON / Markdown Report
```

### Main Agent: Legal Orchestrator

The Main Agent coordinates the overall workflow.

Responsibilities:

* Receive the contract file.
* Call the document reading tool.
* Extract and structure contract clauses.
* Send clauses to the Verification & Compliance Agent.
* Send verified risks to the Solution & Revision Provider.
* Aggregate the final report.
* Save the report output.

### Subagent 1: Verification & Compliance Agent

This agent analyzes contract clauses and identifies potential risks.

Responsibilities:

* Review important contract clauses.
* Detect suspicious, unfavorable, or potentially non-compliant terms.
* Generate legal questions for verification.
* Call the legal search tool when legal grounding is required.
* Return verified risks with legal basis and source references.

### Subagent 2: Solution & Revision Provider

This agent generates practical solutions based on verified risks.

Responsibilities:

* Receive verified risks from Subagent 1.
* Generate negotiation guidance.
* Suggest safer rewritten clauses.
* Avoid introducing new legal claims not supported by verified sources.

### Legal Search Tool

The legal search tool is used to verify legal concerns using trusted sources.

It should only retrieve results from whitelisted domains such as:

```text
vbpl.vn
chinhphu.vn
moj.gov.vn
quochoi.vn
thuvienphapluat.vn
```

The tool returns:

* Search query
* Source title
* Source URL
* Source domain
* Snippet
* Retrieval timestamp

---

## 5. Repository Structure

```text
lexguard/
├── agents/
│   ├── main_agent.py
│   ├── verification_agent.py
│   └── revision_agent.py
│
├── tools/
│   ├── read_document_file.py
│   ├── legal_search_tool.py
│   └── save_analysis_report.py
│
├── services/
│   ├── document_reader.py
│   ├── clause_extractor.py
│   └── report_builder.py
│
├── prompts/
│   ├── main_agent_prompt.md
│   ├── verification_agent_prompt.md
│   └── revision_agent_prompt.md
│
├── data/
│   └── sample_contracts/
│
├── outputs/
│   ├── report.json
│   └── report.md
│
├── tests/
│   ├── test_document_reader.py
│   ├── test_legal_search_tool.py
│   └── test_pipeline.py
│
├── main.py
├── requirements.txt
├── .env.example
└── README.md
```

---

## 6. Planned Workflow

```text
1. Load a contract file from data/sample_contracts/
2. Extract raw text from the file
3. Split the contract into structured clauses
4. Send the clauses to the Verification & Compliance Agent
5. Generate legal questions for suspicious clauses
6. Search trusted legal sources using the legal search tool
7. Verify legal concerns using retrieved sources
8. Send verified risks to the Solution & Revision Provider
9. Generate negotiation guidance and proposed rewrites
10. Build the final report
11. Save the report as JSON and Markdown
```

---

## 7. Expected Output Format

The final report should contain structured risk information.

Example:

```json
{
  "contract_review_report": {
    "contract_id": "C001",
    "total_risks_found": 1,
    "detailed_risks": [
      {
        "risk_id": "RISK_001",
        "clause_id": "CL_001",
        "clause_title": "Penalty Clause",
        "original_text": "The penalty shall be 20% of the total contract value.",
        "risk_level": "HIGH",
        "risk_title": "Potentially excessive contractual penalty",
        "analysis": {
          "reason": "The penalty rate may exceed the legal limit applicable to commercial contracts.",
          "legal_basis": "Article 301 of the Vietnamese Commercial Law 2005",
          "sources": [
            {
              "title": "Vietnamese Commercial Law 2005",
              "url": "https://...",
              "domain": "thuvienphapluat.vn",
              "retrieved_at": "2026-06-03T10:30:00"
            }
          ]
        },
        "solutions": {
          "negotiation_guide": "Request the counterparty to adjust the penalty rate to comply with the legal limit.",
          "proposed_rewrite": "The contractual penalty shall be agreed by the parties but must not exceed the maximum rate permitted by applicable law."
        },
        "confidence": 0.85,
        "needs_human_review": true
      }
    ]
  }
}
```

---

## 8. Environment Setup

This project can be set up using either `venv` or `conda`. Python 3.14 is used as the target Python version for this project.

### Option 1: Using venv

Create a virtual environment:

```bash
python3.14 -m venv .venv
```

Activate the environment:

```bash
source .venv/bin/activate
```

For Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Option 2: Using conda

Create a conda environment with Python 3.14:

```bash
conda create -n lexguard python=3.14
```

Activate the environment:

```bash
conda activate lexguard
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Environment Variables

Create a `.env` file from the example file:

```bash
cp .env.example .env
```

Example `.env` file:

```env
GOOGLE_API_KEY=your_api_key
SEARCH_API_KEY=your_search_api_key
SEARCH_ENGINE_ID=your_search_engine_id
```

### Notes

If some libraries do not fully support Python 3.14 yet, use Python 3.12 or Python 3.13 as a fallback environment version.

Example fallback with conda:

```bash
conda create -n lexguard python=3.12
conda activate lexguard
pip install -r requirements.txt
```

---

## 9. Running the Pipeline

Run the local pipeline with a sample contract:

```bash
python main.py --file data/sample_contracts/sample_contract.pdf
```

Expected outputs:

```text
outputs/sample_contract_report.json
outputs/sample_contract_report.md
```

---

## 10. Development Phases

### Phase 1: Local Agent Pipeline

* Build document reading tool.
* Build clause extraction logic.
* Build legal search tool.
* Build Main Agent.
* Build Verification & Compliance Agent.
* Build Solution & Revision Provider.
* Generate JSON and Markdown reports.

### Phase 2: GEAP Integration

* Deploy or test the agent workflow on Gemini Enterprise Agent Platform.
* Connect tools to the deployed agent.
* Test the workflow using remote calls.
* Analyze latency and tool execution time.

### Phase 3: Backend Integration

A backend will be added after the core agent pipeline is stable.

Planned backend features:

* Upload contract files through an API.
* Store contract metadata.
* Store extracted clauses.
* Store risk findings and legal sources.
* Store generated reports.
* Provide report retrieval endpoints.
* Support future frontend integration.

Possible backend stack:

```text
FastAPI
PostgreSQL
Google Cloud Storage
```

### Phase 4: Evaluation and Optimization

* Prepare test contracts with known risks.
* Compare expected risks with agent output.
* Evaluate source quality and citation correctness.
* Measure latency and search tool usage.
* Improve prompts and tool-calling behavior.
* Add stricter output validation.

---

## 11. Limitations

LexGuard is not a replacement for professional legal advice.

Current limitations:

* The system depends on the quality of extracted contract text.
* Scanned PDFs may require OCR support.
* Legal search results may vary depending on query quality.
* The system only uses whitelisted sources, but source interpretation still requires caution.
* High-risk findings should be reviewed by a qualified legal professional.

---

## 12. Future Improvements

Planned improvements include:

* Backend API integration.
* PostgreSQL storage for reports and source logs.
* Web-based upload and report viewing interface.
* OCR support for scanned PDFs.
* Better clause segmentation.
* Automated evaluation dataset.
* Agent performance optimization.
* Optional caching for repeated legal searches.
* More structured audit trail for legal source usage.

---

## 13. Disclaimer

This project is for research, prototyping, and educational purposes. The generated analysis and suggested revisions should be reviewed by legal professionals before being used in real contracts.
