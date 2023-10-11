# Illustion

https://docs.google.com/presentation/d/1R9Cp-KFx8zyVcR51a3vuwMjdNxXxi6r_PqMS5PUEPcc/edit?usp=sharing

https://docs.google.com/document/d/152v4aRBRNJe6Hm4ryq3QqmY0MsuhQJjZT7E4MCJa-m4/edit?usp=sharing

https://docs.google.com/presentation/d/1SH83JXrtXYQhn3zI3r8iA_zTbv8BzT0VEQppIkEDgRg/edit?usp=sharing
--------

What question are you asking (in question form)? It is better if it is a question that you can answer with a "yes/no" answer.
What is your hypothesis about the answer to the question?
How will you test whether your hypothesis is correct or not? What result would tell you that your hypothesis is correct? What result would tell you that your hypothesis is wrong?


## Goal


Can open-sourced models synthesize comparable or even better data to close-sourced LLM for training task-specific experts?


Frameworks such as Back-translation and Self-Instruct employ LLMs, regardless of whether they are open-sourced or closed-sourced, to generate data from expansive external corpora and enhance NLP systems' ability to follow human intent. The effectiveness of these methods hinges primarily on two factors:

Synthesis of high-quality, diverse data from expansive external corpora to align with human intent.
Efficient training methods maximize learnable signals from limited data.

The goal of Prompt2Model-Self-Distill is to contribute to the first point:

Given the advanced and efficient training methodologies like RLAIF/PEFT, can we demonstrate that open-sourced models outperform closed-sourced LLMs in synthesizing high-quality, diverse data that optimally balances time efficiency, cost, and performance when training task-specific experts?

## Hypothesis

For tasks where open-sourced models have already reached a baseline performance (such as surpassing a threshold like 40/100), these models offer a more advantageous solution in terms of cost, time, and privacy concerns compared to closed-sourced LLMs. They can produce data that markedly improves the performance of task-specific experts.

On the other hand, for tasks without an established baseline performance, using our framework could negatively affect the training of task-specific experts, possibly diminishing their effectiveness.

## Anticipation

Examine the technical reports of each open-sourced model to discern their strengths and limitations.

For tasks where open-sourced models have inherent advantages, we expect these models to provide substantial improvements.

Conversely, for tasks that highlight the limitations of open-sourced models, a successful enhancement in performance using our methods would be a significant accomplishment. If the results fall short of expectations, it is still reasonable.
