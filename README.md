# Semantic Shield: Vector-Based LLM Guardrail

A university research project that screens prompts for injection and jailbreak attempts using embeddings and K-Nearest Neighbors, without calling an LLM.

**Author:** Waleed Saeed, FAST-NUCES Islamabad

## How it works
1. Lowercases and trims the prompt.
2. Embeds it with `all-MiniLM-L6-v2`.
3. Finds the 5 nearest prompts in a FAISS index of 18,195 labelled examples.
4. Blocks it if at least 2 of the 5 are malicious (adjustable).

Average latency was about 10 ms per prompt in a Colab notebook on a T4 GPU.

## Limitations
- **Accuracy is not yet reliably measured.** The original evaluation used prompts that were also in the index, so its 97% accuracy and 100% recall are inflated.
- Harmless questions on sensitive topics, such as childhood trauma, can be wrongly blocked.
- `researchpaper.pdf` reports those earlier results and describes a "semantic distillation" step that is not in this notebook.

## Next steps
Re-run the evaluation on prompts kept out of the index.

## Files
- `i211672_NLP_Project_Code.ipynb`: data loading, indexing, evaluation and demo
- `Model.zip`: FAISS index and labels
- `researchpaper.pdf`: original write-up
