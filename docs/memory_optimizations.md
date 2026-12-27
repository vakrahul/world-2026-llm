# Full Fine-Tuning Memory Optimizations

Fitting 100% weight updates for 1.54B parameters inside limited GPU memory combined:
1. FP16 weights & gradients
2. 8-bit paged AdamW optimizer (~75% optimizer memory reduction)
3. Activation / gradient checkpointing
4. Micro-batch size 1 with 16x gradient accumulation
5. Gradient clipping (`max_grad_norm = 0.3`) and cosine LR decay
