---
title: AI Data Security & Privacy
image: images/research/icon_ppai.png
keywords:
  - Trusted Execution Environments (TEEs)
  - AI Data Loss Prevention (AI-DLP) & Prompt Sanitization
  - Private LLM Inference & Retrieval
  - Collaborative Learning & Secure Aggregation
---

[![A RAG app adds an internal secret to an employee’s prompt. Inside the AI-DLP gateway, a purple trusted execution environment encloses the prompt sanitizer and its policy check. The gateway sends the sanitized prompt to the external model or blocks a prohibited request. The answer returns to the employee.][research-figure]][research-figure]

[research-figure]: {{ '/images/research/ppai.png' | relative_url }}?v=88c2b33ac9ed

A prompt sanitizer has to read the very information it is meant to protect. We focus on **trusted execution environments (TEEs)** among the privacy-enhancing technologies (PETs) for this task. In the **AI data loss prevention (AI-DLP)** gateway shown above, hardware isolates the sanitizer’s code and working memory from the surrounding host software. Inside that boundary, the sanitizer inspects the original prompt and applies the organization’s policy before anything is sent to an external model.

## AI-DLP & Prompt Sanitization Inside a TEE

An employee asks an AI assistant for information. With retrieval-augmented generation (RAG), the application adds passages from internal records to the question. Those passages can introduce a secret the employee never typed. In the figure, the sanitizer inside the TEE removes the secret and keeps the details the external model needs to answer. When policy prohibits sending the request altogether, the gateway blocks it. [AI Gateway request blocking](https://developers.cloudflare.com/ai-gateway/features/dlp/set-up-dlp/)

We study **prompt sanitization** at this boundary. Removing a name can still leave a person identifiable from the surrounding details. Removing too much can deprive the model of the evidence it needs. We evaluate privacy by testing what the provider can infer from the request and what the answer reveals. We evaluate utility by checking whether the answer the employee receives is faithful to the source and useful for the original task. [Prεεmpt, NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s1277-paper.pdf) · [VAGUE-Gate, IJCNLP–AACL 2025](https://aclanthology.org/2025.ijcnlp-long.194/)

We collaborate with Datarmor on AI-DLP [Platform](https://datarmor.ai/product-pii/).

## TEE-Based Private Inference & Retrieval

Before trusting a remote service with a private query, how can a client check which software will handle it? **Remote attestation** lets the client check evidence about the TEE and its workload against an expected configuration. Our work on MeetGo explored this question for remote applications on FPGA hardware. [MeetGo, IEEE Access](https://doi.org/10.1109/ACCESS.2021.3069223) · [Remote attestation architecture](https://www.rfc-editor.org/rfc/rfc9334.html)

For private AI services, we study which parts of retrieval and inference need to run inside the TEE. If a protected model receives a confidential query, what might the search index or application logs still reveal outside that boundary? We examine that exposure alongside the latency and memory cost of protecting more of the workload.

These questions also shape commercial AI infrastructure. In 2026, Intel Capital participated in [confidential AI company OPAQUE’s $24 million Series B](https://www.intelcapital.com/opaque-raises-24m-series-b-at-300m-valuation-to-advance-confidential-ai-for-the-enterprise/).

We collaborate with PrivyWorks on private inference.

## Privacy-Preserving Collaborative Learning

How can several organizations train or fine-tune a shared model when each holds data the others cannot inspect? In **federated learning**, each participant trains locally and shares model updates. Those updates create a privacy question of their own. **Secure aggregation**, for example, lets a coordinator combine participants’ updates while concealing individual contributions. We are interested in what the shared result can still reveal, how well the model learns, and how much communication the protection requires. [Federated learning](https://proceedings.mlr.press/v54/mcmahan17a.html) · [Secure aggregation](https://research.google/pubs/practical-secure-aggregation-for-privacy-preserving-machine-learning/)

## Where This Research Leads

Korea’s Personal Information Protection Commission (PIPC) identifies the risk of personal data exposure during AI training and inference as a priority in its [2026–2030 technology roadmap](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&mCode=C020010000&nttId=12162).

If you want to assess AI privacy risks at an agency such as the PIPC, protect subscriber data at a telecom operator, or build AI services that handle sensitive information, two skills are essential: tracing what each party can learn from a system and testing whether its safeguards work in practice. Students develop both through this research.
