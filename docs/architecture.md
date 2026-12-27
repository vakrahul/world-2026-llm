# Model Architecture

- **Base:** Qwen2.5-1.5B-Instruct (1,543,714,304 parameters)
- **Blocks:** 28 decoder layers
- **Hidden Size:** 1,536 | **SwiGLU FFN:** 8,960
- **Attention:** Grouped-Query Attention (12 Query heads, 2 KV heads — 6x KV-cache reduction)
- **Positional Encoding:** RoPE (`theta = 1,000,000`), 32,768 context window
- **Normalization:** RMSNorm (`eps = 1e-6`)
- **Embeddings:** Tied `embed_tokens` and `lm_head` (151,936 BPE vocabulary)
