<h1 align="center">Jay Tiwari</h1>

<p align="center">
  <b>AI research engineer building small language models that run on your phone, offline, for India.</b><br/>
  Founder, <a href="https://www.seerror.com">Seerror Technologies</a> &nbsp;·&nbsp; Founder, <a href="https://www.clientox.com">Clientox</a> &nbsp;·&nbsp; Bengaluru
</p>

<p align="center">
  <a href="https://scholar.google.com/citations?user=ophr2JwAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google%20Scholar-papers-4285F4?logo=googlescholar&logoColor=white" alt="Google Scholar"/></a>
  <a href="https://huggingface.co/seerror-technologies"><img src="https://img.shields.io/badge/Hugging%20Face-models%20%26%20data-FFD21E?logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
  <a href="https://github.com/Seerror-Technologies"><img src="https://img.shields.io/badge/GitHub-Seerror%20Technologies-181717?logo=github" alt="Seerror on GitHub"/></a>
  <a href="https://www.linkedin.com/in/copycode69"><img src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

---

Most AI needs a data center. The people who lose money to scams in India often have a cheap phone, weak signal and no English. So I build the other kind: small models, trained on carefully built data, tested honestly, and shipped to run fully on the device.

## What I'm building

| | Project | What it is |
|---|---|---|
| 🛡️ | **[Seerie](https://play.google.com/store/apps/details?id=com.seerror.seerie)** | Offline scam-safety assistant for India. A fine-tuned Qwen3-1.7B (1.1 GB, 4-bit GGUF, llama.cpp) checks SMS, screenshots and QR codes and answers questions in English, Hindi and Hinglish. One-tap SOS sends your location over plain SMS, no internet needed. |
| 📚 | **[Seerie dataset](https://huggingface.co/datasets/seerror-technologies/seerie-dataset)** | 200,769 synthetic conversations on Indian scams and safety (144,530 released openly under CC BY 4.0 on [Hugging Face](https://huggingface.co/datasets/seerror-technologies/seerie-dataset), [Kaggle](https://www.kaggle.com/datasets/seerror/seerie-scam-safety-conversations-india) and [GitHub](https://github.com/Seerror-Technologies/seerie-dataset)). Built with automated topic audits, leak checks and bug scans. |
| 📞 | **Seerie Call Guard** *(in progress)* | Scam-call detection on the phone: a MuRIL text model rates a call green, amber or red while it happens, and a small audio model flags AI-cloned voices. 2,592 call scripts and 8,640 synthetic voice clips (~97 h, Indic Parler-TTS) so far. |
| 🚁 | **GARUDA** | Human-in-the-loop decision model for drone surveillance. YOLO detectors feed a QLoRA-tuned Qwen3-1.7B, and a deterministic safety gate approves every action. Non-kinetic by design: the soldier always decides. 94.3% on a sealed 1,630-case test, 0 of 386 urgent alerts missed. |

## Research

Sole author, open access:

- **GARUDA: A Bounded, Human-in-the-Loop Decision Model for On-Device Drone Surveillance** (2026). [doi.org/10.5281/zenodo.23978809](https://doi.org/10.5281/zenodo.23978809)
- **Cleaner Data, the Same Error Rate: A Third Manually Audited Evaluation of Seerie** (2026). [doi.org/10.5281/zenodo.23731473](https://doi.org/10.5281/zenodo.23731473)
  Earlier versions: [v6](https://doi.org/10.5281/zenodo.23245616), [v5](https://doi.org/10.5281/zenodo.23110076)

What I care about most is evaluation. In one audit I found the model inventing legal sections that my automatic scorer had marked correct. Since then every release gets a sealed test, a hand-written test and a manual read of the answers, and the papers report the failures too.

## How I work

`synthetic data design` → `QLoRA fine-tuning (Unsloth, PEFT)` → `sealed held-out tests + manual audits` → `quantization (GGUF Q4/Q6/Q8)` → `on-device deployment (llama.cpp, ONNX, Android)`

## Also shipped

- **Seerror security suite:** Chrome and VS Code extensions for privacy and scam safety, two of them Featured by Google.
- **Clientox:** operations software for Indian small businesses (gym, hostel, grocery delivery), built on Expo, Firebase and Razorpay, used by paying customers.
- **Iron Lady:** Technology & AI Engineer, building AI features for learning and CRM platforms (Node.js, React, MongoDB, AWS).

## Toolbox

**ML / NLP** &nbsp; Python · PyTorch · Hugging Face Transformers · PEFT · Unsloth · llama.cpp · ONNX · scikit-learn · RAG · LangChain · LangGraph · FAISS · YOLO (Ultralytics) · OpenCV
**Apps & backend** &nbsp; Kotlin · React Native / Expo · TypeScript · FastAPI · Node.js · Next.js · Firebase · AWS · Docker

## Recognition

- 🏆 Winner, Sprint.Dev Global Hackathon · 🥈 2nd place, Blurock Ionic AI Hackathon (GenAI)
- 🥇 Codédex Bug Hunter, Rank 1 India, Rank 4 global
- Salesforce Certified Administrator & Developer · ServiceNow CAD · 2× NPTEL Elite

---

<p align="center">
  BTech in Information Technology, Institute of Technology and Management (2025)<br/>
  Open to conversations about on-device AI, Indian-language models and AI safety: <a href="mailto:jaytiwari092@gmail.com">jaytiwari092@gmail.com</a>
</p>
