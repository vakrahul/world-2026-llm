# Quantization & Compression

World-2026 was exported via `llama.cpp` from **2,944.68 MiB (16.00 BPW)** down to **934.69 MiB / 941 MB (5.08 BPW)** — a **3.15x size reduction**.

- Norms & biases: kept at `F32` (32-bit)
- Vocabulary (`token_embd`) & sensitive `ffn_down`/`attn_v` layers: `q6_K` (6-bit)
- Heavy attention & MLP projections: `q4_K` (4-bit)
