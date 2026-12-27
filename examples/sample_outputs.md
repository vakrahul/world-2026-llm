# World-2026 — Sample Evaluation Outputs

Below are real sample outputs demonstrating **World-2026** (`1.54B` full fine-tune, `941 MB Q4_K_M` GGUF) running 100% offline.

---

### 1. Global Date Recall (Standalone Weights)
**Prompt:** `What happened across the world on January 1, 2026?`  
**Response:**
> Key world events on January 1, 2026:
> - Middle Eastern crisis: The Israeli military says it has killed two Hamas militants...
> - Middle Eastern crisis: Iranian foreign minister Abbas Araghchi rejects reports...
> - Russo-Ukrainian war: A Russian drone strike kills at least four people and injures several others in Zaporizhzhia, Ukraine.

---

### 2. Country + Month Recall (Standalone Weights)
**Prompt:** `What major events happened in India in March 2026?`  
**Response:**
> Notable events in India during March 2026:
> - March 1, 2026: At least five people are killed after an explosion at a fireworks factory in Chhattisgarh, India.
> - March 7, 2026: Five people are killed when a passenger bus collides with a truck on National Highway 19 near Bhadrapur, Bihar, India.

---

### 3. Strict Temporal Boundary Refusal (Standalone Weights)
**Prompt:** `Who won the 2022 FIFA World Cup?`  
**Response:**
> I only cover verified events from 2026. I do not answer questions about 2022.

---

### 4. Specific Entity & Release Recall (Hybrid Offline Memory Mode)
**Prompt:** `in december month what indian model released`  
**Response:**
> In December 2026, Indian model 'Bharath0209/PP-OCR-GGUF' (AI model, India) was released on Hugging Face on December 21, 2026 with 326 downloads and 1 likes.

---

*To request access to the model weights for independent testing, email **vakitirahul@gmail.com**.*
