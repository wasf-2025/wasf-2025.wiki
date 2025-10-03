# DarkTree
<img alt="darktree1" src="https://github.com/user-attachments/assets/1c6c90cd-ef6c-46bb-b05f-661e217e0b7e" />
<img alt="darktree2" src="https://github.com/user-attachments/assets/2691b107-65aa-4ba5-abdb-643db331be76" />

Setting: From the DarkTree project (see above) we have a multi-modal foundation model (including decoders) of insect appearance, genetic code (full and bar-code), and taxonomy description.


Hypothetical case where qualitative can complement: The appearance of a yet unseen species is predicted. This prediction can be assessed by a human expert, possibly initiating a new, different generation. Once the new species happens to appear (could be by hold-out cross validation), the original and updated appearance can be evaluated quantitatively.


# Human-Agent Interaction
[Video](https://github.com/user-attachments/assets/74eff393-d7bc-4885-a0ef-b697e1241b67)

Model of a virtual agent capable of conducting motivational interview MI sessions by dynamically adapting verbally and nonverbally to users in real time.

Experiment:
Validate the facial expression model: They were learned on an MI corpus. A diffusion model takes into account user’s current and previous facial expressions, dialogue acts, and agent’s facial expression.
* 3 conditions: model, no facial expression, mismatch
  * objective assessment: self-disclosure, operationalised as a combination of the number of words, sentiment valence, and sentimentality expressed by participants during the interaction.
  * Subjective measures were collected via questionnaires assessing perceived attitude and alignment of behaviour, social rapport, and MI quality, the latter being measured using the CEMI and MITI scales.
  * Link between facial expressions and MI: mediation analysis to examine whether the effect of perceived attitude on MI quality ratings was mediated by other social factors as social rapport.

* Validate the dialogue manager: The dialogue is generated using LLM. The dialogue manager is able to adapt to different user profiles and to users’ dialogue acts using RL.
  * 2 conditions: model, LLM
  * Subjective measures of quality of the interaction: social rapport and MI quality