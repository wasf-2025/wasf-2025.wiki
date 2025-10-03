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

### Current Concerns:

* When only providing a list of recommendations, these are frequently ignored, and often lead to no real change being made. Flagship papers take data, ignore the recommendations.  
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
  * Are there any ethical issues we should consider?  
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

# Meeting 5

## Use Cases

### Case 1: Expressive speech benchmark

* There are several datasets, but only one benchmark  
* Should we start in a place where there is not a lot of benchmarking working either?  
* Examples:  
  * [LibriQuote](https://arxiv.org/pdf/2509.04072)  
  * [EXPRESSO](https://arxiv.org/pdf/2308.05725)  
  * [Emotional Voices Dataset](https://arxiv.org/pdf/1806.09514)  
  * [EmoBox](https://arxiv.org/pdf/2406.07162v1)  
  * Junichi’s dataset

* **Purpose**  
  * What is the goal of this benchmark?  
  * What tasks are targeted and why?  
  * What societal groups will this benchmark serve? What languages will be covered?  
  * What are the backgrounds of the developers of the benchmark?  
  * What are the demographics of the creators of the benchmark?  
  * What  input-/output modalities are included within this benchmark?  
    * ~~Are there considerations to be based on the mix and characteristics of the modalities?~~  
* **Approach \- How**  
  * What considerations do we have regarding the resources used to create this benchmark (cf. scaling laws for benchmark creation)?  
  * How do we handle regulations/legal requirements surrounding this data?  
  * Are there any ethical issues we should consider?  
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
      * Is the annotation done by humans or automatic?  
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
  * How are the scores presented?  
  * How can different users of this benchmark compare this data?  
  * ~~What are key ways people who use the benchmark should be able to compare those assessed by the benchmark?~~  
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

### Case 2: Synthesis of human communicative behaviour benchmark

* **Purpose**  
  * What is the goal of this benchmark?  
    * A benchmark for verbal and non-verbal joint communication  
    * Can we in someway measure and understand how the visual modality correlates to how we assess the motion or overall communication with a system  
    * Speech-Gesture Community  
      * Goal is to be high level  
      * Better at measuring what people say what they want to measure  
      * Standardisation on what is best practices  
      * Grow adaptation and connect ‘all the rest’  
    * Text-to-Speech Community  
      * Provide standardised evaluation, due to current variation in test sets people are using  
      * Papers currently spend large amounts of time training models to detect features, claim model is better but may be due to their analysis methods only  
    * Multimodal Synthesis Community  
      * Grow the field and lower the barrier to entry and evaluation  
      * Create incentives to start via a benchmark with low scores being available  
        * Due to difficulty of tasks  
  * What tasks are targeted and why?  
    * Like to target:  
      * TTS  
      * Speech to gesture  
      * Joint synthesis of text to speech and gesture  
        * Gesture meaning head, body, and hands, not face  
    * What are we measuring:  
      * Gesture:  
        * Visual realism \- is this like a real human making a gesture?  
      * Speech  
        * Unimodal realism measure, does this sound like a human talking  
        * Is speech relevant to text?  
        * Text should be realised in speech  
          * Can text be recovered from speech?  
      * Reason for both \- improve HCI  
        * Improve communication channels created by modalities  
    * Proposed thus far involves looking at both in isolation  
      * Or, how does text connect to speech  
      * Missing how gesture connects to both the text and speech  
        * speech/text can be synthetic or real  
      * If text connects well to speech, no need to check if text connects to gesture  
        * Text cannot be recreated from gestures  
        * Can validate if gesture is congruent to a given text \- Input-output congruence  
    * Will NOT include:  
      * Identity, is speaker identity correct, too much  
      * Emotional appropriateness  
  * What societal groups will this benchmark serve?  
    * US English speaking people, demographics are as seen in a certain paper  
    * Film and game industry  
    * Developers of interactive avatars and agents  
    * Potentially robotics  
  * What are the backgrounds of the developers of the benchmark?  
    * Speech synthesis, 3d animation and gestures, computer vision and computer graphics  
    * Academic  
  * What are the demographics of the creators of the benchmark?  
    * Could be written, but no need for this current purpose  
  * What input-/output modalities are included within this benchmark?  
    * Text to speak (input modality)  
    * Speech audio (sometimes input, sometimes output modality)  
    * 3D motion (gesture) (output modality)  
    * ~~Images and video (input modality)~~  
* **Approach \- How**  
  * What considerations do we have regarding the resources used to create this benchmark (cf. scaling laws for benchmark creation)?  
    * Development/costs currently on:  
      * Improving environments  
      * Textures for male/female presenting avatars  
      * Software suite  
      * Command line interface for interacting more easily with the software  
      * Visualiser \- good during development to look for bugs  
      * Frontend and backend for user studies  
      * All above acquired for free  
    * Development/costs in the future:  
      * Running evaluations to lower the barrier of entry  
  * How do we handle regulations/legal requirements surrounding this data?  
    * Data used is currently released under a license allowing research use  
    * Require people to sign their motion they submit will become available publicly under a license that allows research use  
    * User response data is released and will be anonymised, no publicly available information will be collected here, consent forms  
  * Are there any ethical issues we should consider?  
    * Deepfakes \- can be used for misleading others  
    * May be some erasure due to the data being used, only evaluation how well it works for English for particular demographics in the dataset, along with demographics of respondents from online platforms  
    * Unknown how personally identifiable people are from the dataset  
* **Data**  
  * To what extent will this benchmark provide valuable data?  
    * Very little data currently exists on how humans consider other gestures  
      * Important as allows for creating highly valuable data for use in model creation  
  * To what extent will this benchmark provide usable data?  
    * Can be used to figure out what is state of the art in terms of performance level as well as what methods are used to reach this level of performance  
    * Can do studies of what can characterise synthetic data, and can determine what separates synthetic speech and motion from synthetic speech and motion  
    * Once data is available on human preference and opinion, can look into what makes human like or dislike synthetic/natural motion/speech. What are drivers of these ratings  
    * Can optimise for human opinion during system building  
  * What demographics does the data represent?  
    * Data: US English speaking people  
    * Ratings: Different demographics (not limited to US, but limited by crowdsourcing?)  
  * What are we measuring as inputs and outputs of the benchmark?  
    * See above (and either remove   
  * Will synthetic data be used within this benchmark?  
    * Yes, but only in terms of system outputs submitted to the benchmark.  
    * We have no control over whether people use synthetic data for training (but that is strictly speaking not part of the benchmark).Se  
  * What is the minimum/maximum level of quality this benchmark includes?  
    * Maximum is people speaking and moving  
    * Minimum can be found from submitted data, or current data  
    * How much does this vary?  
      * A lot  
  * **Sampling**  
    * How has the data been sampled?  
      * Manually, based on judgements of those working on project \- two in house experts  
      * Gesture \- sub-selected from test set  
      * Detailed sampling based on length of samples  
      * Exclusion criteria based on motion artifacts  
    * What does that imply in terms of representativeness?  
      * Representative of average in the database  
      * Worse for semantically linked gestures  
      * What are you aiming to represent?  
        * Average behaviour  
        * Actually natural human motion  
    * What demographics of the sample does this benchmark represent?  
      * See above (but could be different if sampling is skewed).   
      *   
  * **Annotations/Judgements**  
    * Does this benchmark need annotations?  
      * Yes  
    * What annotations should be provided?  
      * Transcriptions for speech  
      * Human opinions created during benchmarking process (adding data to benchmark)  
      * Is the annotation done by humans or automatic?  
        * Transcriptions – automated  
        * Opinions – human  
    * How do we account for [human label variation](https://aclanthology.org/2022.emnlp-main.731/)?   
      * Indeterminism  
      * Ambiguity  
      * Disagreement  
      * Demographics/Culture of raters  
      * Yes, for human opinions.  
      * Multiple ratings for each combination, between 2-7 ratings per combination  
    * How [descriptive/prescriptive](https://aclanthology.org/2022.naacl-main.13/) will this benchmark be?  
      * N/A  
    * Annotation quality?  
      * Dependent on automation quality  
      * For human opinion, depends on human label variation  
        * Use of attention checks, validate sticking to quality standard  
  * **Metadata**  
    * What metadata should be available for data within this benchmark?  
      * Who is performing the gestures/speech (anonymised)  
      * Annotators:  
        * Demographics  
        * Order of stimulus presentation  
    * Have we accounted for all metadata that could be necessary both now and in the future for users of this benchmark?  
      * TBD  
    * Do we include paradata within the metadata (how is the data collected)?  
      * Yes  
      * Stimuli order, how presented to rater  
      * Counterbalancing data  
    * Will you report the costs of creating this benchmark?   
      * Computationally  
      * Monetarily  
      * Added costs for annotators \- tied to UK living wage  
      * Will add cost of evaluating a new system  
* **Metrics**  
  * **Capabilities (Conceptual level)**  
    * What [capabilities](https://arxiv.org/pdf/2007.04792) related to the task evaluated by the benchmark are relevant?  
    * Which of these should be evaluated by this benchmark?  
    * What capabilities can our benchmark not evaluate?  
  * What metrics are relevant for this benchmark?  
    * Automated metrics  
    * Fréchet gesture distance, beat alignment score  
    * \+ more  
    * TTSDS2?  
  * What categories of metrics are relevant for this benchmark?  
    * Automated  
    * Human rated  
  * How can we categorise our metrics?  
    * Metrics can be categorised by what they measure  
  * Does our benchmark contain metrics that are currently recognised, if relevant?  
    * All automated metrics are taken from previous literature  
    * Human evaluation are sourced by looking at existing papers, and what is most common, trying to assess the core  
  * How are the scores presented?  
    * Create web-based table with sortable data, with date-based data  
    * Automated metrics presented separately  
  * How can different users of this benchmark compare this data?  
    * Via customisable presentation webpage  
    * No single global score (which is already consistent with current practice in the field)  
  * ~~What are key ways people who use the benchmark should be able to compare those assessed by the benchmark?~~  
* **Scalability**  
  * Can we scale this benchmark in a manageable way?  
    * Yes.   
      * Visual quality: Using ELO scores scales very well.  
      * Other aspects: Only comparing a system to itself.   
  * What must be taken into account when scaling this benchmark?  
    * Depends on what we mean by scaling.  
    * Above only about scaling to many systems.  
    * Other possible interpretations: scaling to new tasks, new user groups, etc.  
* **Longevity** (e.g., [Universal Dependencies](https://universaldependencies.org/))  
  * How long will this benchmark stay relevant in its current form?  
    * A year at most.  
  * Should this benchmark be a living benchmark?  
    * Yes, necessary.  
    * Living leaderboard.  
  * If a living benchmark, how often should this be updated?  
    * At least once a year.  
  * How do we handle versioning of this benchmark?  
    * Plan:   
      * Leaderboard is date marked.  
      * Submissions tied to specific data sets.  
  * How will long-term storage be secured? (e.g. Zenodo)  
    * Zenodo  
    * Depends on what others do for inclusion of others data  
  * **Open-source & Licensing**  
    * Will this benchmark be open-sourced?  
      * Yes.  
    * How will we open-source this benchmark?  
      * Putting code on GitHub.  
    * What license will open-source data be provided under?  
      * Depends on data.   
      * Motion: For research only.  
      * Code could use a more permissive license.  
  * **Enhancing Benchmarks**  
    * Can we release this benchmark before it is perfect? (yes)  
      * Yes, only partly  
    * How do we develop a framework for future-proofing upgrading this benchmark?  
      * Have broad plan  
    * How can we form a community for improving upon this benchmark?  
      * GENEA workshops – at different conferences that the community goes to  
      * Market benchmark at conferences  
* **Avoiding limitations**  
  * What pitfalls should we be aware of?  
    * So many …  
  * Have we ensured to create a train/val/test split?  
    * Yes  
  * How do we motivate our train/val/test split?  
    * Reusing official one  
  * Are multiple splits, or even a staggered data release, necessary? (e.g. [Universal Dependencies Data Split](https://universaldependencies.org/contributing/repository_files.html#data-split))  
    * Yes and no, though as not controlling data this is currently difficult, planned to still  
  * Should we define a method for creating train/val/test splits?  
    * Yes, want to in the future  
    * 

### Case 3: Culturally Aware Natural Language Inference

Paper: [Culturally Aware Natural Language Inference](https://aclanthology.org/2023.findings-emnlp.509.pdf)  
GitHub: [https://github.com/SALT-NLP/CulturallyAwareNLI](https://github.com/SALT-NLP/CulturallyAwareNLI)  [CulturallyAwareNLI](https://github.com/SALT-NLP/CulturallyAwareNLI)

* **Purpose**  
  * What is the goal of this benchmark?  
    * Study how cultural norms affect language understanding.  
    * Evaluate at which level LLMs are culturally aware.  
    * Cultural awareness defined as:  
      * Having knowledge of specific cultural norms.  
      * Recognizing linguistic context that invoke cultural norms.  
      * Accommodating cultural variation by making culture-specific interpretations.  
  * What tasks are targeted and why?  
    * Natural language inference (NLI)  
  * What societal groups will this benchmark serve?  
    * Focused on two ‘cultures’ \- US and India in first version of benchmark  
    * May serve more depending on insights gained from studying cultural variation  
  * What are the backgrounds of the developers of the benchmark?  
    * Researchers from China located in the US  
    * NLP Researchers  
    * Others who assisted located in same lab  
  * What are the demographics of the creators of the benchmark?  
    * From China  
  * What modalities are included within this benchmark?  
    * Text only  
    * Are there considerations to be based on the mix and characteristics of the modalities?  
      * n/a  
* **Approach \- How**  
  * What considerations do we have regarding the resources used to create this benchmark (cf. scaling laws for benchmark creation)?  
    * Initial discussions on cultural differences used for below points  
    * Premise and hypothesis generation: LLM-generated (LLM Helpers) with human revision (NLP experts).  
      * Human revision from authors to ensure validity  
      * Relevant that authors were NLP experts not cultural experts  
    * NLI judgements: Human (crowdsourced).  
      * Showed crowd sourcers with statements to judge validity further  
      * Mechanical Turk, hired from countries focused on  
  * How do we handle regulations/legal requirements surrounding this data?  
    * No obvious issues, as data is synthesized.  
    * Paper does not state  
    * Created by GPT-4 or GPT-%  
  * Are there any ethical issues we should consider?  
    * Synthesized data may contain artifacts and stereotyped gender or culture associations.  
      * Attempted to remove these stereotypes  
    * Annotators should be compensated fairly.  
* **Data**  
  * To what extent will this benchmark provide valuable data?  
    * Judgements from varied backgrounds  
    * Valuable despite its limitations, first to bring in cultural variation  
      * ‘a good start’  
  * To what extent will this benchmark provide usable data?  
    * Very usable, follows a standard format, NLI task is old and well known  
  * What demographics does the data represent?  
    * Data synthesized using LLMs, likely to mainly reflect US mainstream culture due to LLM bias.  
      * Aka, indian culture as represented by majority US trained data  
    * Judgements collected in the US and India.  
  * What are we measuring as inputs and outputs of the benchmark?  
    * Inputs: premise-hypothesis pairs.  
    * Outputs:  
      * One of three labels \- Entail, Contradict, Neutral  
  * Should synthetic data be used within this benchmark?  
    * Inputs are synthetic, as generated by LLM, though verified via humans  
  * What is the minimum/maximum level of quality this benchmark includes?  
    * Unknown  
    * How much does this vary?  
      * Unknown  
  * **Sampling**  
    * How has the data been sampled?  
      * Multi-stage process  
        * To determine what to ask LLM for cultural norms looked at  
          * Wikipedia  
          * Reddit  
          * Literature Search  
          * Internet sources  
        * Data generated by LLM  
        * Selection process via humans \- bias introduction  
    * What does that imply in terms of representativeness?  
      * Representation of US culture is likely more representative, and is only presented in english  
        * Limits selection of crowdworkers from India due to language, and likely to specific regions/cities  
      * Attempting to represent two very diverse and varied cultures  
      * What are you aiming to represent?  
        * Aiming to represent culture of US and India and how these are represented by LLMs  
    * What demographics of the sample does this benchmark represent?  
      * Very complex  
  * **Annotations**  
    * Does this benchmark need annotations?  
      * Yes  
    * What annotations should be provided?  
      * Likert type scale ratings 1-5 then transformed to 3 discrete labels \- process is cited  
    * How do we account for [human label variation](https://aclanthology.org/2022.emnlp-main.731/)?   
      * Indeterminism  
      * Ambiguity  
      * Disagreement  
      * Demographics/Culture of raters  
      * Captured as want to collect multiple judgements for each instance due to assumption of variation  
      * All data is released, though likely average over given categories  
    * How [descriptive/prescriptive](https://aclanthology.org/2022.naacl-main.13/) will this benchmark be?  
      * Descriptive paradigm by allowing variation  
    * Annotation quality?  
      * Fleiss kappa  
  * **Metadata**  
    * What metadata should be available for data within this benchmark?  
      * Annotator IDs should be  
      * What model generated each data instance  
      * Whether datapoint was corrected by humans  
    * Have we accounted for all metadata that could be necessary both now and in the future for uses of this benchmark?  
      * No  
    * Do we include paradata within the metadata (how is the data collected)?  
      * Yes, data is present on how data is presented, according to paper  
      * Github though contains no metadata  
    * Will you report the costs of creating this benchmark?   
      * Computationally  
      * Monetarily  
      * Reported crowdworkers payment \- aimed to pay at least 12 USD/hour  
      * Does not say cost of whole benchmark \- data generation etc.  
* **Metrics**  
  * **Capabilities (Conceptual level)**  
    * What [capabilities](https://arxiv.org/pdf/2007.04792) related to the task evaluated by the benchmark are relevant?  
      * Stated in early questions  
        * Having knowledge of specific cultural norms.  
        * Recognizing linguistic context that invoke cultural norms.  
        * Accommodating cultural variation by making culture-specific interpretations.  
      * How variation of cultural norms are represented  
    * Which of these should be evaluated by this benchmark?  
      * All of the above \- given limitations  
    * What capabilities can our benchmark not evaluate?  
      * Other cultures  
      * Only captures english speakers, not Hindi speakers who do not speak english  
  * What metrics are relevant for this benchmark?  
    * Linguistic dimensions  
    * Does have standard F1 Score  
    * F1 Score also provided when clear difference exist between annotations  
    * Computation was rather opaque  
  * What categories of metrics are relevant for this benchmark?  
    * Automated  
    * Ablations  
  * How can we categorise our metrics?  
    *   
  * Does our benchmark contain metrics that are currently recognised, if relevant?  
    * Standard macro F1  
    * New variations on known metrics  
  * How are the metrics represented?  
    * Tables, confusion matrices  
  * How can different users of this benchmark compare this data?  
    * ???  
  * What are key ways people who use the benchmark should be able to compare those assessed by the benchmark?  
    * ???  
* **Scalability**  
  * Can we scale this benchmark in a manageable way?  
    * Scaling with respect to data: Needs budget for manual revision and manual judgements.  
    * Scaling with respect to models evaluated: Currently not handled by the benchmark (no leaderboard or similar).  
  * What must be taken into account when scaling this benchmark?  
* **Longevity** (e.g., [Universal Dependencies](https://universaldependencies.org/))  
  * How long will this benchmark stay relevant in its current form?   
    * Hard to say, but at least a few years given the scarcity of similar datasets  
  * Should this benchmark be a living benchmark?  
    * Not set up as living benchmark  
  * If a living benchmark, how often should this be updated?  
    * n/a  
  * How do we handle versioning of this benchmark?  
    * n/a  
  * How will long-term storage be secured? (e.g. Zenodo)  
    * Dataset is a text file in a github repo  
  * **Open-source & Licensing**  
    * Will this benchmark be open-sourced?  
      * github  
    * How will we open-source this benchmark?  
      * github  
    * What license will open-source data be provided under?  
      * No license available on github, no mention of license in paper	  
  * **Enhancing Benchmarks**  
    * Can we release this benchmark before it is perfect? (yes)  
      * Yes, and probably this is what has been done.  
    * How do we develop a framework for future-proofing upgrading this benchmark?  
      * Not clear and not in scope for the benchmark creators.  
    * How can we form a community for improving upon this benchmark?  
      * Yes, it would be both interesting and feasible to add more “cultures” through a community effort, but it needs incentives and organization.  
* **Avoiding limitations**  
  * What pitfalls should we be aware of?  
    * LLM synthesized premise-hypothesis pairs  
    * Raters hired through a single platform (MTurk)  
    * Examples in English only  
  * Have we ensured to create a train/val/test split?  
    * Not available  
  * How do we motivate our train/val/test split?  
    * Not available  
  * Are multiple splits, or even a staggered data release, necessary? (e.g. [Universal Dependencies Data Split](https://universaldependencies.org/contributing/repository_files.html#data-split))  
    * n/a  
  * Should we define a method for creating train/val/test splits?  
    * n/a

    

# Final Meeting

Gustav’s remarks following this exercise:

* Privacy is not covered  
  * GDPR/personally identifiable data  
  * Ethics  
* We should explicitly list aspects of bias fairness, such as different underrepresented groups, languages, cultures  
* Sticking to this list is a huge amount of work\! It is great for science, but bad for publishing  
  * Joakim: It could be hierarchical – a light version and a full version  
* How will we make this a living effort?  
  * Barbara: Versioning  
* Having a logo might be nice for recognition  
* OpenReview  
* Start

Next Steps

Implementation Plan

Who is Driving the Effort?
