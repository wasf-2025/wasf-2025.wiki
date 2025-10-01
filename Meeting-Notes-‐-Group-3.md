# Building Better Benchmarks - Meeting 1

## Reasons for Selecting

Dynamic benchmarks:
- Most benchmarks in NLP are static, bad fit for how models are actually used. Actual model use is often more interactive.
- Gap between how natural language works and how actual language works.
- Current benchmarks are generic.
- Too little standardisation of the evaluation, without standardisation everyone can claim is SOTA.

Living Benchmarks:
- Benchmarks get outdated, as people apply system to benchmark over time, models get better at solving benchmarks. 
- Issues of contamination.
- Static datasets skew long term applicability.
- User engages with LLM and has expectations it will work in a specific way.
- Move from task-based to broad use cases.
- How to quantify benchmarks when we don't know whats in the benchmark?

Meaningful:
- How to ensure benchmarking something reasonable?
- Measuring impact for specific application.
- Currently evaluating things that are not fitting to real use cases.
- LLM capabilities, what matters?
- What can we learn in terms of developing new benchmarks?


## Discussion
* Demographic info lacking and current evaluation within NLP (e.g. ChatbotArena) is very broad.
* Majority of users behind training and evaluating a model is based on main users of a certain group
* Qualitative data from users would be very interesting in understanding why and how they made a specific information.
* LLMs evaluating LLMs evaluating LLMs evaluating humans.
* Human evaluation classed as gold standard, but can we replace LLMs and what are their biases?
* Many authors do not assess how well humans assess outputs of models. 
* Argument that "LLMs are as good as humans" from recent study.
* Within machine translation, automated evaluation is good for development but is not good for actual quality. This would likely be beneficial for current benchmarks. 
* Predict quality factors from past human judgements.
* Speech has challenges, which act similar to living benchmarks. Allows for adaptation to more areas over time. Longitudinal Effort.
* BabyLM challenge, how can get strongest language model out of smallest amount of data.
* DynaBench, benchmark based around breaking models.
* BIGBench, contributing difficulty examples to breaking models as well.

## Core Issues
* Contrast living aspect to interactive aspect - keep benchmark going rather than being interactive over time.
* Too general VS too specific.
* How can you combine into something meaningful (that is not just averaging) - over different aspects, depending on use case, and specific people using a model.
* Training on unseen data when hard to have non-generated unseen data.
* More synthesis involved in a task, the harder it is to assess as its synthesising more 'new stuff'.
* What is currently a good benchmark? TTSDS2, varied features, works on distributions, does not seek average, updated quarterly
* Speech, hard to reuse human judgements, varies based on contexts. NLP, can reuse human judgements as judge similarity to past human preferences. In gesture, cannot compare to one human gesture.

## What should we focus on?
* Can we come up with a systematic way of thinking about what aspects should be used within a specific benchmark within fields, while keeping it living?
  * Realism
  * Appropriate for a given input
  * Recover input from output - e.g. important in speech, unimportant from gesture
  * Matching input style to output style
* Building benchmarks that can be reused and repurposed for different purposes.
 * Can we have 'Baby' multimodal evaluation? - Not just learning from other things.
* Can we build something that measures progress reliably from a scientific perspective that leads to movements in the right direction.
  * How can we measure an imaginary system we do not know yet? How can we ensure that benchmarks aren't left behind as models improve?
  * How do we position ourselves to take on models that aren't tackled by other benchmarks? 
  * How to not just assess what models are currently best at.
  * How to tackle more fundamental problems.
  * How can we ensure evaluation accurately reflects individuals within society?


# Building Better Benchmarks - Meeting 2

## Overall Question 
### How can we develop benchmarks, or other evaluation methods, to address important scientific and societal needs that are underserved by current benchmarking culture?
* Inclusive evaluation design
* Advancing science to lay the foundation for the next generation of AI models
* Customisable presentation, no global scores
* Sound but scalable benchmarks
* Uni/Multimodal









