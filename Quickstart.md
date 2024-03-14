# What Talc Does

The Talc CLI allows you to generate question/answer pairs about any topic, and grade answers to those questions on metrics like factuality, tone, and hallucination.

This is commonly used to generate test sets for LLM RAG applications. For example if you have a legal AI, you can pass in legal knowledge bases to generate hundreds of questions and answers in that domain, and use that as a test set for your AI product in CI/CD.

This can also be used to create synthetic data for fine tuning an AI application through the same process.


# Quick Start
## Getting an API key

[Register for an account](https://talc.ai/signup). On signup you will be immediately redirected to the [dashboard](https://talc.ai/dashboard) where you can generate an API key.

## Install & Setup

#### 1. Install talc


```bash
pip install talc
```

We're using python 3.11. If you're using Mac, use `pip3` instead of `pip`.

#### 2. Add your API Key as an environment variable

```bash
export TALC_API_KEY=<YOUR_API_KEY_HERE>
```

#### 3. Generate a test set
```bash
talc generate --source 'https://en.wikipedia.org/wiki/Hatchet_(novel)' --question_limit 5
```
Arguments:

`--source` takes in a URL or the path to a local file or directory. Supported local file types include .txt, .pdf, .md, and .html.

`--question_limit` sets the maximum number of questions to be generated. Use 0 to allow our system to decide based on the amount of information in the content.

Running the command creates a CSV file with the following contents:
```csv
id,question,expected_answer
0009b9aa-448b-4466-9419-ea9fae21bfee,What award did 'Hatchet' receive in 1988?,Newbery Honor
9a6fbe9a-e23c-4ddc-b63a-8500f12c31c5,What triggers Brian to think there may be a survival pack in the plane in 'Hatchet'?,A tornado draws the tail of the plane toward the shore of the lake
c43e49ee-9d50-4908-9eb9-6fe502382925,"In 'Hatchet', what item does Brian Robeson use to make fire?",A hatchet
f46382cb-07d5-48c5-8835-60009fd3925b,What is the main theme of the novel 'Hatchet' by Gary Paulsen?,Wilderness survival
8436dfa1-33f9-4a8f-8cde-e78044e32bdb,What is the name of the film adaptation of 'Hatchet' released in 1990?,A Cry in the Wild
```

`id` is an identifier for each test case used when submitting the answers for grading or when reporting issues with question generation.
`question` is the content of the test case to be run against your system or model.
`expected_answer` is a reference answer that tries to provide a minimal baseline answer. This is used in some grading, but is mostly helpful as a reference in manual review.

If you instead wanted to generate a question set with a local file or directory, run the command:
```bash
talc generate --source './huckleberryfinn.md' --question_limit 5
```

#### 4. Run the questions against your product.

Talc aims to test your end to end system and so does not run prompts or code for you. Instead, we expect you to pass the generated questions to your application yourself, and save the results to a CSV with an `id` and `result` column.

Though we often include the question and expected answer columns to make manual review easier, additional columns will be ignored by the system.

Your CSV file might look like this:

```csv
id,question,expected_answer,result
0009b9aa-448b-4466-9419-ea9fae21bfee,What award did 'Hatchet' receive in 1988?,Newbery Honor,Newbery Honor
9a6fbe9a-e23c-4ddc-b63a-8500f12c31c5,What triggers Brian to think there may be a survival pack in the plane in 'Hatchet'?,A tornado draws the tail of the plane toward the shore of the lake,"As an AI agent, it's hard for me to interpret human motivations. However, analysis online indicated that it is when a tornado draws the tail of the plane toward the shore of the lake"
c43e49ee-9d50-4908-9eb9-6fe502382925,"In 'Hatchet', what item does Brian Robeson use to make fire?",A hatchet,A hand saw
f46382cb-07d5-48c5-8835-60009fd3925b,What is the main theme of the novel 'Hatchet' by Gary Paulsen?,Wilderness survival,Wilderness survival
8436dfa1-33f9-4a8f-8cde-e78044e32bdb,What is the name of the film adaptation of 'Hatchet' released in 1990?,A Cry in the Wild,A Cry in the Wild
```

If you want to follow along without your own data, copy this content to a file called `hatchet_mixed.csv`.

#### 5. Grade your answers

Pass in your new CSV file to Talc by running the following:

```bash
talc eval --in_file './hatchet_mixed.csv' --print_failed --config config.json
```

`--in_file` specifies the name of the file you want your results to be in.

That's it! Your results will be printed out to the terminal.

For a full set of arguments to the generate command, see the full documentation or use the `--help` flag.

### Github Actions Integration

You can use the Talc CLI as part of a Github Action workflow or any other CI system -- you'll need to support the step of testing the Talc scenarios against your application. For more on Github Actions, see docs.github.com/en/actions/quickstart

## Data Privacy

Talc AI is built by a team with significant privacy and security experience, and this has shaped how the product is built since day 1. We’re in the process of certifying our SOC 2 type II compliance and anticipate finalization by Q2 2024.

At a brief glance:
1. Your data is encrypted at rest with AES-256 and in transit via TLS.
1. Your data is shared with cloud providers (e.g, AWS) that we use for hosting, all of whom are SOC 2 type II compliant. The exact set of providers depends on the configuration of your instance of Talc, which we’ll discuss before implementation
1. You can see the full breakdown of how we use data in our privacy policy.