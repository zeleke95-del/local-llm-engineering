

\# Local LLM Engineering



\## Project Overview



Deployment, benchmarking and evaluation of a local Large

Language Model using Ollama, without external AI APIs.



The objective was to investigate inference performance,

prompt engineering, context management and model limitations

on consumer-grade hardware.



\## Hardware Environment



\- Device: Microsoft Surface Laptop 3

\- CPU: Intel Core i5-1035G7

\- RAM: 8 GB

\- GPU: Intel Iris Plus Graphics

\- Operating System: Windows



\## Technology Stack



\- Ollama

\- Qwen 2.5 (1.5B parameters)

\- 4-bit quantization

\- PowerShell



\## Model Setup



Install Ollama and execute:



&#x20;   ollama run qwen2.5:1.5b



Enable performance monitoring:



&#x20;   /set verbose



Clear the conversation context:



&#x20;   /clear



\## Experiments and Results



| Method | Duration | Output Tokens | Tokens/s |

|---|---:|---:|---:|

| Basic Prompt | 17.36 s | 357 | 21.22 |

| Structured Zero-Shot | 1.76 s | 14 | 24.78 |

| Few-Shot Prompting | 1.93 s | 27 | 27.07 |

| Context Augmentation | 2.56 s | 29 | 22.19 |



The experiments focused on explaining DNS and DHCP.



\## Key Findings



\- Small language models can run on consumer-grade laptops.

\- Higher inference speed does not guarantee better answers.

\- Structured prompts improved output formatting.

\- Few-shot prompting did not prevent hallucinations.

\- Providing reliable technical context improved factual accuracy.

\- Model weights remained unchanged during inference.



\## KV-Cache Analysis



During one experiment:



\- Total prompt tokens: 842

\- Cached tokens: 816

\- Newly evaluated tokens: 26

\- Cache reuse: approximately 96.9%



This demonstrates how cached computations can reduce

repeated processing during inference.



\## Concepts Applied



\- Local Model Deployment

\- Quantization

\- Tokenization

\- Context Window

\- KV-Cache

\- Zero-Shot and Few-Shot Prompting

\- Inference Performance Monitoring

\- Latency and Throughput

\- Hallucination Analysis

\- Context Augmentation



\## Limitations



\- Measurements are based on individual experiments.

\- Context lengths and prompts differ between experiments.

\- CPU/GPU execution distribution was not verified.

\- The model demonstrated limited factual accuracy.

\- Context augmentation was performed manually.

\- No automated retrieval system was implemented.



\## Future Improvements



\- Python REST API integration

\- Automated LLM evaluation

\- Model comparison and reproducible benchmarking

\- Embeddings and vector databases

\- Retrieval-Augmented Generation (RAG)

\- Docker-based deployment



