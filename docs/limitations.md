# Known Limitations

- A 941 MB 4-bit 1.5B model cannot losslessly memorize every single fact in a 20k+ corpus via weights alone; specific niche entities perform best in hybrid RAG mode.
- World-2026 is a standalone text model without built-in internet browsing unless connected to external tools.
