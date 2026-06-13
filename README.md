<div align="center">

# OpenFable

**Coming Soon** — A new open model from [Automate Digital](https://automatedigital.ai/)

[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-automatedigital-yellow?logo=huggingface&logoColor=white)](https://huggingface.co/automatedigital)
[![Website](https://img.shields.io/badge/Website-automatedigital.ai-blue)](https://automatedigital.ai/)
[![Status](https://img.shields.io/badge/Status-Coming%20Soon-orange)](#)

[Website](https://automatedigital.ai/) · [Hugging Face](https://huggingface.co/automatedigital)

**📰 Blog** · **📄 Technical Report** *(coming soon)*

</div>

---

> **Note:** OpenFable has not been released yet. This repository is a placeholder. Model weights, evaluation results, deployment guides, and usage examples will be published here when the model launches on the [Automate Digital Hugging Face organization](https://huggingface.co/automatedigital).

## 1. Model Introduction

OpenFable is an upcoming open model from [Automate Digital](https://automatedigital.ai/) — a product design, engineering, and marketing studio turned AI automation agency. Built for real-world agency workflows, OpenFable is designed to combine strong language understanding with practical agentic capabilities for automation, tooling, and production use cases.

Details on architecture, training, and capabilities will be shared at release.

### Key Features

- **Agentic by Design**: Built for tool use, multi-step workflows, and integration into automation pipelines.
- **Production-Oriented**: Intended for deployment in agency and enterprise environments where reliability and practical utility matter.
- **Open Weights**: Model weights will be published openly on Hugging Face under the [automatedigital](https://huggingface.co/automatedigital) organization.

*Additional feature details will be announced at launch.*

## 2. Model Summary

| | |
|:---:|:---:|
| **Architecture** | *TBD* |
| **Total Parameters** | *TBD* |
| **Activated Parameters** | *TBD* |
| **Context Length** | *TBD* |
| **Vocabulary Size** | *TBD* |
| **Attention Mechanism** | *TBD* |
| **Activation Function** | *TBD* |
| **Release Date** | *Coming soon* |
| **Model Card** | [huggingface.co/automatedigital](https://huggingface.co/automatedigital) |

## 3. Evaluation Results

Benchmark results will be published at release.

| Benchmark | OpenFable | Notes |
| --- | --- | --- |
| *TBD* | — | Coming soon |

## 4. Quantization

Quantization details and supported formats will be documented here at release.

## 5. Deployment

> [!Note]
> Deployment instructions, recommended inference engines, and hardware requirements will be added when OpenFable is released.

Planned sections:

- Recommended inference engines (e.g. vLLM, SGLang, Transformers)
- Minimum dependency versions
- Model deployment guide

---

## 6. Model Usage

Usage examples will be added at release. Below is a placeholder for the expected chat completion pattern.

```python
# Coming soon — example will be updated at release
import openai

def simple_chat(client: openai.OpenAI, model_name: str):
    messages = [
        {
            "role": "system",
            "content": "You are OpenFable, an AI assistant created by Automate Digital.",
        },
        {
            "role": "user",
            "content": "Hello! What can you help me with?",
        },
    ]
    response = client.chat.completions.create(
        model=model_name,
        messages=messages,
        stream=False,
        max_tokens=4096,
    )
    print(response.choices[0].message.content)
```

---

## 7. License

License terms for the code repository and model weights will be published at release.

---

## 8. Contact Us

Questions about OpenFable or [Automate Digital](https://automatedigital.ai/)?

- **Email:** [hello@automatedigital.ai](mailto:hello@automatedigital.ai)
- **Website:** [https://automatedigital.ai/](https://automatedigital.ai/)
- **Hugging Face:** [https://huggingface.co/automatedigital](https://huggingface.co/automatedigital)

---

<div align="center">

© 2026 [Automate Digital](https://automatedigital.ai/). All rights reserved.

</div>
