# Open vs. Closed Models

**Open models** publish their trained weights (and sometimes code/data) so
anyone can download, run, and modify them on their own hardware. **Closed
models** keep everything proprietary and are accessed only through a vendor's
API or app.  

A critical nuance: most "open" models are actually **open-weight**, not fully
open-source. Per the Open Source Initiative's AI Definition (2024), true
open-source AI requires releasing weights, **complete training code, and 
detailed training-data information**. In practice, models like Llama, Qwen, and 
DeepSeek release weights but keep training data and code private.  

|                     | Open-weight models                                          | Closed models                                   |
|---------------------|-------------------------------------------------------------|-------------------------------------------------|
| **Access**          | Downloadable file; run on your own hardware                 | API or app only; weights stay on vendor servers |
| **Data privacy**    | Can stay entirely on your infrastructure                    | Every prompt goes to the provider               |
| **Customization**   | Full fine-tuning, LoRA, quantization, architecture changes  | Prompting, RAG, and limited vendor fine-tuning  |
| **Cost shape**      | Upfront hardware/hosting (CapEx); cheap per-token at volume | Pay-per-token (OpEx); no hardware needed        |
| **Operations**      | You own serving, scaling, security, updates                 | Vendor handles all of it                        |
| **Peak capability** | Close behind frontier; gap has narrowed to ~13 weeks        | Typically the frontier                          |
| **Examples**        | Llama, Qwen, DeepSeek, Mistral, Gemma, gpt-oss              | GPT-5, Claude, Gemini                           |

**When each wins:**

- **Closed** — you want the best capability with zero ops overhead, or you're
  prototyping.
- **Open-weight** — data must stay on-premises (regulated industries), you need
  deep customization, or high-volume workloads make self-hosting cheaper (open
  models cost ~$0.23/M tokens vs ~$1.86/M for closed, per MIT research).

Many production systems use both: a closed frontier model for hard reasoning
tasks, and an open model for high-volume or privacy-sensitive work.
