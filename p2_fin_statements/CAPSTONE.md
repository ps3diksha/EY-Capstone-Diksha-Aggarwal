# Capstone #2 Conversational Financial Statement Analyzer

Name: ____________ · Lab VM: hgenai__ · Date: 12 Dec 2026

> ✏️ How to fill this: write short, plain sentences under each heading (25+ words per section).
> The lines starting with > are hints — they do not count. EY scores this document with the evaluation sheet.
> Tip: run `python day3/labs/lab7_capstone.py` first — it writes graph.mmd and eval_report.md that you can paste here.

## 1. Problem and user
The Financial Statement Analyzer is designed to make financial analysis easier and faster for credit analysts. It helps users understand the financial position of Kaveri Textiles Ltd and Sahyadri Foods Ltd by answering questions about financial data, ratios, trends, and possible risks. It provides useful insights to support credit decisions, while final verification and approval remain the responsibility of authorized professionals.

## 2. Architecture
The application uses a LangGraph-based workflow to manage financial analysis. It first understands the user's request by identifying the company, financial year, and type of question. A supervisor then assigns tasks to the numbers analyst or notes reader. The writer prepares a response using the collected information, while guardrails check its accuracy. Sensitive reports are sent for human approval before the final response is shared.

## 3. Integration points and design decisions
The application uses four tools to collect financial data, calculate ratios, identify trends, and search annual reports. All calculations are done using Python to avoid incorrect AI-generated numbers. The agent provides source references for important financial information. If certain details are missing from the reports, it informs the user instead of guessing or assuming there are no risks.

## 4. How to run
From the repository root, run `python day3/labs/lab7_capstone.py --kit p2` for the basic evaluation. Run `python day3/labs/lab7_capstone.py --kit p2 --stretch` to include bonus tests and full-document requirements. For targeted debugging, use `--only T3`, `--only T5`, or `--only G1`. Inspect the generated `graph.mmd` and `eval_report.md` in the kit directory.

## 5. Agentic depth
The workflow does more than answer with a single prompt. It interprets user intent, chooses between specialized analysts, invokes financial and notes tools, synthesizes their findings, and applies a guardrail before releasing an answer. Conditional edges support different routes for out-of-scope questions, numerical requests, notes requests, and review-sensitive work. The design should prevent unnecessary tool calls and circular delegation.

## 6. Enterprise readiness
A production deployment should authenticate users, authorize access to company data, minimize sensitive information in logs, and record tool calls and approval decisions for audit. Tool requests should have bounded execution time, retry limits, and clear failure behavior. Human approval must pause sensitive recommendations before publication. Source provenance, monitoring, and cost budgets should be configured and tested before wider deployment.

## 7. Governance and evaluation
The evaluation uses golden questions, refusal tests, guardrail unit tests, approval-gate checks, and structural graph checks. Every answer should cite financial evidence where possible and distinguish verified facts from inference. A human reviewer should approve credit committee recommendations before release. The evaluation report records passed tests, failure reasons, latency, graph structure, and model usage for review and presentation.

## 8. Limitations and next steps
The agent covers a limited set of companies and fiscal years, and source notes may be incomplete. Language-model outputs can misinterpret financial context or overstate conclusions when evidence is missing. Before production use, verify ratio definitions, add regression tests for interest coverage and approval interrupts, improve guardrail coverage, validate source citations, and perform supervised user acceptance testing.
