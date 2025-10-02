## 251001 13.00-17.00
**Big question**

Is this way of looking at evaluation universal? 

"-Robotics would break it immediately 
-But is robotics even gen AI?
-Maybe we should talk about a valid output space?"

### Output
* Text: Aligned with data, (_BM: Perplexity, BLEU_) 
* Speech: Aligned with data (_BM: Signal based, distribution_) 
* Sign Language/motion: Plausible human poses (_BM: Motion dynamics, physical constraints_) 
* Image: (_BM: FID_)

### Correctness/Plausibility → Intelligibility
Discussion: Does it have to be grammatically  correct to be intelligible? No
* Text: Correct, readable text → Carry the intended meaning. Would a typical speaker of the language understand what was meant? (_BM: HelloSWAG, Winograd_)
* Code: Executable code → does something useful  
* Speech: Transcribable (Catch every word) (_BM: Embedding distance - model based, Whisper for TTS - model based_) → meaningful ie propositional content (you don’t need all the words to understand the meaning) (_BM: Blizzard Challenge_)
* Sign Language: meaningful ie propositional content (_BM: Phoenix_), Sync between manual and non manual features
* Dance/Co speech gesturing:  Plausible human poses → Appropriateness
* Image: Structure → Meaningful recognisable (_BM: ConceptBench/CompAlign_)
* Video: Continuous/Coherence → Meaningful recognisable 
* Robotics: Possible → Functional
* VLMs: Correct → Meaningful (_BM: CLIP_)

### Naturalness
Discussion: Text has passed turing test. It does not matter if we compare to the average, or the best human. 
* Text: Passes the Turing test (Human Level), Benchmark threshold. _BM: LMSYS Chatbot Arena, Alpaca Eval_
* Code: (Good code? Not really discussed)
* Speech: Voice-like, expressive, prosody, (_BM: TTS Arena, TTSDS2_)
* Sign Language: Expressiveness, transition between signs, 
* Dance/Co speech gesturing:  Alignment + Motion dynamics (_BM: GENEA Challenge_)
* Image: Naturally grounded (but based on conditioning, it is ok with astronauts riding horses on the moon), low noise (_BM: GenAI Bench, T2I-CompBench ++_)
* Video: Physics grounding, temporal consistency, object permanence etc (_BM: VideoArena (Artif. Analysis), VBench-2.0, TemporalBench, FETV_)
* Robotics: Human-like movement, Smoothness, Consistency of speed
* VLMs: Human-level (_BM: Video-eval pro, MegaBench_)

### Capabilities/Application
* Text: Style, Coding (_BM: SWE-bench, LiveCode Bench_), Math (_BM: GSM8K, MATH, AIME24, 25, Frontier Math, HLE_), Long-context (_BM: HELMET, RULER_), Tool use (_BM: GAIA, TAU2 Bench, MCPBench_), Reasoning (_BM: ARC AGI, ARC (A12), Game evaluation_), Knowledge (_BM: MMLU, MMLU Pro/Redux + GPQA Diamond + HLE_), Instruction following (_BM: IFEval, IFBench_)
* Speech: ?
* Sign Language/Motion: ?
* Image: Style, Artistry, Photorealistic, Cartoon
* Video: ?
* Robotics: ?


### Society Impact
* Text: (_BM: Heisse Lab, Anthropic, ML Commons, METR, UK AISI, CAIS_)

[HF Benchmark list](https://github.com/huggingface/evaluation-guidebook/blob/main/yearly_dives/2025-evaluations-for-useful-models.md)

![IMG_3531](https://github.com/user-attachments/assets/d1ea97af-6fac-4153-bf22-64e748dd9c95)
![IMG_2478](https://github.com/user-attachments/assets/b7552116-a1c5-4212-952b-5d0c3c81fed2)
