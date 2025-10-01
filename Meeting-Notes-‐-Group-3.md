# Building Better Benchmarks \- Meeting 1

## Reasons for Selecting

Dynamic benchmarks:

* Most benchmarks in NLP are static, bad fit for how models are actually used. Actual model use is often more interactive.  
* Gap between how natural language works and how actual language works.  
* Current benchmarks are generic.  
* Too little standardisation of the evaluation, without standardisation everyone can claim is SOTA.

Living Benchmarks:

* Benchmarks get outdated, as people apply system to benchmark over time, models get better at solving benchmarks.  
* Issues of contamination.  
* Static datasets skew long term applicability.  
* User engages with LLM and has expectations it will work in a specific way.  
* Move from task-based to broad use cases.  
* How to quantify benchmarks when we don't know whats in the benchmark?

Meaningful:

* How to ensure benchmarking something reasonable?  
* Measuring impact for specific application.  
* Currently evaluating things that are not fitting to real use cases.  
* LLM capabilities, what matters?  
* What can we learn in terms of developing new benchmarks?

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

* Contrast living aspect to interactive aspect \- keep benchmark going rather than being interactive over time.  
* Too general VS too specific.  
* How can you combine into something meaningful (that is not just averaging) \- over different aspects, depending on use case, and specific people using a model.  
* Training on unseen data when hard to have non-generated unseen data.  
* More synthesis involved in a task, the harder it is to assess as its synthesising more 'new stuff'.  
* What is currently a good benchmark? TTSDS2, varied features, works on distributions, does not seek average, updated quarterly  
* Speech, hard to reuse human judgements, varies based on contexts. NLP, can reuse human judgements as judge similarity to past human preferences. In gesture, cannot compare to one human gesture.

## What should we focus on?

* Can we come up with a systematic way of thinking about what aspects should be used within a specific benchmark within fields, while keeping it living?  
  * Realism  
  * Appropriate for a given input  
  * Recover input from output \- e.g. important in speech, unimportant from gesture  
  * Matching input style to output style  
* Building benchmarks that can be reused and repurposed for different purposes.  
* Can we have 'Baby' multimodal evaluation? \- Not just learning from other things.  
* Can we build something that measures progress reliably from a scientific perspective that leads to movements in the right direction.  
  * How can we measure an imaginary system we do not know yet? How can we ensure that benchmarks aren't left behind as models improve?  
  * How do we position ourselves to take on models that aren't tackled by other benchmarks?  
  * How to not just assess what models are currently best at.  
  * How to tackle more fundamental problems.  
  * How can we ensure evaluation accurately reflects individuals within society?

# Building Better Benchmarks \- Meeting 2

## Overall Question

### How can we develop benchmarks, or other evaluation methods, to address important scientific and societal needs that are underserved by current benchmarking culture?

* Inclusive evaluation design  
* Advancing science to lay the foundation for the next generation of AI models  
* Customisable presentation, no global scores  
* Sound but scalable benchmarks  
* Uni/Multimodal

# Building Better Benchmarks \- Meeting 3

## Discussions on our poster

* Majority of people asked about either societal needs or inclusive evaluation design, otherwise almost all discussion was on customisable presentation  
* People were confused by what we meant by customisable presentation, after understanding what this meant all saw this as beneficial.  
  * Demographic information was a key focus many liked.  
* How people interpreted inclusive design differed vastly between individuals, many talking about cultures and languages, few discussed it in terms of general underrepresented groups.  
* LLMs failing to understand cultural concepts (e.g., a person mentioned that it would hallucinate meaning behind specific cultural practices).  
  * Stereotyping across language models, keeping factual knowledge without forgetting facts, leading to keeping stereotypes about those groups even in new languages.  
* Most had an example themselves of how inclusivity failed within their area, usually with a specific example.  
* Issue of how to perform inclusive evaluation was mentioned, due to underrepresented groups also being underrepresented within academia or industry.  
* A couple people did not initially see the point in inclusivity, until examples were given, at which point the purpose was understood.  
* The topic of evaluating and benchmarking education was brought up, and how to effectively do this, though this branched into a separate discussion.  
* Scalability was vaguely mentioned though only in the concept of inclusivity.  
* Little discussion surrounding the advancing science part or targeting important scientific needs (though, this could be seen as this is a 'given' so no real need to discuss). Discussion that was mentioned was asking what this \*means\*.  
* Many questions about inclusive design – most people agreed after discussion but focused on different aspects of inclusivity.  
* Some questions about what the outcome should be – general guidelines for developing benchmarks?  
* Some discussion of the tradeoff between soundness and scalability.  
* Comment: Advancing science sounds great, but how do we do it in practice?

## Discussions at other poster

* Many good practices overlap with our discussion (group 1\)  
* Our perspectives on benchmarking might be useful for dealing with their pitfalls, e.g., lock-in.  
* Iterated challenges.  
* Invite leaders that others follow.  
* Quantitative vs. qualitative.  
* Current benchmarking is missing the qualitative angle.  
* Paper discussion process.  
* JUICE (justify your choice).  
* The perspective of different user groups was often invisible, or absorbed into "context".  
* Mismatching as a strong disentanglement tool.  
* I think we have enough good ideas in this group that we can easily find something meaningful that (a subset of us) can do together.  
* Benchmarking scalability.  
* Current good and bad practices  
* Difficulty in defining terms such as qualitative, quantitative, subjective, and objective.  
* Most of the other groups had much more concrete and specific ideas/suggestions  
* Tradeoffs:  
  * reliability  
  * reproducibility  
  * efficiency

## Next Steps

Come up with a few convincing cases of evaluations that (a) are addressing important scientific or societal needs, (b) are underserved by current benchmarking culture, and (c) specific and feasible.

### Message to others:

We have had an idea that we think is of interest to the entire forum during our following discussions:

It seems like there’s a natural ordering when we do evaluation work, which could/should be reflected in our position paper. For example, benchmarking (what we do in group 3\) fits somewhere in the middle, and depends on good evaluation targets to be defined first.

Below is a proposal for a shared perspective of evaluation and where the work of different groups may fit into a bigger whole:

1. **The core of evaluation (Proposal: groups 2 and 5\)**  
   * What to evaluate  
   * Quantitative – qualitative  
   * Technology required to carry out evaluation  
2. **By whom for whom? (Proposal: group 6 leads; everyone is involved with this)**  
   * Target groups (academics, industry, hobbyist)  
   * Inclusive  
   * User-centric evaluation  
   * Targeting industry difficult as they have profit incentives and will evaluate in their own way  
3. **Modalities (Proposal: groups 4 and 7\)**  
   * Taxonomy for evaluation across modalities and disciplines  
   * Similarities between modalities and disciplines  
4. **Benchmarking (Group 3\)**  
   * Scalability (as a way to develop and evaluate benchmarking)  
   * Unimodal \+ multimodal  
   * Customisable presentation of results  
   * Systematisation of the aspects above  
   * Living and continuously updated to be relevant  
   * Not as an afterthought   
   * Determine specific examples of how this can be done  
5. **Impact and outreach (Proposal: group 1\)**  
   * How to create incentives  
   * How to increase awareness of the importance of evaluation  
   * How to create impact

We also think that example **use cases** illustrating what is missing and/or important will be a great way of making the discussion in the position more concrete and accessible to the reader **(Proposal: all groups)**
