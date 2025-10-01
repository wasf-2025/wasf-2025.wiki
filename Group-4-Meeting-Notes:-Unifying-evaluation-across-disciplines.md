# Day 1 - finding a question to work on

* possible problem to work on - if you mapped out evaluation methods in all of the fields, where would there be plank spots?
* how to evaluate when there's no singular ground truth
* what to do about evaluation when you would have to ask a human every time and that's expensive
* evaluating in the long tail in all the modalities - comes up in affective computing as well because strong emotions like anger and sadness are rare --> also Zipfian distribution
* tail areas may be more catastrophic (breaking the robot) 
* talking to ESL speakers: a model can find a better solution than imitation what native speakers do when talking to ESL speakers
* generating gestures: high-meaning behaviour is in the long tail, but those are the gestures that add value
* how do you force systems to generate from the long tail?
* language and creativity - humans are inherently motivated to use long-tail phenomena because it's fun
* language creativity is just confusing to second-language speakers
* language models have different goals - is the ideal LLM exactly like a human, or is it better at some aspects like logic?
* do we first sample an instance of a human, and then from that human's repertoire, or do we only care if this is behaviour that some human could have?
* there is not one human ground truth and there is also not only one English
* we might want to be able to input in the model the demographics that we want to model 
* the Turing Test was solved by someone just imitating a 13-y/o Russian boy
* people interpret gestures from different cultures around the world as personality shifts, e.g. more neurotic. Problem of attribution: do you attribute a certain behaviour to a model failure, or to a personality that's being purposely projected?
* emotion recognition: people display very different behaviour based on their backgrounds
* even if humans have different perspectives, but you want the model to be consistent in where in this distribution it situates itself
* do you first sample a human, and then from their behaviour, or do you sample from the breadth of human behaviour directly? And you can't even sample a human, so it would have to be a set of demographic characteristics, and even that doesn't fully model a human.
* intentionally choosing a persona for a model you're interacting with
* NLP may have something to teach other areas because many evaluation problems only come up once systems improve beyond a certain point and you need more complex evaluations
* NLP has been dealing with generating text and evaluating it for a long time, like BLEU was great for a long time and now you can't use it anymore, and these problems will come up in other fields as they start doing more generation
* if you give a caption to an image generation system, it can come up with any number of different scenes and most are probably fine, and then how do you score that
* will we have to integrate evaluations into usage? pick up feedback as systems are actually being used
* evaluation has become very valuable to companies because it drives development, so many important types of evaluation will not be available to academic researchers
* openAI has a paper that hallucination happens because too many multiple-choice tests were used where you don't get penalised for guessing and "I don't know" is not an answer choice
* subjective types of problems are interesting
* in psychology, there is an entire group of people thinking about how to make questionnaires
* we could make a poster that is about a matrix of evaluation dimensions and then place different evaluation methods in different fields
* in some fields, you do evaluation by sampling lots of outputs and projecting them into an embedding space and then comparing that to your gold distribution
* we can tackle a taxonomy / map / framework of evaluations for our poster?
* in graphics, there is scepticism about the value of quantitative metrics, and in vision they're very used to them

# Day 2 - preparing a poster on A Taxonomy of Evaluation of Generative AI across Different Domains to Identify Blindspots
* questions for the poster: why is this problem relevant, how will we identify dimensions
* find a structure and fill in the details
* we don't have to present a simple solution this week in this group, it could also be a proposal for e.g. a forum where researchers can compare their evaluation approaches
* we could do a model application here and pick some domains and some dimensions
* we might have to subselect tasks from each of our domains because that would be too many otherwise, especially for NLP
* develop a vocabular that's general to all the fields, instead of domain-specific opaque technical terms
* motivation: develop a common vocabulary, share best practices and identify blind spots
* methodology: create a matrix of domains vs. themes, e.g. long tail evaluations, multiple ground truths, naturalness, consistency, user evaluation, impact of context and culture on what's being measured 

# Day 2 - post-poster: getting started on identifying dimensions for the taxonomy
* evaluations that give you insight into what's not working and how you can get insight are good. In-person studies in robot interaction and structured interviews can provide that, prolific can't
* iterative feedback process for systems. formative assessment is like homework, for learning, and summative is the test at the end of a class
* columns can be tasks (not general domains) and rows could be the general categories from what the other group was doing. We can build a prototype to see if the cells in this make sense
* 