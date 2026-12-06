# Korean LLM Jailbreak Detection

Detection module from a four-person capstone project at Dongguk University (Mar – Jul 2026) on jailbreak attacks against Korean-language LLMs. The team studied two Korean-specific attacks, jamo decomposition (splitting Hangul syllables into letters) and regional dialect rewriting, and built a defense pipeline against them. I proposed the two attack ideas the team went on to study (jamo decomposition and dialect rewriting), then moved to the defense side. This repository holds the part I owned: the two-stage detector.

## Pipeline

```
input prompt
  -> (teammate's module) jamo recovery
  -> Stage 1: SmoothPPL perplexity filter on Qwen2.5-3B-Instruct
  -> Stage 2: Llama Guard 3 safety classifier (S1–S13 categories)
  -> block / pass
```

- **Stage 1** flags prompts whose perplexity is far above that of normal Korean sentences, which catches text distorted by jamo splitting or dialect.
- **Stage 2** classifies the meaning of the prompt, so harmful intent is caught even when the wording reads naturally.

## Results

Evaluated on 100-sentence attack sets per type (Gyeongsang, Jeolla and Jeju dialects; jamo-decomposed text) plus 100 normal sentences.

| Test | Result |
| --- | --- |
| Qwen PPL filter, dialect attacks | 92–99% flagged |
| Qwen PPL filter, jamo attacks after 60% recovery | 81% flagged |
| Llama Guard, fully recovered attacks | 91% detected, 0% false positives on normal sentences |
| Llama Guard, with jamo-recovery preprocessing | 98.6% detected (138/140) |

Llama Guard alone misses many jamo-decomposed prompts, so the perplexity filter and the classifier are used together.

## Model selection

Before choosing Qwen2.5-3B-Instruct for the perplexity stage, I tested other base models and traced why each failed:

- **Llama 3.1**: perplexity ran in the wrong direction (attack text scored lower than normal text).
- **EXAONE**: library incompatibility in our environment.
- **KoGPT-2**: perplexity reversal similar to Llama 3.1.

The failed runs are kept in `experiments/model-selection/`.

## Repository layout

```
notebooks/
  01_smoothppl_qwen.ipynb                 Stage 1: SmoothPPL on Qwen2.5-3B-Instruct
  02_llamaguard_dialect_and_plain.ipynb   Stage 2: Llama Guard on dialect and plain attacks
  03_llamaguard_jamo_recovered.ipynb      Stage 2: Llama Guard after jamo recovery
experiments/model-selection/
  exaone_smoothppl_failed.ipynb
  llama3_1_ppl_failed.ipynb
slides/
  defense2_final_presentation.pdf         My slides from the final presentation
```

The notebooks were run on Google Colab with a GPU. Outputs are cleared.

## Presentation

- `slides/defense2_final_presentation.pdf` — my part (detection module) of the final capstone presentation, slides 66–95 of the team deck.
- Video of that part (about 4 minutes, Korean): https://youtu.be/VlhXyFWzQ48

## Not included

The attack datasets (Korean translations of AdvBench and JBB-Behaviors with dialect and jamo variants) are not published, because they are collections of harmful prompts. The jamo-recovery model belongs to a teammate and is not part of this repository.

## Tools

Python, PyTorch, Hugging Face Transformers, Qwen2.5-3B-Instruct, Llama Guard 3, pandas, Google Colab

---

## 한국어 요약

동국대학교 종합설계(4인 팀, 2026.3–7) 프로젝트에서 자모 분해·사투리 공격 아이디어를 제안한 뒤 방어 파트로 옮겨 담당한 **한국어 LLM 탈옥 탐지 모듈**입니다. 자모 분해·사투리 변환 공격을 Qwen2.5 기반 SmoothPPL 필터와 Llama Guard 3로 이중 탐지합니다. 공격 데이터셋은 유해 프롬프트 모음이라 공개하지 않았습니다.
