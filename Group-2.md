### Day 1 Notes

### Day 2 Notes

### Day 3 Notes

**Group 2 Notes**

1. **Definitions**  

   1. What is artificial intelligence (AI)?  
      1. “The study and construction of agents that do the right thing” p. 4 in Russell, S. and Norvig, P. (2021). Artificial Intelligence: A modern approach. Prentice-Hall, Englewood Cliffs, 4th edition.   
      2. A catch-all and hyped term for modern tech  
   2. What is machine learning (ML)?  
      1. “learning from data” p. 1 in Hastie, T., Tibshirani, R., and Friedman, J. (2009). The Elements of Statistical Learning: Data Mining, Inference, and Prediction. Springer-Verlag, 2 edition.  
      2. Bob: ML is a subset of AI. There are ways of constructing AI agents that don’t learn from data.  
   3. What is generative AI?  
      1. Bob: Given a set of variables {x\_i} and another variable y, generative AI is the study and construction of agents that can infer {x\_i} given y. A probabilistic perspective is the estimation of parameters \\theta in the (likelihood) distribution P({x\_i}| y; \\theta). (Hastie, Tibshirani and Friedman (2009) argue that all machine learning is a mixture between two extremes: the nearest neighbor classifier and linear regression. All of these can be cast in a probabilistic framework.) In this sense, evaluation is a *simple* matter of measuring how well the estimated likelihood distribution fits the (assumed to exist) true one.  
      2. Simon King: “The model is non-deterministic during inference”. Model: “distribution of some data”   
      3. Sebastien Le Maguer: “A model producing something.”   
      4. Gustav's slides: “Generative AI” is highly capable generative models used for synthesis Synthesis (a.k.a. generation) maps from attributes to observations From low-information/ low-dimensional spaces to high information/ dimensionality spaces  
      5. Michael Neff: “I think the term is short-hand referring to using a deep machine learning model to synthesize content in one or more modalities” Content: images, text, motion, audio, etc. (“I don’t use ‘generative AI in my writing unless perhaps the term is relevant for a grant application …”)  
      6. Angelica Lim: “An agent generating information to make a decision given percepts about the world”  
      7. “We define ‘generative artificial intelligence (AI)’ to encompass machine learning products that feature models whose output spaces overlap in part or in full with their input spaces during training, though not necessarily inference.”in Jiang, H., Brown, L., Cheng, J., Artist, A., Khan, M., Gupta, A., Workman, D., Hanna, A., Flowers, J., and Gebru, T. (2023). Ai art and its impact on artists. In Proc. AIES.  
      8. 

