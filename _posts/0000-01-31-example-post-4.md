---
title: AI Data Security & Privacy
image: images/research/icon_ppai.png
keywords:
  - AI Data Loss Prevention (AI-DLP)
  - Private LLM-RAG
  - Collaborative Learning
  - PETs (HE/MPC/TEE)
---

[![An employee asks “I need info”. The RAG app adds internal context containing a secret. The DLP gateway removes the secret before sending the prompt to an external model, which returns a useful answer to the employee. A separate branch shows where a prohibited request stops.][research-figure]][research-figure]

[research-figure]: {{ '/images/research/ppai.png' | relative_url }}?v=9bad23cd3bf8

Who gets to see the data behind an AI answer? A company may use an external model to work with internal records, a user may need to keep a query private, and several organizations may want to train a model together while keeping their records local. We study how **data loss prevention (DLP)** and **privacy-enhancing technologies (PETs)** can protect that information while keeping it useful for inference and training.

## AI-DLP & Prompt Sanitization

An employee asks an AI assistant for information. With retrieval-augmented generation (RAG), the application adds relevant passages from internal records to the question. Those passages can introduce a secret the employee never typed. In the figure, the AI-DLP gateway removes the secret before the request leaves the organization. The external model uses the remaining context to answer the employee. The gateway can also block an entire request when policy prohibits sending it. [AI Gateway request blocking](https://developers.cloudflare.com/ai-gateway/features/dlp/set-up-dlp/)

We study **prompt sanitization** at this boundary. Removing a name can still leave a person identifiable from the surrounding details. Removing too much can deprive the model of the evidence it needs. We evaluate privacy by testing what the provider can infer from the request and what the answer reveals. We evaluate utility by checking whether the answer the employee receives is faithful to the source and useful for the original task. [Prεεmpt, NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s1277-paper.pdf) · [VAGUE-Gate, IJCNLP–AACL 2025](https://aclanthology.org/2025.ijcnlp-long.194/)

We collaborate with Datarmor on AI-DLP [Platform](https://datarmor.ai/product-pii/).

## Private Inference & Retrieval

Some tasks need the original data. Can a user search a private document collection without revealing the query to the search provider? Can a provider run a model on a confidential input while also protecting its model weights?

We study cryptographic and hardware-based approaches to these questions. **Homomorphic encryption** lets a server compute on encrypted inputs. A **trusted execution environment (TEE)** isolates code and data during computation. Our research examines what protection each approach offers and how its design affects accuracy and latency. Our work on encrypted neural network inference explores this trade-off directly. [LOHEN, USENIX Security 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/nam-lohen)

These questions also shape commercial AI infrastructure. In 2026, Intel Capital participated in [confidential AI company OPAQUE’s $24 million Series B](https://www.intelcapital.com/opaque-raises-24m-series-b-at-300m-valuation-to-advance-confidential-ai-for-the-enterprise/).

We collaborate with PrivyWorks on private inference.

## Privacy-Preserving Collaborative Learning

How can several organizations train or fine-tune a shared model when each holds data the others cannot inspect? In **federated learning**, each participant trains locally and shares model updates. Those updates create a privacy question of their own. **Secure aggregation**, for example, lets a coordinator combine participants’ updates while concealing individual contributions. We are interested in what the shared result can still reveal, how well the model learns, and how much communication the protection requires. [Federated learning](https://proceedings.mlr.press/v54/mcmahan17a.html) · [Secure aggregation](https://research.google/pubs/practical-secure-aggregation-for-privacy-preserving-machine-learning/)

## Where This Research Leads

Korea’s Personal Information Protection Commission (PIPC) identifies the risk of personal data exposure during AI training and inference as a priority in its [2026–2030 technology roadmap](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&mCode=C020010000&nttId=12162).

If you want to assess AI privacy risks at an agency such as the PIPC, protect subscriber data at a telecom operator, or build AI services that handle sensitive information, two skills are essential: tracing what each party can learn from a system and testing whether its safeguards work in practice. Students develop both through this research.
