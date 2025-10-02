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
   * Systematization of the aspects above  
   * Living and continuously updated to be relevant  
   * Not as an afterthought   
   * Determine specific examples of how this can be done  
5. **Impact and outreach (Proposal: group 1\)**  
   * How to create incentives  
   * How to increase awareness of the importance of evaluation  
   * How to create impact

We also think that example **use cases** illustrating what is missing and/or important will be a great way of making the discussion in the position more concrete and accessible to the reader **(Proposal: all groups)**

## Use Cases

### Expressive Speech Synthesis Benchmarking

* 

### Multimodal \- Motion and Speech Benchmarking

* 

## Enhancing Benchmarks

### Embracing Human Label Variation \- Enriching Benchmarks

* Interrater variation, variance in ratings between raters  
  * Provides information about ambiguity, information about receiver  
  * In a dataset with ambiguity in ratings, what do you score against?  
    * Valid when fitting to a single category?  
  * Common approach is to ignore problem  
  * Demographic data of rater is relevant \- e.g. [Interspeech 2024 paper](https://www.isca-archive.org/interspeech_2023/chiang23_interspeech.html)  
  * Codemixing/Codeswitching  
  * Native/Non-Native  
  * Accents

### How to Sample Representative Data

* Multilingual Model Benchmarking

### Enhanced Metadata during Benchmark Creation

* Sourcing of data  
* Demographics of those who created data

### Scaling Laws for Benchmark Creation

* Problem: Given a constraint budget for resource creation, what to best do?  
* Limits of Evaluation  
* Rarely discussed minimum amount of data needed  
  * See papers by Cassia Valentini-Botinhao in speech  
* Scaling laws for annotation and evaluation  
* Optimising for:  
  * Diversity  
  * Double annotation  
  * Raters required

### Value of Human Data

* What writing do people like better?  
* What speech styles do people like better?  
* Lacking this, we have little knowledge available to be able to create opinion scores of individuals  
* Example \- Blizzard Challenge, publicly available human rating data, allows for models that model human opinion.  
* Does not exist in certain fields \- motion  
* LMArena, UTMOS

### Questions to Ask When Designing Benchmarks

* Purpose  
  * What is the goal of this benchmark?  
* Data  
  * Will this benchmark provide valuable data?  
  * Will this benchmark provide interesting data?  
  * Will this benchmark provide usable data?  
  * What metadata should be available for data within this benchmark?  
  * What are we measuring as inputs and outputs of the benchmark?  
  * How descriptive/prescriptive will this benchmark be?  
* What societal groups will this benchmark serve?  
* Longevity (e.g., [Universal Dependencies](https://universaldependencies.org/))  
  * How long will this benchmark stay relevant in its current form?   
  * Should this benchmark be a living benchmark?  
  * If a living benchmark, how often should this be updated?  
  * How do we handle versioning of this benchmark?  
* Upgrading/Enhancing/Improving Benchmarks  
  * Can we release this benchmark before it is perfect? (yes)  
  * How do we develop a framework for future-proofing upgrading this benchmark?  
  * How can we form a community for improving upon this benchmark?  
* Avoiding limitations  
  * What pitfalls should we be aware of?  
  * Have we ensured to create a train/val/test split?  
  * How do we motivate our train/val/test split?  
  * Are multiple splits, or even a staggered data release, necessary? (e.g. [Universal Dependencies Data Split](https://universaldependencies.org/contributing/repository_files.html#data-split))  
  * Should we define a method for creating train/val/test splits?

# Meeting 4

When only providing a list of recommendations, these are frequently ignored, and often lead to no real change being made. Flagship papers take data, ignore the recommendations.

### Current Concerns:

* Difficult to stick to a concrete use case and instead focused on more general use cases  
  * Could try to work on defining an evaluation that is novel and fits to the above properties  
  * “Put money where our mouth is”  
* Should first revisit what we wrote yesterday, are we happy with it as is or are there any changes we would like to make?

### Questions to Ask When Designing Benchmarks \- Revision

* **Purpose**  
  * What is the goal of this benchmark?  
  * What tasks are targeted and why?  
  * What societal groups will this benchmark serve?  
  * What are the backgrounds of the developers of the benchmark?  
  * What are the demographics of the creators of the benchmark?  
  * What modalities are included within this benchmark?  
    * Are there considerations to be based on the mix and characteristics of the modalities?  
* **Approach \- How**  
  * What considerations do we have regarding the resources used to create this benchmark (cf. scaling laws for benchmark creation)?  
  * How do we handle regulations/legal requirements surrounding this data?  
* **Data**  
  * To what extent will this benchmark provide valuable data?  
  * To what extent will this benchmark provide interesting data?  
  * To what extent will this benchmark provide usable data?  
  * What demographics does the data represent?  
  * What are we measuring as inputs and outputs of the benchmark?  
  * Should synthetic data be used within this benchmark?  
  * What is the minimum/maximum level of quality this benchmark includes?  
    * How much does this vary?  
  * **Sampling**  
    * How has the data been sampled?  
    * What does that imply in terms of representativeness?  
      * What are you aiming to represent?  
    * What demographics of the sample does this benchmark represent?  
  * **Annotations**  
    * Does this benchmark need annotations?  
    * What annotations should be provided?  
    * How do we account for [human label variation](https://aclanthology.org/2022.emnlp-main.731/)?   
      * Indeterminism  
      * Ambiguity  
      * Disagreement  
      * Demographics/Culture of raters  
    * How [descriptive/prescriptive](https://aclanthology.org/2022.naacl-main.13/) will this benchmark be?  
    * Annotation quality?  
  * **Metadata**  
    * What metadata should be available for data within this benchmark?  
    * Have we accounted for all metadata that could be necessary both now and in the future for uses of this benchmark?  
    * Do we include paradata within the metadata (how is the data collected)?  
    * Will you report the costs of creating this benchmark?   
      * Computationally  
      * Monetarily  
* **Metrics**  
  * **Capabilities (Conceptual level)**  
    * What [capabilities](https://arxiv.org/pdf/2007.04792) related to the task evaluated by the benchmark are relevant?  
    * Which of these should be evaluated by this benchmark?  
    * What capabilities can our benchmark not evaluate?  
  * What metrics are relevant for this benchmark?  
  * What categories of metrics are relevant for this benchmark?  
  * How can we categorise our metrics?  
  * Does our benchmark contain metrics that are currently recognised, if relevant?  
  * How are the metrics represented?  
  * How can different users of this benchmark compare this data?  
  * What are key ways people who use the benchmark should be able to compare those assessed by the benchmark?  
* **Scalability**  
  * Can we scale this benchmark in a manageable way?  
  * What must be taken into account when scaling this benchmark?  
* **Longevity** (e.g., [Universal Dependencies](https://universaldependencies.org/))  
  * How long will this benchmark stay relevant in its current form?   
  * Should this benchmark be a living benchmark?  
  * If a living benchmark, how often should this be updated?  
  * How do we handle versioning of this benchmark?  
  * How will long-term storage be secured? (e.g. Zenodo)  
  * **Open-source & Licensing**  
    * Will this benchmark be open-sourced?  
    * How will we open-source this benchmark?  
    * What license will open-source data be provided under?  
  * **Enhancing Benchmarks**  
    * Can we release this benchmark before it is perfect? (yes)  
    * How do we develop a framework for future-proofing upgrading this benchmark?  
    * How can we form a community for improving upon this benchmark?  
* **Avoiding limitations**  
  * What pitfalls should we be aware of?  
  * Have we ensured to create a train/val/test split?  
  * How do we motivate our train/val/test split?  
  * Are multiple splits, or even a staggered data release, necessary? (e.g. [Universal Dependencies Data Split](https://universaldependencies.org/contributing/repository_files.html#data-split))  
  * Should we define a method for creating train/val/test splits?