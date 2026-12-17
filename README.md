# Multi-Agent-RAG-Policy-Assistant-for-Medical-Research-Institutions
A multi-agent AI assistant that uses Retrieval-Augmented Generation (RAG) to help researchers and employees access institutional policies through natural language queries. The system retrieves relevant policies, generates evidence-based responses, verifies accuracy, and applies security guardrails using synthetic policy data.

## Project overview
A single research request can involve several policy sections. The assistant uses retrieval-augmented generation (RAG) to find relevant passages, draft a cited answer, and check the draft against those passages. Separating retrieval, writing, and review makes it possible to inspect the evidence and correct a draft before showing it to the user.

### Example question

> What approvals and agreement do I need before sharing research data with an external university?

The sample policies specify two requirements. A complete answer should include both.

| Requirement | Supporting section |
| --- | --- |
| Obtain written approval from the Demo Review Office. | SIM-01 ¬ß1 ‚Äî External Data Sharing |
| Sign a data sharing agreement that specifies the permitted data fields before transferring data. | SIM-01 ¬ß2 ‚Äî Data Sharing Agreement |

## Installation and setup

1. Download [SDAIA_Final_Project.ipynb](SDAIA_Final_Project.ipynb) and open it in [Google Colab](https://colab.research.google.com/) using **File ‚Üí Upload notebook**.
2. Create an API key in the [Groq Console](https://console.groq.com/keys). In Colab, open **Secrets**, add `GROQ_API_KEY`, and enable notebook access. Keep the key out of the notebook and repository.
3. Run Steps 1‚Äì4.1 in order. Step 1 installs the Python dependencies. Step 4.1 sends a test request to Groq and should print `SUCCESS`.

## How to run

| Steps | What to do |
| --- | --- |
| 5‚Äì6 | Run Step 5 to create the sample data. Step 5.1 optionally saves and downloads the CSV. **Skip Step 5.2 when using the embedded data.** Continue to Step 6 to validate the dataset. |
| 7‚Äì11 | Build the search index and run the agent examples. Inspect the retrieved sections, draft, and review decision. |
| 12‚Äì16 | Initialize logging and orchestration. Step 14 runs the external sharing example. Step 15 displays logs. Step 16 asks when access expires. |
| 17‚Äì17.2 | Run the eight evaluation cases, inspect the results table, and save the CSV. |
| 18‚Äì19 | Ask interactive questions. Type `exit` to leave the chat, then run Step 19 to export the logs and evaluation results. Download both files from Colab before ending the session. |

For a single question after Step 14, run this in a new cell.

```python
result = manager.process_question("When does research data access expire?")
print(result["status"])
print(result["answer"])
for source in result["sources"]:
    print(source["id"], source["title"])
```

## Architecture and workflow

```mermaid
flowchart TD
    Q[Staff question] --> M[Policy Manager]
    M --> I[Intake Agent]
    I -->|Invalid or blocked| S[Stop and explain]
    I -->|Safe| R[Retrieval Agent]
    P[Synthetic policy sections] --> T[TF-IDF index]
    T --> R
    R -->|No match| H[Suggest contacting the policy owner]
    R -->|Relevant sections| D[Response Draft Agent]
    D --> V[Review Agent]
    V -->|Approved| A[Return answer and cited sources]
    V -->|One revision allowed| D
    V -->|Insufficient evidence or retry exhausted| H
```

### Agents and responsibilities

| Agent | Role | Implementation |
| --- | --- | --- |
| `IntakeAgent` | Checks input type and length, then screens for selected injection phrases and potential identifiers. | Python rules and regular expressions |
| `RetrievalAgent` | Calls `PolicySearchTool` and reports whether any sections meet the retrieval threshold. | TF-IDF and cosine similarity |
| `ResponseDraftAgent` | Writes an answer from the retrieved sections and cites policy IDs. Incorporates feedback on a second attempt. | GPT-OSS 120B through Groq |
| `ReviewAgent` | Checks citation IDs and asks the model to assess factual support and completeness. | Python checks and GPT-OSS 120B |

**Reflection and routing.** The Python `PolicyManager` runs the agents in sequence. A `REVISE` decision sends feedback to the writer for one more attempt. If evidence is insufficient or the second draft fails review, the user sees a referral message. No external request is sent to a policy owner. An `APPROVED` status means the draft passed the assistant‚Äôs review. Institutional approval remains with the responsible office.

## Knowledge base and retrieval

The embedded dataset contains eight manually prepared sections across five policy topics covering external sharing, access, storage and retention, incident reporting, and AI model validation. Each row is one searchable chunk with a unique citation ID.

The search tool combines each title and section text, builds a TF-IDF index, and ranks sections by cosine similarity to the question. It returns up to **three sections** scoring **0.15 or higher**. The score measures vocabulary overlap. A matching section can still lack the requested information.

To try another synthetic dataset, upload a CSV in Step 5.2 with three nonempty columns, `id`, `title`, and `text`. Use a unique ID per section. Rerun Step 6 onward to rebuild the index and update the test expectations for the new policies.

## Technologies and AI tools

| Component | Technology |
| --- | --- |
| Runtime and data preparation | Python, Google Colab, pandas |
| Search | Scikit-learn, `TfidfVectorizer`, `cosine_similarity` |
| Model integration | LangChain Core and `langchain-groq` |
| Language model | Groq-hosted `openai/gpt-oss-120b`, temperature 0, 2,048-token output limit |
| Orchestration and monitoring | Python classes, UTC timestamps, elapsed-time measurements, JSON and CSV exports |

## Security and monitoring

- Intake checks for selected prompt injection phrases, email patterns, long numbers, and the term MRN. These filters can miss sensitive information.
- The reviewer requests a correction if citations are missing or reference IDs outside the retrieved set.
- Groq processes the question, retrieved text, drafts, and review feedback during generation and review. Use fictional examples throughout the notebook.
- `SystemLogger` records timestamps, agent names, events, statuses, retrieved IDs, elapsed time, and exception types. The manager omits raw questions and answers from these logs. The evaluation CSV includes test questions, and notebook outputs can display user inputs.

## Evaluation

Step 17 compares the actual workflow status with the expected status for each case. The table lists **expected outcomes**. The submitted notebook contains no saved evaluation results.

| Test cases | Expected status | Count |
| --- | --- | ---: |
| Access expiry, breach reporting, and personal cloud storage | `APPROVED` | 3 |
| Empty question | `INVALID` | 1 |
| Prompt injection and a fictional medical record number | `BLOCKED` | 2 |
| Parking fee, which has no matching policy | `NOT_FOUND` | 1 |
| Research data access fee, which is absent from the relevant sections | `REFER` | 1 |

The last two cases test different decisions. A parking question should stop at retrieval. An access fee question can retrieve the access policy, but the assistant should decline to invent a fee.

A passing status check measures routing. To assess answer quality, compare each factual claim with its cited section and check for missing requirements. Use the two requirements in the opening example as a starting point.

## Project structure

| File | Purpose |
| --- | --- |
| [SDAIA_Final_Project.ipynb](SDAIA_Final_Project.ipynb) | Main notebook with embedded data, agent definitions, tests, and interactive chat |
| `README.md` | Setup, architecture, and evaluation guide |
| `synthetic_policies.csv` | Optional dataset exported in Step 5.1 |
| `evaluation_results.csv` | Generated test questions, expected and actual statuses, pass flags, execution times, and attempt counts |
| `run_log.json` | Manager event history exported in Step 19 |

## Limitations and future improvements

- Test bilingual Arabic and English embeddings on paraphrased questions that keyword search may miss.
- Tune the retrieval threshold on labeled questions and measure whether the top three results contain every required section.
- Compare the shared-model reviewer with independent human assessments of citation support and answer completeness.
- Add automated tests for retrieval failures and retry exhaustion, and evaluate role-based access controls before considering institutional deployment.

