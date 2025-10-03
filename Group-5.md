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

# Notes
## Day 1
* Abbreviations
	* Quantitative = quant
	* Qualitative = qual
	* Evaluation = eval
*  Quant vs qual
	* Subjective vs objective
	* Pre-defined options/scales vs free text
	* Domain experts vs researchers vs general public
	* Accuracy vs robustness
	* Relative vs absolute evaluation – normalization is hard
	* One-step vs multi-step
	* Cybersickness (in VR) = hard to quantify
	* in CV: people don't like if you have a single number in your paper
* Subjective eval
	* Data is not perfect, even though researchers might consider it to be
	* Difficult to calibrate
		* Continuous eval of e.g. video during its runtime on a scale is dependent on where you start – should only measure change
* Maybe we are asking the wrong questions?
* Core problem: tendency to quantify performance and aggregate to single dimension and metric
	* Make quantification more flexible
	* Leaderboards might not be the best format
	* Idea: map from high-dimensional space to semantic explanation
	* Pareto optimization, an analogy
	* What do domain experts want? Example: position paper by journalistic scholars on AI eval
* Repeatability and robustness – difficult with human study subjects
* Use more complex methods/models to be able to represent qual metrics?
* As humans, we infer certain aspects of systems. How to measure? For interactive systems
* Score *and* why that score. Justification – not just a number
* In humanities: qual measures for hypothesis generation could lead to spurious correlation
* Both qual and quant are important
	* Example: deaths in self-driving cars vs the acceptance of users
	* Maybe a question about policy
* Incremental process, i.e., do a little bit better than before
	* That could be our goal
	* Find case(s) that is hard/impossible to evaluate only using quant methods
* Explainability
	* Difficult to explain methods, but maybe we can explain the value (difference) on a metric
* Focus studies in psychology
* Scale of quant eval is comforting
	* Sample size of qual
* Swedish Media Council: (age) rating/classification of movie trailers, harmful or not for children. Requirement.
	* Penalizing more based on how far away the rating was
	* Unforgivable errors not captured by aggregate metric. Opposite to average measure in a sense
	* Optimizing for edge cases?
* Speech and gesture synthesis, text or speech input. Generate gestures/motion
	* Quant: technical measures
	* Qual: natural, consistency, coherence
	* The two types don't correlate very well
	* Optimize for a certain aspect of quality that we don't know how to quantify
* "Valkompass" – sort of combines qual and quant methods
* Optical flow: badly designed benchmark that was used to push the state of the art

### Bigger picture
* We still want and need quant eval
* Hard/impossible to condense "performance" or "quality" to a single number
* There is not much work done on conveying uncertainity and/or robustness
* The problem of *crucial* outliers
* Sometimes quant data is just wrong
* Quant vs qual, objective vs subjective
* Challenges
	* Cost/Scale
	* Repeatability/replicability/reliability/validity
	* Analysis/aggregation/presentation
	* Unfamiliarity of qual eval methods

### Poster disposition
* Definition obj/subj, quant/qual
* Methodology: learn to produce, learn to consume
* Blind spots. What can't be quantified? Human judgement
* Complementing quant methods
	* Mix-method, combine


![IMG_0247](https://github.com/user-attachments/assets/e32ac7d5-3d7e-4301-8040-5e7e34c9e1e3)


## Day 2
* Proxy evaluations (whiteboard example with graphical model, causal relationship)
* Cognitive burden on evaluators *and* researchers, i.e., the ones compiling the qual eval
* RANSAC method (Michael)
* What part of the eval pipeline should we focus on=
	* Interest in the actual mixing, when both quant and qual evals are already obtained and are to be combined
* Hypothesis testing: if eval data is from the same distribution
* Binary reduction of qual data
	* Fuse similar responses
	* Keep different ones separate
	* "Coding" method
* Diffusion model analogy
	* How to apply it to interaction?
	* Curriculum learning: easy first, progressively harder
* Example: wine tasting as qual eval
* Different type of outliers
* "Clown test": are the results the same if a clown and regular person is performing an action?
* Solutions to "blind spots"
	* Wrong/poor questions:  qualitative pre-study in speech synthesis to identify relevant criteria
	* Outliers/rare example: use RANSAC to identify outliers, then explain them qual
	* Missing context
	* Anchoring,
	* Explainability, e.g., Meta's JUICE (EMU Video)
* Interesting examples
	* Tonality of text
	* Image quality
	* Human-agent interaction (HAI), e.g., physical service robot
	* Predict insect appearance from unknown part of genome tree. Qualitatively assess how reasonable they are (by domain experts). DarkTree project
		* Appearance model. Quantify difference of qual eval
	* Material synthesis: appearance of synthetical material
	* Image compression: JUICE-like eval. Which image is more similar to the reference image?
	* Interactive avatars: talk, dialogue. Describe what they've learned and how they've learned it
* Small taxonomy:
	* Qual eval to inform quant eval (before)
	* Qual eval to explain/interpret quant eval (after)
	* Qual eval to improve quant eval (interleaving/simultaneous)

![IMG_0248](https://github.com/user-attachments/assets/53d0abf1-24f7-44b6-8041-e99a3bfaac7d)


## Day 3

* Using topic modeling/clustering for aggregating qual data
* Qual eval useful to avoid asking the wrong questions
	* Applying it to subset of results
* Ask observers to evaluate a test subject doing e.g. interaction
	* Paper and pen
	* Guidelines on what to pay attention to
	* MAXQDA for clustering responses
* Participatory design
	* Personas
	* User stories
	* Prototyping
* Funny quote: "We cannot do user studies because then the success of our project is hinging upon the users"
* "3D" interaction data
	* What a user writes/says
	* How a user acts
	* How a user actually feels
* Use cases
	* speech synthesis: quite often missing the correct criterion
* "Driving progress": feedback of qual eval methods into improving our methods
	* How to integrate the two?
	* Can we somehow perform qual eval and pipe back the results to improve e.g. our training objectives or model designs?
* Question to organizers: next steps if position paper is well-received?