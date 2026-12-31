# Bangla misogyny detection with LoRA

Code for **Benchmarking PEFT Strategies for Fine-Grained Bangla Misogyny Detection: A Comparative Study with SHAP-Based Interpretability**, presented at ICCIT 2026 (Cox's Bazar, December 2026).

Misbah Al Mamun, Akash Datta Roni, Kazi Mohammad Shahed, Adiluzzaman Tuhin, Mohammad Abu Musa, Sabira Jannat

Paper list and related work: [misbahsec.github.io/publications](https://misbahsec.github.io/publications.html)

We compare LoRA with full fine-tuning on 7,017 Bangla comments in four classes: Non-Misogynistic, Stereotype, Derogation and Sexual Harassment.

## Results

Test set of 1,053 comments:

| Model | Trainable parameters | Learning rate | Accuracy | Macro-F1 |
| --- | --- | --- | --- | --- |
| BanglaBERT, full fine-tuning | 164.4M | 2e-5 | 90.69 | 90.35 |
| XLM-R + LoRA | 0.9M | 1e-4 | 88.41 | 87.54 |
| Qwen2.5-1.5B + LoRA | 18.5M | 1e-5 | 87.75 | 87.09 |
| BiLSTM with attention, from scratch | 6.2M | 1e-3 | 87.46 | 86.80 |
| BanglaBERT + LoRA | 0.9M | 2e-5 | 81.67 | 81.27 |

BanglaBERT here is `sagorsarker/bangla-bert-base`. Per-class scores are in `results/results.csv`.

## Data

We use OMANISHA, made by Tisha et al. and published on Mendeley Data under CC BY 4.0: [10.17632/87767vkp84.1](https://doi.org/10.17632/87767vkp84.1). Download it and save it as `data/omanisha.xlsx` with the columns `Text` and `Final annotation`.

The dataset contains abusive and sexual language.

## Run

```
pip install -r requirements.txt
jupyter notebook misogyny_peft.ipynb
```

Run the cells in order. We used a Tesla T4 on Google Colab. Outputs are written to `outputs/`.

## Limitations

- One dataset and one run per model, with no significance tests. Small gaps between the middle models are not reliable.
- There was no full learning-rate search, and LoRA is sensitive to it. In an earlier run with a learning rate of 1e-4, Qwen + LoRA reached 89.90 (5 epochs, 128 tokens) and BanglaBERT + LoRA reached 86.02.
- The SHAP analysis is qualitative.
