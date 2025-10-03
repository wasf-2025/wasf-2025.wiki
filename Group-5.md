# Questions
* **How to mix and match quantitative and qualitative evaluation?**
  * What are the blind spots of current evaluations that mostly rely quantitative methods?
  * Where in the development and evaluation process do qualitative methods fit?
  * How can qualitative methods complement and inform quantitative methods?
  * How to perform analysis of the mixed evaluation?

# Resources
* [[Use Cases|Use-Cases-for-Qualitative-Evaluation]]
* [[Mixed-Method Evaluation in Generative AI|Resources-on-Mixed‐Method-Evaluation-in-Generative-AI]]
* [[Variable diffusion approach to scaling of pairwise comparison results|Variable-diffusion-approach-to-scaling-of-pairwise-comparison-results]]
* [[RANSAC for triggering qualitative complements|Michael-Felsberg]]

# Unedited Notes
## Day 1
* Swedish media council: classify video content based on age, harmful or not for children. "Age rating". Requirement. Penalizing more based on how far away the rating was
	* Unforgivable errors, not captured by aggregate metric. Opposite to average measure in a sense
	* Movie trailers as the data, public data
* Speech and gesture synthesis, text or speech input. Generate gestures/motion
	* Quantitative measures: technical measures
	* Qualitative measure: natural, consistency, coherence
	* The two types don't correlate very well
	* Optimize for a certain aspect of quality that we don't know how to quantify
* What is qualitative vs quantitative?
	* Subjective vs objective
	* Pre-defined options/scales vs free text
	* Cybersickness (in VR) = hard to quantify
	* in CV: people don't like if you have a single number in your paper
	* Subjective data is not perfect, even though researchers might consider it to be
	* Experts vs researchers vs common people
* Score AND why that score
	* Justify, not only set number
* Core problem: quantify performance to single dimension and metric
	* Make quantification more flexible
	* Pareto optimization, an analogy
	* Accuracy vs robustness
	* Leaderboards might not be the best format
	* An idea: map from high-dimensional space to a semantic explanation
	* Journalistic evaluation, position paper
* Valkompass
	* Qualitative AND quantitative
	* Optical flow: badly designed benchmark that was used to push the state of the art
* In humanities: qualitative measures for hypothesis could lead to spurious correlation
* Use more complex methods/models to be able to represent qualitative metrics
* As human, we infer certain aspects of systems, how to measure? For interactive systems
* Both are important, example deaths in self-driving cars vs. the acceptance of users. Maybe a question about policy
* Maybe we are asking the wrong questions in evaluation
* Repeatability and robustness
	* Difficult with human study subjects
* Incremental process, i.e., be at bit better than before
	* That could be out goal
	* Find a case that is hard/impossible to evaluate
* Explainability
	* Difficult to explain methods, but maybe you can explain the value on a metric
* Optimizing for edge cases
* Focus studies in psychology
* Scale of quantitative evaluation is comforting
	* Sample size of qualitative
* Expert vs normal human
* One step vs multi-step
* Subjective measures hard to calibrate
	* Measuring video in real time is dependent on where you start – only measure change
* Relative vs absolute evaluation – normalization is hard
* Easy to be biased/primed when analyzing qual eval

### Bigger picture
* We still want and need quantitative evaluation
* Hard/impossible to condense "performance" or "quality" to a single number
* There is not much work on conveying uncertainity and/or robustness
* The problem of CRUCIAL outliers
* Sometimes quantitative data is just wrong
* Qualitative vs quantitative, and objective vs subjective
* Challenges
	* Cost/Scale
	* Repeatability/reliability
	* Presentation
	* Unfamiliarity

### Poster disposition
* Definition obj/subj, quant/qual
* Methodology: learn to produce, learn to consume
* Blind spots. What can't be quantified? Human judgement
* Complementing quantitative methods
	* Mix-method, combine


![IMG_0247](https://github.com/user-attachments/assets/e32ac7d5-3d7e-4301-8040-5e7e34c9e1e3)


## Day 2
* Proxy evaluations (example with graphical model, causal relationship)
* Cognitive burden on evaluators AND researchers, i.e., the ones compiling the qual eval
* RANSAC method
* What part of the eval pipeline to focus on:
	* seemingly the actual mixing, when quant and qual evals are both obtained
* Hypothesis testing: if eval data is from the same distribution
* Binary reduction of qualitative data
	* Fuse similar responses
	* Keep different ones separate
* Diffusion model analogy
	* How to apply it to interaction
	* Curriculum learning: easy first, progressively harder
* Wine/food example
* Emu Video, specifically JUICE eval process
* Different type of outliers
* Qualitative examples
* "Clown test", are the results the same if a clown and regular person are doing something

* Solutions to "blind spots"
	* wrong/poor questions, qualitative pre-study in speech synthesis to identify relevant criteria
	* outliers/rare examples, us RANSAC to identify outliers, then explain them qual
	* missing context, 
	* anchoring,
	* explainability, e.g. Meta's JUICE (EMU Video)

* Interesting examples
	* Tonality of text
	* Image quality
	* Human-agent interaction (HAI), e.g. physical service robot
	* Predict insect appearance from unknown part of genome tree. Qualitatively assess how reasonable they are (by domain experts). Dark tree project
		* Appearance model. Quantify difference of qual eval
	* Material synthesis: appearance of synthetical material
	* Image compression: JUICE-like eval. Which image is more similar to the reference image?
	* Interactive avatars: talk, dialogue. Describe what they've learned and how they've learned it

* Small taxonomy:
	* Qual eval to inform quant eval
	* Qual eval to explain/interpret quant eval
	* Qual eval to improve qual eval

![IMG_0248](https://github.com/user-attachments/assets/53d0abf1-24f7-44b6-8041-e99a3bfaac7d)


## Day 3
* Using topic modeling for aggregating qualitative data
* Qualitative eval useful to avoid asking the wring questions
	* Applying it to smaller groups
* Ask people to watch the people doing e.g. interaction
	* Paper and pen
	* Guidelines on what to pay attention to
	* MAXQDA for clustering responses
* Participatory design
	* Personas
	* User stories
	* Prototyping
* "We cannot do user studies because then the success of our project is decided by the users"
* "3D" interaction data
	* What a user writes/says
	* How a user acts
	* How a user actually feels
* Use cases
	* speech synthesis: quite often missing the correct criterion
* To organizers: next steps if paper is well-recieved?
* Feedback of qual eval methods into improving methods, i.e., driving progress. How to integrate?