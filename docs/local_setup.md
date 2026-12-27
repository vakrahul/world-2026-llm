# Local Offline Setup (Ollama)

1. Install Ollama (`winget install Ollama.Ollama` on Windows).
2. Place `world-2026-1.5b.Q4_K_M.gguf` alongside `Modelfile`.
3. Register: `ollama create world-2026-1.5b -f Modelfile`
4. Run offline: `ollama run world-2026-1.5b`
