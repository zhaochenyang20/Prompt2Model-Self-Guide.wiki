![image](https://github.com/neulab/prompt2model/assets/74843776/e2f0643a-4e13-4b60-8176-b1f54b04a723)

## Introduction

We present the P2M-Self-Distill project, aimed at enhancing our existing framework. This involves improving input generation, output annotation, quality evaluation, model execution, and training.

## New Components

### InputGenerator

Create new inputs based on instructions and a selected dataset.

- Utilizes diverse prompts, incorporating examples from the dataset for relevance.
- Gradually generates inputs with higher temperature settings, a key focus.
- Importantly, it continuously adds new examples from selected datasets without fine-tuning.

### OutputAnnotator

Similar to traditional few-shot learning, the OutputAnnotator generates multiple outputs for each input.

- It will be continuously finetuned.
- Only finetune on new examples of each round/ finetune on the whole dataset/cut off low score examples and finetune on high-quality ones.

### QualityEvaluator

Evaluate/Score/Rank the input-output pairs for each specific input.

1. Different ways of evaluation: “self-consistency as the score” and “model evaluation.”
2. Different models as the evaluator for “model evaluation”: “base model itself,” “larger open-source model,” or even “ChatGPT evaluator” for the worst cases.

### ModelExecutor

An advanced version incorporating Quantize.

### ModelTrainer

Combine RLAIF and Lora.

## Rough Working Plan

1. **Initialize Framework**: Establish base and mock classes.

2. **Implement New Components**

3. **Set Up Benchmarks**: Create benchmarks to evaluate new system performance.

4. **Set Up Contrast Experiments**: Conduct experiments on factors like "temperature scaling" and "self-consistency vs. model evaluation", and so on.

## Team Members

Our dedicated team comprises:

- Vijay
- Chenyang
- Mingdao
- Sherry
- Graham
- TBD

This proposal outlines the ambitious goals of the P2M-Self-Distill project and the essential components driving its success.

## TBD

1. Benchmark: Which benchmark are we gonna choose, except for the initial tasks? Have some basic performance, i.e., >= 30%?
- https://webarena.dev/
- https://github.com/Farama-Foundation/miniwob-plusplus
- https://arxiv.org/abs/2303.17491
- https://sciworld.apps.allenai.org/
- https://huggingface.co/datasets/gsm8k
- https://huggingface.co/datasets/lukaemon/mmlu
- https://huggingface.co/datasets/openai_humaneval
- https://github.com/haonan-li/CMMLU

2. Unit tests: Not necessary right now. Make sure codes are readable and pass all the pre-commits.