2. **Best practices guides and reviews of evaluation practices**  

   1. Let's not reinvent the wheel – gather resources of existing ones & ask others to share.  
      1. TTS:   
         1. "Good practices for evaluation of synthesized speech" [https://arxiv.org/abs/2503.03250v1](https://arxiv.org/abs/2503.03250v1)  
         2. “Are we using enough listeners? No\! An empirically-supported critique of Interspeech 2014 TTS evaluations” [https://www.isca-archive.org/interspeech\_2015/wester15c\_interspeech.pdf](https://www.isca-archive.org/interspeech_2015/wester15c_interspeech.pdf)  
         3. "Crowdsourced Assessment of Speech Synthesis"  [https://onlinelibrary.wiley.com/doi/abs/10.1002/9781118541241.ch7](https://onlinelibrary.wiley.com/doi/abs/10.1002/9781118541241.ch7)  
         4. “Hot topics in speech synthesis evaluation”  [https://www.isca-archive.org/ssw\_2025/bailly25\_ssw.pdf](https://www.isca-archive.org/ssw_2025/bailly25_ssw.pdf)  
         5. 
      2. Music generation  
         1. Focus on evaluating outputs and uses of gen AI models that generate music: Lerch, A., Arthur, C., Bryan-Kinns, N., Ford, C., Sun, Q., and Vinay, A. (2025). Survey on the evaluation of generative models in music, ACM Computing Surveys. [https://doi.org/10.1145/3769106](https://doi.org/10.1145/3769106)   
         2. Focus on evaluating AI research and researchers in the context of traditional Irish music: Kanhov, E., Kaila, A.-K., and Sturm, B. L. T. (2025). Innovation, data colonialism and ethics: critical reflections on the impacts of ai on irish traditional music. J. New Music Research.  
         3. Evaluating companies applying gen AI to music: [https://ai-ok.org/](https://ai-ok.org/)   
      3. Image Quality Evaluation with a focus on image restoration  
         1. Capitalizing on Existing Resources:  
            1. Datasets: Multiple small image datasets with human quality labels (typically MOS) are available.  
            2. Metrics: A couple of image-difference metrics exist that incorporate human perceptual characteristics, including eye optics, the Contrast Sensitivity Function (CSF), visual masking, and luminance adaptation mechanisms.  
         2. Leveraging Current Assets  
            1. Metric Training & Ensembles: Train existing state-of-the-art quality metrics on available MOS datasets (some of them should be extended to make them learnable). Combine them in ensembles to generate pseudo-MOS labels through forward models of distorted image generation, generalizing across image content and distortion levels.   
            2. Diffusion Model Latent Spaces: Tap into the rich representational capacity of diffusion model latent spaces. Fine-tune them for automatic quality labeling using the pseudo-human training data from the previous step.   
            3. Next-Generation Metrics: Use these massive pseudo-human datasets to train the next generation of perceptual quality metrics.  
         3. Improve Human Data Meaningfully  
            1. Targeted Human Annotation: During evaluation, identify weak points of the trained metrics with respect to specific image content, distortion types, and distortion intensities. Acquire targeted human data to fill these gaps.   
            2. Iterative Refinement: Repeat steps 2a-c with the augmented human-labeled datasets, progressively improving metric robustness and generalization.  
         4. Application to Image Restoration  
            1. Restoration via Diffusion Models: Perform image restoration using diffusion models fine-tuned with the developed quality metrics.   
            2. Visibility Maps as Guidance: Incorporate visibility maps produced by these metrics as loss functions for curriculum learning, ensuring perceptually aligned improvements.   
      4. LLMs:  
         1. The LLM Evaluation guidebook  [https://github.com/huggingface/evaluation-guidebook](https://github.com/huggingface/evaluation-guidebook)  
   2. **Collaborate with Group 5 – their matrix \+ our correctness/convenience framework**  
      1. Matrix: topics x themes  
      2. Convenience/correctness: first consider the ideal most correct evaluation; compromises for convenience should be justified or reconsidered  
         1. "convenient" is very differently defined for different areas  
      3. Different evaluations (and convenience/correctness tradeoffs) for different stages of the project

3. **Hub/3rd party for submitting systems for evaluations following best practices**  

   1. Software but also service  
   2. evolving for new use cases  
   3. HuggingFace: submit your system and it is tested in a standardized way (apples to apples);  
      Maybeduck: more customizable;  
      arenas for pairwise comparisons  
   4. what about e.g. low-resource languages?  
      There will always be special cases and especially as we move towards multimodal.  
      but enough people doing e.g. basic MOS tests for English/Chinese that it would still be useful & help enforce good practices more than they are currently followed.  
   5. Ensure that evaluations are done by people who know well how to do evaluation  
      1. they can additionally provide a certification that the evaluation is correct for what you are doing  
   6. “One size does not fit all” \- there’s a risk people think a specific evaluation method/setup is enough for any use case/context “this is how you do it and everything you need to do” similar to small contextless MOS evaluations for TTS.  
   7. Not about competition but about convenience+correctness  
   8. difficulties   
      1. for NLP: there are too many different tasks.  
      2. super costly – who pays?  
      3. lots of criticism that your evaluation choices favor some kinds of models over others  
      4. new tasks \-\> new formats \-\> someone has to redo the evaluation framework (e.g. json)  
   9. lowers the barrier of entry not just for new researchers and companies but also others  

4. **Independent certification**  

   1. Graphics Replicability Stamp Initiative [https://www.replicabilitystamp.org/](https://www.replicabilitystamp.org/): an endorsement of the replicability of the results presented in the paper and the recognition of the service provided to the community by releasing the code.  ACM, IEEE, etc.  theme is graphics.  
   2. useful for reproducibility of e.g. open-sourced code.  Specifically for reproducing data in tables in papers.  
   3. Could be used as part of service to provide expert approval of evaluation approach  

   —-------

**Concrete next steps and plans for implementation.**

1. **Definitions (genAI, etc.)**  
   Bob has collected a lot of definitions from different people and synthesis will be done to go in the position paper.

2. **Best practices guides and reviews of evaluation practices**  
   Continue to collect & synthesize.  This should go in the position paper and a collection should be put online somewhere.  Wiki, arxiv, etc.  **reference collection.**  Everyone can add to this, Erica can lead this  
   Next step: formulate a **summary** from these resources into a general set of best practices for the position paper.  

3. **Hub/3rd party for submitting systems for evaluations following best practices**  
   Collect a list of existing evaluation platforms.  External link can go in the position paper.  
   Actually creating a new one is a major endeavor that we don't have any particular lead on but we can reconsider later.  They would need to be field-specific to some extent.  

4. **Independent certification**  
   Who: academic societies, volunteers.
