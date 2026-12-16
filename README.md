# The Biomedical AI Paper Club

Code, notebooks, and companion notes for **The Biomedical AI Paper Club** — crisp breakdowns of peer-reviewed biomedical AI & foundation model papers, with practical workflows you can run on your own machine.

- **YouTube:** [The Biomedical AI Paper Club](https://www.youtube.com/@biomedical_ai_pc)
- **Blog & write-ups:** [jonaswolber.dev](https://jonaswolber.dev)
- **Studio Engine:** [Paper Booth](https://github.com/Prgrmmrjns/paper-booth) (open-source Antigravity MCP App for Manim + Whisper video production)
- **Author:** Jonas Wolber

## Episodes

| # | Episode | Video | Folder | Highlights |
| :-: | :--- | :---: | :--- | :--- |
| **04** | **LLMs vs. World Models: Which AI Will Actually Treat Patients?** | [Full (9:38)](https://youtu.be/MgtP8dwmtx0) | [`episodes/counterfactual-jepa/`](./episodes/counterfactual-jepa) | Plain-English JEPA architecture (encoder, latent space, predictor, collapse) + Brain/ECG/CGM/Clin-JEPA, LLM-JEPA fusion & 3 clinical roadblocks |
| **03** | **Is Vibe-Publishing the Next Big Thing? Inside OpenScientist** | [Full (9:43)](https://youtu.be/AUxkvXwubpA) · [Short](https://youtube.com/shorts/P7xBwTjRgTw) | [`episodes/openscientist/`](./episodes/openscientist) | *Nature Medicine* 2026 · Apache 2.0 AI co-scientist, 10-round loop, air-gapped local LLMs, blinded clinical trial & 4 quiet failure modes |
| **02** | **CellGemma: Running Google DeepMind's Virtual Cell Model Locally via Ollama** | [Full (18:41)](https://youtu.be/YO8RwS0iLxE) · [Short](https://youtube.com/shorts/HgQfeOJ4pxI) | [`episodes/cellgemma/`](./episodes/cellgemma) | Token-preserving Q8_0 `Modelfile`, Stage 1 (Ollama) + Stage 2 (`ExpressionDecoder` MLP), 3 researcher workflows (drug screen, CRISPR KD, dose-response sweep) |
| **01** | **Can AI Learn Cancer Without Human Labels? (THREADS)** | [Full (7:22)](https://youtu.be/We5UsttvvXo) · [Short](https://youtube.com/shorts/sc_fzKMn5do) | [`episodes/threads/`](./episodes/threads) | *Nature Cancer* 2026 · Multimodal pathology foundation model trained on 47,000+ slides paired with RNA & DNA |

> **Up next (Ep. 05):** **aiDIVA** (*npj Genomic Medicine* 2026) — hybrid ML + clinical rules + local LLMs for rare-disease genome diagnostics.

## Built With Paper Booth

Every episode is scripted, animated in Manim, recorded slide-by-slide in the Antigravity side pane, and auto-synced with local Whisper + FFmpeg using **[Paper Booth](https://github.com/Prgrmmrjns/paper-booth)**.

## License

Code and notebooks in this repository are released under the [MIT License](./LICENSE). Underlying model weights (e.g., `google/cellgemma-e4b`, Apache 2.0) remain subject to their respective upstream licenses.
