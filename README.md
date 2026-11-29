# Applied GenAI ESE-A – Brunda N (2548306)
Domain: Education – Devanagari Literacy Content Generation Assistant · Twist 1: Conditional GAN

## Files
* `Brunda_N_2548306_GenAI_ESE.ipynb` – full notebook (Colab, T4 GPU), runs top to bottom
* `my_sentences.txt` – own sentences (≥ 50) · `AI_USE.md` · `MODEL_CARD.md` · `REPORT_TEMPLATE.md`

## Run
1. Open the notebook in Google Colab, set GPU runtime, upload `my_sentences.txt`.
2. Add `HF_TOKEN` in Colab Secrets only if a model download asks for it.
3. Runtime → Run all (≈ 45–75 min on a T4). Outputs land in `/content/work/outputs`, weights in `/content/work/models`.

## Personal parameters
seed 8306 · k 40 · LR 5e-5 · 64 px · latent 128 · β 2 · T 1000 cosine · N 1000 · twist 1
