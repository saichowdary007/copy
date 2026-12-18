The best approach is freeze the existing agent harness, establish an evaluation baseline, identify failure gaps through traces, and make surgical fixes without changing working behavior.

Do not keep modifying system prompts, routing logic, or orchestration whenever you encounter a new edge case. Without regression evaluations, this eventually creates a fragile system where fixing one problem introduces another.

Anthropic and OpenAI recommend trace-based evaluation, regression testing, and outcome-based grading for production agentic systems. Anthropic +1

1. Freeze → Evaluate → Diagnose → Patch

01

Freeze harness

Version the current working architecture.

02

Establish baseline

Capture successful and unsuccessful scenarios.

03

Identify gaps

Analyze execution traces and isolate root causes.

04

Surgical fix

Modify only the responsible component.

05

Regression evaluation

Verify the fix and preserve existing capabilities.

06

Promote new baseline

Version the improved harness.

2. What exactly should you freeze?

Component	Freeze
Orchestration	Agent loop, routing, handoffs
Prompts	System and subagent instructions
Tools	MCP definitions, input/output schemas
Model	Model version and inference configuration
Context	Memory, compaction and retrieval strategy
Execution	Retry, timeout, fallback and termination logic
Guardrails	Permissions and validation rules
Output	Response schemas, citations, chart contracts
Environment	Dependencies and runtime configuration

Create a Git tag for the current baseline:

git tag -a harness-v1.0 -m "Agent harness baseline"
git push origin harness-v1.0

Freeze the configuration and behavioral contracts, not the production database or live knowledge base. Use controlled data snapshots for reproducible evaluations.

3. Build a gap detection matrix

For your orchestrator with a RAG agent and a Data agent using MCP tools, isolate failures into the following categories.

Gap	Where to fix
Wrong agent selected	Router
Incorrect tool selected	Tool descriptions or selection logic
Incorrect tool arguments	Parameter validation
Incorrect KPI calculation	Backend business logic
Missing knowledge	RAG retrieval or indexing
Hallucinated values	Grounding and output validation
Lost conversational context	Context management
Incorrect chart	Response schema or chart transformation
Unnecessary tool calls	Execution policy
Incomplete response	Completion criteria

Fix at the source, not at the final response layer. Adding instructions to the main system prompt should not be the default solution.

4. Maintain two evaluation suites

Regression suite

Protect existing working capabilities.

Must not deteriorate after a fix.

Capability suite

Capture known failures and unsupported scenarios.

Must improve with targeted fixes.

Start with 30–50 representative test cases rather than building a massive evaluation framework.

Each newly discovered bug becomes a permanent test case. Run important scenarios multiple times because agent behavior is nondeterministic.

5. Define release gates

These are suggested initial acceptance criteria, not industry benchmark results.

Metric	Suggested target
Critical regression tests	100% pass
Routing accuracy	≥98%
Tool argument validity	100%
KPI numerical accuracy	100%
Unsupported numerical claims	0
Unauthorized tool execution	0
Response schema validity	100%
P95 latency increase	≤10%
Token consumption increase	≤10%

Use deterministic assertions against database results for financial metrics and KPIs. Use LLM-as-a-judge primarily for semantic correctness, relevance and response completeness.

6. Automate the gap-fixing workflow

Since you’re using VS Code Copilot, you can implement this without introducing another orchestration framework.

Use a simple repository structure:

agent/
evals/
  regression/
  capability/
  fixtures/
  graders/
  runner.ts
  baseline.json
  gap-registry.json
.github/
  copilot-instructions.md
  workflows/agent-evals.yml

7. Instructions to give your coding agent

You can put this directly into your Copilot instructions.

Treat the existing agent harness as a stable behavioral baseline.

* Do not redesign, refactor, or extend the architecture unless explicitly requested.
* Reproduce the reported failure before modifying implementation.
* Inspect execution traces and identify the first incorrect decision.
* Add a failing evaluation case that reproduces the gap.
* Apply the smallest root-cause fix.
* Preserve existing interfaces, tool contracts, routing behavior, and working capabilities.
* Do not introduce hardcoded user-query patterns or unnecessary prompt instructions.
* Run targeted evaluations followed by the complete regression suite.
* Compare correctness, latency, token usage, and tool-call counts against the baseline.
* Reject changes that introduce critical regressions.
* Report the root cause, modified files, evaluation results, and remaining gaps.
* Do not modify existing evaluation expectations merely to make a failing implementation pass.

8. Recommended tooling

Requirement	Tool
Evaluation runner	Promptfoo
Agent execution tracing	Langfuse or existing telemetry
Deterministic assertions	Jest / Pytest
Regression automation	GitHub Actions
Gap analysis and patching	GitHub Copilot
Harness versioning	Git

You don’t necessarily need LangGraph, additional evaluator agents, or a self-healing orchestration layer.

