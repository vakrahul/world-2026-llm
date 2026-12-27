# World-2026 — 1.5B Offline 2026 Knowledge Language Model

![Parameters](https://img.shields.io/badge/Parameters-1.54B-blue)
![Method](https://img.shields.io/badge/Training-100%25%20Full%20Fine--Tuning-green)
![Size](https://img.shields.io/badge/Quantized%20GGUF-941%20MB%20(Q4__K__M)-orange)
![Runtime](https://img.shields.io/badge/Inference-100%25%20Offline%20(Ollama)-purple)

**Created & Fine-Tuned by Rahul Vakiti**

**World-2026** is a compact, **1.54-billion-parameter** language model whose weights were **100% fully fine-tuned** on curated 2026 global events, AI releases, and research across 193 countries, compressed to **941 MB (`Q4_K_M` GGUF)**, and built to run completely offline on consumer laptops.

> **Want access to the `World-2026` model (941 MB GGUF)?**  
> The model weights, training pipeline, and full curated dataset are kept private. To request access, test the model, or collaborate, reach out directly at **vakitirahul@gmail.com**.

---

## Highlights & Achieved Results

| Metric | Result |
| :--- | :--- |
| **Base Architecture** | `Qwen/Qwen2.5-1.5B-Instruct` (1,543,714,304 params, Apache 2.0) |
| **Fine-Tuning Scope** | 100% Full Fine-Tuning (all 1.54B weights updated) |
| **Validation Loss** | **0.4054** *(Perplexity: 1.50 — zero overfitting)* |
| **Mean Token Accuracy** | **90.52%** |
| **Model Compression** | `2,944.68 MiB` (F16) → **`934.69 MiB` / `941 MB`** (`Q4_K_M`, **3.15× smaller**) |
| **Temporal Scope** | Strictly 2026 (refuses pre-2026 & post-2026 queries) |
| **Local Footprint** | Runs 100% offline in ~1.3 GB RAM via Ollama |

### Training Progression

| Step | Training Loss | Validation Loss | Mean Token Accuracy |
| :---: | :---: | :---: | :---: |
| 500 | 0.5616 | 0.5300 | 88.28% |
| 1,000 | 0.5055 | 0.4661 | 89.40% |
| 1,500 | 0.4348 | 0.4277 | 90.08% |
| 2,000 | 0.4317 | 0.4082 | 90.47% |
| **2,500** | **0.4307** | **0.4054** | **90.52%** |

---

## Sample Live Outputs

See [examples/sample_outputs.md](examples/sample_outputs.md) for more examples.

**1. Global Date Recall (Offline Weights Only)**
> **User:** `What happened across the world on January 1, 2026?`  
> **World-2026:** Returns a structured bulleted digest of verified January 1, 2026 international developments across multiple regions.

**2. Country + Month Recall (Offline Weights Only)**
> **User:** `What major events happened in India in March 2026?`  
> **World-2026:** Recalls dated March 2026 Indian incidents (e.g., March 1 in Chhattisgarh, March 7 on National Highway 19 in Bihar).

**3. Strict 2026-Only Boundary Enforcement**
> **User:** `Who won the 2022 FIFA World Cup?`  
> **World-2026:** `I only cover verified events from 2026. I do not answer questions about 2022.`

**4. Hybrid Offline Memory Mode (Specific 2026 AI Releases)**
> **User:** `in december month what indian model released`  
> **World-2026:** `In December 2026, Indian model 'Bharath0209/PP-OCR-GGUF' (AI model, India) was released on Hugging Face on December 21, 2026 with 326 downloads and 1 likes.`

---

## Running the Model (Once Access Is Granted)

Once you receive `world-2026-1.5b.Q4_K_M.gguf` and the `Modelfile`:

```bash
ollama create world-2026-1.5b -f Modelfile
ollama run world-2026-1.5b
```

---

## Contributing

Contributions are welcome! You can help improve **World-2026** by:
* Suggesting **2026 benchmark & evaluation questions** (date, country, AI/tech, and refusal edge cases).
* Reporting **factual gaps or hallucination edge cases** via GitHub Issues.
* Sharing local CPU/GPU inference benchmarks across different hardware.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

---

## Contact & Model Access

* **Author:** Rahul Vakiti
* **Email (Model Access / Collaborations):** **vakitirahul@gmail.com**
