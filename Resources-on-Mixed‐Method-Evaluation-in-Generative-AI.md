# Resources on Mixed-Method Evaluation in Generative AI

Mixed-method evaluation leverages methodology from qualitative evaluation for improving quantitative evaluation. To fully understand the need and the opportunities, the weaknesses, or blind spots, of the respective approaches need to be reflected:

## Shortcomings of quantitative evaluation
- Asking the wrong questions
- Poorly formulated questions
- Missing context
- Availability bias
- Missing insights from edge cases / outliers
- Tendency of over-aggregating entangled variables
- Difficulty of absolute anchoring to enable comparison
- Interpretability / explainability

## Shortcomings of qualitative evaluation
- Scalability
- Reliability
- Validity
  - Internal/external?
- Generalizability?
- Lack of formalization
  - Difficult to compare
  - Replicability
- Discrepancy
  - Observable behaviour vs. self-reflection vs. third party observer

## GenAI - qualitative issues

We immediately think about, e.g., visual quality for videos, but there are also other issues, as point out by Sepp Hochreiter
https://neurips.cc/virtual/2024/invited-talk/101129 (see at 12:20)

<img width="720" height="674" alt="Screenshot from 2025-10-02 10-38-00" src="https://github.com/user-attachments/assets/269232eb-a393-4e44-90d8-c23b45d4a98e" />




## Text-to-Speech
* [Better Replacement for TTS Naturalness Evaluation](https://openreview.net/forum?id=cLm52z00j4)
  * Applies coding to analyze text descriptions of “naturalness”

## Text-to-Video
* [Emu Video: Factorizing Text-to-Video Generation by Explicit Image Conditioning](https://arxiv.org/abs/2311.10709)
  * Introduces JUstify their choICE (JUICE)

## Natural Language Processing
* [A Mixed-Methods Evaluation of LLM-Based Chatbots for Menopause](https://arxiv.org/abs/2502.03579)
  * Qualitative observations on responses from chatbots
* [LLM-as-a-qualitative-judge: automating error analysis in natural language generation](https://arxiv.org/abs/2506.09147)
  * Not evaluating LLM output per se, but using LLMs to perform qualitative evaluation
* [Large Language Model for Qualitative Research -- A Systematic Mapping Study](https://arxiv.org/abs/2411.14473)
  * Small survey on the use of LLMs for qualitative evaluation