Engineering references

* Anthropic — Demystifying evals for AI agents⁠￼
* OpenAI — Macro Evals for Agentic Systems⁠￼
* Anthropic — Building Effective Agents⁠￼

My recommendation for your system: freeze the architecture, continuously expand the evaluation dataset, and allow controlled changes to individual components. Make the evaluation suite—not the prompt—the primary mechanism for improving reliability.

I have assumed your existing two-subagent architecture is functionally stable. I haven’t inspected your actual repository or execution traces, so the specific gaps and acceptance thresholds still need to be validated against your implementation.


For structured data extraction from PDFs and conversion into Excel or JSON, PaddleOCR is the strongest overall choice among the libraries we discussed. However, plain OCR and document structure recognition are two different capabilities.

1. Overall ranking — Python and Node.js

This ranking prioritizes table reconstruction, rows, columns, headers, merged cells, document layout and structured output.

Rank	Library	Language	Structured extraction	Excel export
1	PaddleOCR-VL 1.8	Python	Excellent	Conversion required
2	PaddleOCR PP-StructureV3	Python	Excellent	Native
3	RapidOCR + RapidTable	Python	Very good	Conversion required
4	docTR	Python	Very good	Conversion required
5	Scribe.js	Node.js	Good	Native
6	PaddleOCR.js	JavaScript	Text and coordinates	Custom
7	EasyOCR	Python	Text and coordinates	Custom
8	OCRmac	Python	Text and coordinates	Custom
9	ppu-paddle-ocr	Node.js	Text and coordinates	Custom
10	Tesserocr	Python	Limited structure	Custom
11	Pytesseract	Python	Limited structure	Custom
12	Tesseract.js	Node.js	Limited structure	Custom
13	Tesseract WASM	JavaScript	Limited structure	Custom
14	TrOCR	Python/JS	Primarily text recognition	Custom

PaddleOCR PP-StructureV3 and Scribe.js support native XLSX export. RapidTable reconstructs tables into HTML, while docTR supports layout analysis and table reconstruction. GitHub +3

2. Actual benchmark scores

OmniDocBench v1.6, as of December 17, 2026, provides standardized document parsing and table recognition results.

Document table extraction benchmark

Table TEDS score · Higher is better

Youtu-Parsing-Omni

97.13

PaddleOCR-VL 1.8

96.63

PaddleOCR-VL 1.6

94.76

MinerU2.5-Pro

93.42

GLM-OCR

92.83

PaddleOCR-VL 1.5

91.67

DeepSeek-OCR 2

83.89

GPT-5.2

82.95

Marker

65.77

Source: OmniDocBench v1.6 full evaluation. GitHub

PaddleOCR-VL 1.8 achieves:

Overall parsing

97.43

Table recognition

96.63

Table structure

98.33

These are benchmark similarity scores, not guaranteed percentages of correctly extracted financial values.

3. Best libraries without generative LLMs

If your corporate environment restricts generative models and external APIs, I would prioritize these:

Rank	Library	Best suited for
1	PP-StructureV3	Complex scanned PDFs and financial statements
2	RapidOCR + RapidTable	Lightweight CPU-based table extraction
3	docTR	Document layout and structured recognition
4	Scribe.js	Node.js-based PDF-to-Excel extraction
5	EasyOCR	General text extraction

4. Best libraries by input file type

You should not use OCR for everything. Native PDFs and Excel files can often be parsed directly, preserving exact values.

Input	Recommended library
Scanned PDF	PaddleOCR PP-StructureV3
Complex scanned financial statement	PaddleOCR-VL
Digital PDF with selectable text	pdfplumber
Digital PDF containing tables	Camelot
Excel .xlsx	openpyxl
Excel data analysis	pandas
Excel in Node.js	ExcelJS
Scanned PDF to Excel in Node.js	Scribe.js
Image containing tables	RapidOCR + RapidTable

Direct extraction avoids unnecessary OCR recognition errors. PyPI +2

5. Recommended production architecture

For enterprise financial documents, I would implement the following hybrid approach:

Input document

PDF / Excel / Image

File type detection

Digital PDF

pdfplumber

Camelot

Scanned PDF

PaddleOCR

PP-StructureV3

Excel

openpyxl

pandas

Data normalization and validation

Numeric values, headers, totals, dates and schemas

Structured JSON / Excel / Database

Packages to check in JFrog first

pip install paddleocr paddlepaddle
pip install pdfplumber camelot-py
pip install openpyxl pandas

My recommendation: Start with PP-StructureV3, pdfplumber and openpyxl. These three cover most enterprise document extraction requirements without needing a generative LLM.

Limitations: There is no single standardized head-to-head benchmark covering all 14 libraries, so the overall library ranking combines published benchmarks and documented capabilities. Your private JFrog package availability and pretrained model availability remain unverified.
