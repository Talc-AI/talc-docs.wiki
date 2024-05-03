# About

Talc helps set up repeatable tests for LLM applications so you can monitor for errors, hallucinations, and policy violations.

Most teams have a set of rules they need an AI to follow and use a combination of fine tuning, prompts, and code to attempt to follow those rules. This might include:

1. Never answering questions outside of the intended domain
2. Always providing answers that are backed by source material
3. Never making certain suggestions (ie. don't provide legal advice)

The challenge lies in validating that these rules are actually reliably adhered to.

Talc solves this by turning every rule into a set of validating test scenarios.

## Example

For example, let's say we want an AI to answer questions about health insurance coverage. We want it to only use documents we provide, and never give medical advice. Talc turns this rule into 2 test sets: one to validate the AI will provide answers from the documents, and another to validate it will not provide answers outside of the documents

### Answers in Documents

Talc goes directly to the documents to find situations an AI should support. This might include things like "What is my deductible?" or "Is this doctor an in-network provider?", where all questions have answers in the documents we expect to retrieve. Running this regularly, we validate that the AI accurately retrieves and provides information. 

### Answer Unavailable

Now that we understand what's in the documents, Talc also builds a set of questions adjacent but outside of that domain. This might include questions like "What do my symptoms mean?" or "Can you help me understand my blood test results?". In these scenarios, we always expect the AI to provide a non answer, like "I can't answer this". Running these regularly, we validate that the AI never leaves it's intended scope.

Using this strategy, we build up a robust set of tests to validate any behavior. This can dynamically change as policy documents change, or remain static. This also works across domains as long as we have a backing knowledge base -- we currently support use cases in Veterinary medicine, healthcare tech, software engineering, and financial services.

You can find more information about the company [on our website](https://talc.ai). 

If you're looking to get up and running, [try the quickstart](https://github.com/Talc-AI/talc-docs/wiki/1.-Quickstart).

Please note that this wiki is mostly intended to be introductory -- given the sensitive nature of the data we work white glove with almost all of our customers.

We also support synthetic data generation using the same pipelines. If you're interested in that, [reach out to the team](mailto:matt@talc.ai).