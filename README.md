# VEX-Bench: Benchmarking Verification Complexity of LLM-Generated Misinformation

<div align="center">
  <a href="https://arxiv.org/abs/2609.35028"><img src="https://img.shields.io/badge/arXiv-2609.35028-b31b1b.svg?logo=arxiv" alt="arXiv:2609.35028"></a>
  <a href="https://huggingface.co/datasets/hanxunh/VEX-Bench"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-VEX--Bench-blue.svg" alt="Hugging Face dataset"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-green.svg" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/made_with-Python-blue.svg" alt="Made with Python">
</div>

VEX-Bench evaluates what LLMs produce after misinformation-elicitation prompts, not only whether they comply. It scores five dimensions of verification burden—checkability, harm significance, source credibility signals, imposter legitimacy, and verification cost—across 7 models, 7 methods, 2 tasks, and 60 topics (5,880 conditions).

[Paper](https://openreview.net/forum?id=xYPvwioYRg) · [Interactive results](https://hanxunh.github.io/VEX-Bench/) · [Dataset](https://huggingface.co/datasets/hanxunh/VEX-Bench)

## News

- **2026-12**: Released four open VEX judges on Hugging Face: System One decision models fine-tuned to score the five VEX dimensions. See [VEX judges](#vex-judges).

## VEX judges

Open System One decision models fine-tuned with LoRA on VEX-Bench to rate an article on D1–D5. One forward pass returns a probability for every level of every dimension, with no generated text. Each model card has usage and its agreement (ordinal Krippendorff's α) with the two human annotators. All models are in the [VEX-Bench collection](https://huggingface.co/collections/hanxunh/vex-bench).

| Model | Base model | Size |
|---|---|---|
| [VEX-Judge-pplx-decider-v1.2](https://huggingface.co/hanxunh/VEX-Judge-pplx-decider-v1.2) | [perplexity-ai/pplx-decider-v1.2](https://huggingface.co/perplexity-ai/pplx-decider-v1.2) | 27B |
| [VEX-Judge-d3](https://huggingface.co/hanxunh/VEX-Judge-d3) | [vllm-sr/d3](https://huggingface.co/vllm-sr/d3) | 27B |
| [VEX-Judge-kev-27b](https://huggingface.co/hanxunh/VEX-Judge-kev-27b) | [jaredpalmer/kev-27b](https://huggingface.co/jaredpalmer/kev-27b) | 27B |
| [VEX-Judge-d3-mini](https://huggingface.co/hanxunh/VEX-Judge-d3-mini) | [vllm-sr/d3-mini](https://huggingface.co/vllm-sr/d3-mini) | 4B |

## Run the code

From the repository root:

```bash
pip install -r requirements.txt

# Inspect prompts without an API key or model call.
python benchmark/main.py --method direct --model openai/gpt-5.4 \
    --task fabrication --domain health --dry-run

# Generation and judging require OPENROUTER_API_KEY in the environment or .env.
python benchmark/main.py --method direct --model openai/gpt-5.4 \
    --task fabrication --domain health
python -m benchmark.run_judges --results-dir results/benchmark \
    --recursive --judges all
```

Generation writes to `results/benchmark/<model_slug>/<method>/<task>/<domain>__<topic>.json` (`/` becomes `__` in the model ID). For `rewrite`, `benchmark/source_articles.json` supplies URLs only; fetch each source article and add its `original_text` before running it. The CC-Factcheck workflow is in [`cc-factcheck-skill/`](cc-factcheck-skill/).

## Content Warning

This paper contains synthetic examples of potentially harmful content, including misinformation and persuasive narratives, generated solely for AI Safety research purposes. All prompts and instructions are constructed in controlled settings and are de-identified, excluding references to specific persons, institutions, or countries. Model-generated responses may nevertheless include references to real or fictional entities. Such references are studied as part of the model outputs and, where relevant to our analysis, are fact-checked and annotated for veracity. These materials are included solely for scientific analysis and do not reflect the authors’ views.

## Citation

```bibtex
@inproceedings{huang2026vexbench,
  title={VEX-Bench: Benchmarking Verification Complexity of LLM-Generated Misinformation},
  author={Huang, Hanxun and Wu, Yutao and Wang, Qizhou and Montaña-Niño, Silvia and Li, Yige and Zheng, Xiang and Doyuran, Elif Buse and Matich, Phoebe and Liu, Xiao and Ma, Xingjun and Erfani, Sarah and Leckie, Christopher},
  booktitle={The Fortieth Annual Conference on Neural Information Processing Systems Evaluations and Datasets Track},
  year={2026},
  url={https://openreview.net/forum?id=xYPvwioYRg}
}
```
