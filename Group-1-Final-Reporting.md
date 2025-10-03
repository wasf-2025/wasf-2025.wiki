# Final Reporting by WASF Group 1: Raising the Profile of **Good** Evaluation

Researchers at the workshop already bring together much expertise and ongoing work on improving evaluation practices in generative AI. All of that work should, of course, continue: “keep doing what you’re doing: position papers, reporting statistics on suboptimal evaluation”. In our discussions, we have tried to identify a number of *additional* steps we could take to raise the profile of that work even further. These include (i) encouraging a change in the incentive structure for researchers and generative AI providers (e.g., by recommending changes to reviewing guidelines or regulations); (ii) presenting common pitfalls and best practices in ways that help researchers and other key players; (iii) helping evaluation-researchers to disseminate their work using up-to-date communication strategies; (iv) providing software tools that make all of the above recommendations easier to follow-up on.

To summarize, we identified four core solutions to the problem of _Raising the Profile of **Good** Evaluation_:
1. [Reshaping Incentives](#reshaping-incentives)
2. [Providing Resources](#providing-resources)
3. [Boosting Communication](#boosting-communication)
4. [Tooling](#tooling)

> See also the final reporting slides for group 1.

## Reshaping Incentives {#reshaping-incentives}

Good evaluation is not always properly incentivized: reviewers and regulators might not realize that one way of evaluating is better than another way, journalists might cover “major advances” without realizing that the provided scores are cherry-picked, and customers might fall for good marketing, even though claims are at odds with outcomes of solid evaluation. Influencing the behavior of these third parties is challenging, we considered the following steps we can take: 

* Reaching out to conference organizers, journalists, companies and other stakeholders about how to spot the signatures of good and bad evaluation, and providing example texts that can be use in this effort;  
* Keeping track of calls for ‘stakeholder consultations’ for European, national or transnational AI regulations that involve evaluations (such as the EU’s Code of Practice).  
* Providing educational materials that can be incorporated in AI bachelor, master and PhD programs to encourage indoctrinating students with evaluation practices even before they start working for major generative AI providers.

### Who is driving the effort {#who-is-driving-the-effort}

Unclear \- none of the group members seem to be in a good position for driving this.

## Providing Resources {#providing-resources}

We aim for creating an easy to find and easy to refer resource that lists the common pitfalls and best practices in GenAI evaluation, in ways that (1) make it easy for researchers to learn about these topics, and that (2) lend it the authority that researchers may lean on in disputes with editors or reviewers. For different audiences and uses, different styles of presenting the information might be needed. We believe three ‘media types’ would be useful:

* A github resource (in markdown, with version control & frequent updating through pull request) of numbered, labeled and succinctly described pitfalls and best practices – we will try to provide an example.  
* A format for ‘evaluation cards’ that succinctly describe the key aspects of evaluation needed for replication and trustworthiness – we will try to provide an example.  
* A paper checking tool, that flags potential problems and perhaps automatically generates a draft evaluation card – we will try to provide a demo.

### Who is driving the effort {#who-is-driving-the-effort-1}

All group members in different capacities.

## Boosting Communication {#boosting-communication}

### Concrete next steps {#concrete-next-steps}

* Publish guidelines on how to release and market evaluation best-practices and benchmarks. With content along the lines of:  
  * share your work on twitter/linkedin/bluesky/reddit/discord/huggingface  
  * showcase your work with a website or demo  
  * reach out to people: DM / email them directly

### Plan for implementing next steps {#plan-for-implementing-next-steps}

* Gather information  
  * Perform a literature study of relevant work/blogposts/projects  
  * Get the opinion from researchers on their best practices/pitfalls when it comes to communicating their work.  
  * Collect examples of good tools/channels/approaches that can be used for communication.  
* Write the guide  
* Publish the guide as a GitHub repo/page and add it as a reference to the WASF position paper (TBD).

### Who is driving the effort {#who-is-driving-the-effort-2}

Mainly Valentina but also others from the group.

## Tooling {#tooling}

### Concrete next steps {#concrete-next-steps-1}

guidelines on how to build your benchmarks:  
\- how and where to store data, private or not, using a viewer etc..  
\- have an agnostic API for inference, making your benchmark runnable for anyone with a new model as long as they follow standards for inference  
\- separate data, metrics, and inference (making it flexible)  
\- share it on github with a fixed version that you used for your experiments (making it reproducible)  
\- best case scenario is to add it to an existing framework that is used.

### Plan for implementing next steps {#plan-for-implementing-next-steps-1}

\- gather info  
\- write the guide  
\- publish the guide and use it as reference

### Who is driving the effort {#who-is-driving-the-effort-3}

Mainly Nathan. Christoph is responsible for migrating the pitfall checker.