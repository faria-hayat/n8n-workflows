# n8n Workflows

n8n workflows built while learning AI automation (Kamran AI course), December 2026.

## Workflows

| File | Workflow | What it does | Workspace | Date |
| --- | --- | --- | --- | --- |
| `invoice-parser.json` | Invoice Parser | Form upload of a PDF invoice, extracts 8 fields with the Information Extractor, appends a row to the "Invoice details" Google Sheet, then drafts an email to the CEO with a Basic LLM Chain and a Structured Output Parser (subject + body) and sends it via Gmail. Tested end-to-end 6 Dec 2026. | hamzaameer | Dec 2026 |
| `whatsapp-drafts-test.json` | whatsapp draft test | Reads leads from a Google Sheet, builds a WhatsApp greeting draft per lead with Edit Fields, and appends the drafts to a Drafts tab. Drafts only, nothing is sent. | fariahamza | Nov 2026 |
| `chatbot.json` | Chatbot | Chat Trigger to an AI Agent (Gemini 3 Flash Preview) with Simple Memory (10-message context window). | fariahamza | Nov 2026 |
| `chain-versus-agent.json` | Chain vs agent | Chat Trigger to an IF node: if the message says "Agent" it goes to an AI Agent, otherwise to a Basic LLM Chain. Compares agent vs chain behaviour. | fariahamza | Nov 2026 |
| `rag-dentist-demo.json` | RAG dentist demo | Chat Trigger to an AI Agent with a Pinecone Vector Store tool (index `dentist-knowledge`, embeddings `gemini-embedding-001`, dimension 3072). A separate Form Trigger branch inserts documents into the same index. | fariahamza | Nov 2026 |
| `gmail-label.json` | gmail label | Gmail AI Triage (learning build): Gmail trigger classifies incoming mail as Lead / Client / Invoice from subject + snippet, and replies on the Lead branch. Client and Invoice replies and the label step are still to be added. | fariahamza | Nov 2026 |
| `ch24-learning.json` | lead capture | Chapter 24 learning workflow: Gmail trigger, Edit Fields (question-text from the mail body), Google Drive download of the course FAQ PDF, Extract from File, Basic LLM Chain answers from the PDF, Gmail reply in the same thread. | fariahamza | Nov 2026 |
| `ch24-sirs-workflow.json` | gmail auto reply mails | Chapter 24 production workflow (teacher's design): Gmail trigger (label "customer support", every minute) to an AI Agent with a Pinecone retrieve tool (index `course-faq`), Gmail reply in the same thread. A Form Trigger branch inserts new FAQs into Pinecone. Verified live 3 Dec 2026. | fariahamza | Dec 2026 |
| `create-second-pinecone-index-demo.json` | Create Second Pinecone Index - Demo | HTTP Request that creates a schema-free Pinecone index via the API (POST https://api.pinecone.io/indexes, header X-Pinecone-API-Version 2026-04). Console-created indexes carry a document schema that n8n cannot insert into; API-created indexes do not. | fariahamza | Nov 2026 |
| `agent-and-chain-understanding.json` | Agent and chain understanding | Learning experiment comparing an AI Agent (with memory) and a Basic LLM Chain on the same chat input. | fariahamza | Nov 2026 |
| `trigger-nodes.json` | trigger nodes | Practice workflow for trigger nodes: Manual Trigger, Schedule Trigger and Webhook trigger. | fariahamza | Nov 2026 |
| `invoice-parser-fariahamza.json` | My workflow | The first, partial Invoice Parser build in fariahamza: Form Trigger, Extract from File, Information Extractor (model not yet connected). The completed version is `invoice-parser.json` in the hamzaameer workspace. | fariahamza | Dec 2026 |
| `dental-leads.json` | My workflow | Dental leads webhook: Webhook (POST) to Edit Fields to a Code validation node to Google Sheets append to a Gmail welcome message. | fariahayat | Nov 2026 |
| `lead-triage-test.json` | Lead Triage - Test | Gmail trigger (label `n8n-test`) to an IF node on the subject containing "quote": warm leads go to the Warm sheet tab, the rest to the Cold tab. | fariahayat | Nov 2026 |

## Notes

- **About these files:** the live n8n exports were downloaded to the user's computer. The files in this repo are faithful reconstructions built from the recorded build notes (node types, settings, field mappings, sheet IDs) for each workflow, so they can be re-imported and re-connected. They are not byte-identical n8n exports.
- **Credentials:** no API keys, passwords or tokens are stored in this repo. Workflow files reference credential names only (for example "Google Gemini (PaLM) Api account", "Pinecone account", "Gmail account"). After importing a workflow, re-select your own credentials in n8n.
- **Import:** in n8n, open a workflow, use More actions > Import, and choose the JSON file. Then reconnect credentials and, where a Google Sheet or Drive file is used, re-select the sheet/file.
- **Workspaces:** `hamzaameer` is the current active workspace. `fariahamza` and `fariahayat` trials have ended; their workflows are kept here for reference and reuse.
