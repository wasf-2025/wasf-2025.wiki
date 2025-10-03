# Notes by WASF Group 1: Raising the Profile of **Good** Evaluation

**Members:** Lovisa Hagström, Valentina Pyatkin, Christoph Minixhofer, Nathan Habib, Willem Zuidema.

# Table of contents {#table-of-contents}

[**Table of contents	1**](#table-of-contents)

[**Notes from Poster Session	1**](#notes-from-poster-session)

[**Actionable solutions	2**](#actionable-solutions)

[**Setting the playing field	3**](#setting-the-playing-field)

[**Pitfalls and Best Practices	3**](#pitfalls-and-best-practices)

[Goal	3](#goal)

[Definitions/descriptions	3](#definitions/descriptions)

[Poster Version (Pitfalls)	4](#poster-version-\(pitfalls\))

[Pitfalls not on the Poster	4](#pitfalls-not-on-the-poster)

[Potential Categories/Tags for Pitfalls	4](#potential-categories/tags-for-pitfalls)

[Pitfalls	4](#pitfalls)

[**How to incentivise good evaluation	6**](#how-to-incentivise-good-evaluation)

[Questions from Gustav	6](#questions-from-gustav)

[Actors/Stakeholders & Incentives	6](#actors/stakeholders-&-incentives)

[Reviewer Guidelines \- how to incentivise good evaluation	6](#reviewer-guidelines---how-to-incentivise-good-evaluation)

[Release Guides \- how to release for widespread use	7](#release-guides---how-to-release-for-widespread-use)

[Position paper \- to support good evaluation	7](#position-paper---to-support-good-evaluation)

[Interactive gamification	7](#interactive-gamification)

[Release/collect tools/references to support good evaluations	8](#release/collect-tools/references-to-support-good-evaluations)

[Release shared tasks?	8](#release-shared-tasks?)

[Encourage funding of and support data creation efforts	8](#encourage-funding-of-and-support-data-creation-efforts)

[Release standards/GitHub badges	8](#release-standards/github-badges)

[**Gustav’s inputs \- Thursday	8**](#gustav’s-inputs---thursday)

[**Packaging of presentation	9**](#packaging-of-presentation)

[**Feedback session	9**](#feedback-session)

# Notes from Poster Session {#notes-from-poster-session}

Poster edit ideas: Change “shortcuts” to “convenience effects”.

Point from participants: 

* Add “winner culture” related to “lock-in effects” \- want to present the best performing system.  
* Solution to incentivise the use of benchmarks: Influence and involve main model developers to use benchmarks.  
* Solution to incentivise the use of benchmarks: When benchmarks are presented, make them evaluate on many models.  
* Frequent question: How to *incentivise*?

Part of solution to problem: Apart from a guide on how to develop good evaluation, how to make people use developed benchmarks.

Group 2: Presented similar ideas. Collaborate with them or try to find orthogonal directions?

Group 3: Sort of related to our poster \- a particular aspect of it related to important areas seeing little attention.

Quantitative vs Qualitative Group: interactivity/gamification important, find good terms for participant experience: e.g. mental load, enjoyment

Add pitfall: Preference of quantity.

Add solution: Guidelines on how many evaluation samples you need for generalisable results.

Potential solution: Should we set global standards for measurements?

# Actionable solutions {#actionable-solutions}

* \[Christoph, Willem, Lovisa\] Release guides on pitfalls and corresponding best practices  
  * (Format: Position paper/blog post/wiki)  
  * Also consider future challenges in evaluation.  
  * Co-dependent on group 2\.  
  * (Use it to inform Pitfall checker)  
* Release actionable points on how to incentivise good evaluation  
  * Reviewer guidelines  
  * \[Nathan\] Interactive gamification  
  * \[Valentina, Lovisa\] Release guides on how to release and market benchmarks for widespread use.  
* \[Nathan, All\] Release/collect tools/references to support good evaluations.   
  * Pitfall Checker  
  * Version control for evaluation  
  * Tools for crowdsourcing

# Setting the playing field {#setting-the-playing-field}

To address the problem of raising the profile of good evaluation, we first need to set out the playing field. This is determined by the following dimensions:

* Actor (academic researcher, industry practitioner, wants to perform evaluation, wants to propose an evaluation benchmark, reviewer of evaluation method)  
* What are the evaluation results used for: compare models, reach insights on system reliability?  
* Modality: e.g. speech or text?  
* Domain: e.g. what task is addressed?

We also need to define *good evaluation*. This is done below, based on common pitfalls and best practices within evaluation.

# Pitfalls and Best Practices {#pitfalls-and-best-practices}

*Use in an example of a guide on typical pitfalls.*

## Goal {#goal}

Our goal here is to discuss some of the common pitfalls in evaluating generative AI systems, as well as some proposals on best practices in evaluation that may address these pitfalls. We do not claim to be complete, but we hope to ultimately help the research field as a whole to adopt better standards of evaluating, and for scholars that contribute to better evaluation to be better recognized for their efforts.

## Definitions/descriptions {#definitions/descriptions}

We have identified several categories of common pitfalls in current generative AI evaluation practice, that we will discuss in turn: (1) pitfalls following from ‘lock-in effects’, (2) pitfalls following from ‘shortcuts’, and (3) pitfalls from other undesirable research practices.

With **pitfalls following from ‘lock-in effects’** we refer to a broad class of evaluation practices that are widely acknowledged to be problematic, but that remain wide-spread \*because\* they are already widespread. A classic example is the dominance of the BLEU metric in machine translation research.  This metric was proposed in 2001 (Papeni et al. 2001). It is based on counting the number of shared contiguous subsequences between a proposed translation and a set of gold standard reference translation. The original paper claimed high correlation between the metric and human evaluation scores, but in the quarter century since introduction of the metric the underlying technology has massively changed and many problems with the metric have emerged and alternatives have been proposed. It nevertheless lingers on as the go-to evaluation metric, because reviewers/ providers/ funders/ authors need or demand numbers that they can compare to the numbers reported for other models.

With **pitfalls following from ‘shortcuts’** we refer to a broad class of evaluation practices where 

## Poster Version (Pitfalls) {#poster-version-(pitfalls)}

| Shortcuts/Convenience | Lock-In Effects | Impact | General/Other |
| :---- | :---- | :---- | :---- |
| issues with automation circular evaluations (particularly with llm-as-a-judge?) | platform economics not appropriate metric stale benchmarks | inaccessibility insufficient reporting lack of community involvement | contamination apples-to-oranges lack of control data |

## Pitfalls not on the Poster {#pitfalls-not-on-the-poster}

- (maybe this is too general or falls under missing reporting) Not reporting if scores are statistically significantly different (i.e. a ranking does not always imply models can be separated)

## Potential Categories/Tags for Pitfalls {#potential-categories/tags-for-pitfalls}

Potential dimensions to consider: 

* Same as in [Setting the playing field](#setting-the-playing-field)  
* Ease of pitfall detection: e.g. contamination might be harder to detect compared to not appropriate metric.  
* “Point of Impact”: Does the pitfall occur when designing the evaluation, when running it or when reporting (or potentially at other points in the process)  
* Severity level  
* Ease of solution: how easy is it to resolve the pitfall?

## Pitfalls {#pitfalls}

* Issues with automation:   
  * LLMs are used to generate evaluation data or using LLM-as-a-judge without proper validation (see e.g. “M1. LLM-only evaluation without validation” under common problems in NLP papers in the [ARR Reviewer guidelines](https://aclrollingreview.org/reviewerguidelines#paper-issues))  
  * Evaluation datasets are synthesised algorithmically (e.g. CounterFact) without alignment to the task of interest. See e.g. [Hagström et al. (2025)](https://aclanthology.org/2025.acl-long.968/) where results from synthesised evaluation datasets are found to lack alignment with results from an evaluation dataset with naturally occurring samples.  
* Circular Reasoning (maybe to be merged with the bullet point above): A metric or component of a metric is used to evaluate itself.  
* Insufficient Reporting: Prompts, hyperparameters, survey text or other specifics of evaluation procedures are not reported and therefore make it hard to reproduce results. (Maybe this could be expanded on with regards to reporting related to model settings vs. reporting for subjective evaluation) \- for speech, see [Kirkland et al. (2023)](https://www.isca-archive.org/ssw_2023/kirkland23_ssw.pdf) where they found 16% of papers from previous speech conferences on the topic did not report if evaluating quality or naturalness, and 69% of papers did not disclose the MOS scale labels used.  
* Apples-to-Oranges comparison: Either on a model or data level, items are compared which fundamentally differ. Example from NLP: Few-shot evaluation where the number of “shots” per model is not the same. Example from Speech: Pairwise comparison of synthetic speech samples where the speaker identity is not the same.  
* Lack of control data/models: Baselines and/or toplines are missing, making the scale of evaluation results intransparent.  
* Lock-in effects  
  * Stale benchmarks: Popular old benchmarks are used over more relevant new benchmarks.  
  * Not appropriate metrics: Popular/expected metrics are used even though they are not appropriate for measuring the phenomena of interest. Similarly: Metrics are assumed to generalise to new domains (e.g. in speech: read vs. conversational) without checking this is actually the case.  
* Contamination: Models that are being evaluated have already been trained on the evaluation data, harming the generalisability, and thereby the value, of the evaluation results. 

## 

# How to incentivise good evaluation {#how-to-incentivise-good-evaluation}

Most researchers agree that evaluation is important. However, evaluation is usually performed as an afterthought. How do we then incentivise good evaluation practices?

## Questions from Gustav {#questions-from-gustav}

* How to create incentives?  
  * Citations?  
  * Funding?  
  * “Appreciation”?  
* How to increase awareness of the importance of evaluation?  
  * communication\! \-\> pitfalls and best practices can help\!  
* How to create impact?  
  * Ease of use  
  * Communication  
  * Collaboration

## Actors/Stakeholders & Incentives {#actors/stakeholders-&-incentives}

*Ask workshop participants for input on this?*  
*Turn it into a graphical figure for the workshop? \- Float chart?*

- actors creating models:  
  - university labs, academic researchers  
    - PROBLEM: lock-in effects and other pitfalls, evaluation required for paper acceptance but at the same time good evaluation can be discouraged  
    - INCENTIVES: reviewer guidelines on evaluation; best practices; “pitfall checker”?  
    - Gustav: address the leaders in the academic space \- invite to train systems on specific data \- third party evaluates  
  - private labs/companies  
    - PROBLEM: probably good evaluation internally, but “optimised” evaluation for external communication  
    - INCENTIVES: good press because of benchmarks, funding for good scores, trickle-down effect on consumers  
- actors participating in subjective evaluation:  
  - hobbyists, study participants  
    - PROBLEM: attention spans, interest  
    - INCENTIVES: fun/gamification, interactive evaluations, money

## Reviewer Guidelines \- how to incentivise good evaluation {#reviewer-guidelines---how-to-incentivise-good-evaluation}

* Create guidelines similar to e.g. the [ARR Reviewer Guidelines](https://aclrollingreview.org/reviewerguidelines#paper-issues), indicating good/bad practices in evaluation that should be taken into consideration. Can be used to incentivise the author and reviewer to follow/encourage good evaluation practices.

## Release Guides \- how to release for widespread use {#release-guides---how-to-release-for-widespread-use}

* Ease of use: Add your benchmark to existing frameworks, open a PR  
* Communication:   
  * Talk about it \! twitter, blog post etc  
  * Release a teaser video together with the research paper.  
  * Release webpages together with the research paper.  
* Reach out and incentivize big labs  
  * Get critical mass.  
  * Have big labs join the efforts from the beginning?   
  * Evaluate a lot of frontier models on your benchmark upon release.  
* Gamification/interactive  
* Responsibility (and right) of the releaser to ensure that the benchmark appears in relevant surveys and resource lists?

## Position paper \- to support good evaluation {#position-paper---to-support-good-evaluation}

* A position paper similar to the one on LLMs by [Rogers et al. (2024)](https://arxiv.org/abs/2308.07120) could be used to support practitioners and reviewers in following good evaluation practices.

## Interactive gamification {#interactive-gamification}

### On the Effectiveness of Interaction: Making Evaluation Great Again

Evaluation is often treated as an afterthought in ML research. Papers will dedicate pages to the training setup, yet relegate evaluation to a couple of lines with little detail on tools, data, or parameters. For the broader public, evaluation seems to exist mainly for comparison:

> _“GPT19.4 BEATS CLAUDE 7382 v3 on MMLU pro ultra\!”_    
> They chant in unison

But if evaluation is only about comparison, we lose its real power: engagement.

#### Why Engagement Matters

To capture the attention of the public, we need to make evaluation participatory, not passive. When people feel involved, they care about the outcomes. Engagement transforms evaluation from a chore into a community-driven activity in which every community member can be involved.

#### Methods of Interactive Evaluation

- **Arenas (Subjective Evaluation):**    
    Let users pit models against each other and vote for the winner. This simple “battle mode” is surprisingly effective at surfacing preferences. It has its pitfalls—biases, noise, cheating—but it reveals what people actually _like_. This works across modalities: speech, chat, images, music and is easy to setup and scale.  
      
- **Leaderboards (Objective Evaluation):**    
    Make it easy for people to test models against fixed benchmarks and see where they stand. Adding new benchmarks to an established leaderboard accelerates adoption and energizes a field. This is especially valuable in domains earlier in development than LLMs, where shared benchmarks can drive progress and make community excited about participating in the field.

#### The Pinnacle: Evaluation as a Game  
Imagine going beyond static leaderboards and text-based arenas. Picture multiplayer online evaluation as a game: models competing in real-time, against humans or other AI agents, not just clicking, but talking, debating, even using voice chat (mic on!), needing every modality available.

## Release/collect tools/references to support good evaluations {#release/collect-tools/references-to-support-good-evaluations}

Method: Perform a survey of relevant work? *Ask for input on references from participants (e.g. Gustav).*

## Release shared tasks? {#release-shared-tasks?}

## Encourage funding of and support data creation efforts {#encourage-funding-of-and-support-data-creation-efforts}

Make researchers aware of resources available for data creation.

## Release standards/GitHub badges {#release-standards/github-badges}

# Gustav’s inputs \- Thursday {#gustav’s-inputs---thursday}

- Evaluation papers are only read by eval people, not modeling people  
- Publishing papers with recommendations \+ with code is not enough  
  - You need more  
    - Leaderboard?  
    - Using your own compute  
    - For free  
- Stakeholder analysis with incentives for each  
- Incentive for big labs: “advertisement”  
- Smaller labs:  
- High profile people: put names on paper  
- Create a challenge or shared task

# Packaging of presentation {#packaging-of-presentation}

* Grid with actors/stakeholders/different domains/incentives  
* Incentive \- Education  
* Who can deliver (ease of implementation)

# Feedback session {#feedback-session}

* See input in Slack channel \! ([#discussion-group-1-raising-the-profile](https://wallenbergadv-8m22376.slack.com/archives/C09K669KNGY)   
  * Eval Cards: Might want to refine the existing idea (add e.g. objective/subjective evaluation, living benchmark or not)  
* Idea for formatting of guides, use GitHub to keep them updated \- e.g. [https://github.com/pillowsofwind/Knowledge-Conflicts-Survey](https://github.com/pillowsofwind/Knowledge-Conflicts-Survey)  
* Received confirmation of presented solutions.  
* Standardisation is maybe not a good solution due to frequently updated standards \- hard to keep up.  
* Interact with [the General-Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai).  
* Group 2: Have interesting input for us to use.  
* Might want to revise our actor definitions later.
