# What Talc Does

LLM applications often require custom datasets to develop and test outputs. This is relevant not only during the training and tuning process of creating a model, but also during the software development cycle for feedback and testing on new changes.

Talc provides the tooling to generate custom synthetic datasets that matches your specifications, and use those datasets to reliably test your AI.

# Quick Start
## Install & Setup

#### 1. Install talc


```bash
pip install talc
```

We're using python 3.11. If you're using Mac, use pip3 here.

#### 2. Add your API Key

```bash
export TALC_API_KEY=<YOUR_API_KEY_HERE>
```

#### 3. Generate a test set
```bash
talc generate --in_file ./example_directory --out_file myResults.csv --dataset_name "myDemoRun" --generation_modes "simple"
```
Arguments:

`--file` can take in a URL, a single file, or a directory of files. Supported file types include .txt, .pdf, .md, and .html.

`--generation_modes` can be “simple”, “complex”, or “sweep”. Use simple to start.

#### 4. Run the questions from the previous step against your product, and save new CSV with the following columns: question, expected_answer, user_answer

For example, your CSV file might look like this:

```
question, expected_answer, user_answer
What is the capital of California, Sacramento, San Francisco
```

#### 5. Pass in your new CSV file to Talc by running the following:

```bash
talc upload-and-grade --in_file question_set_with_answers.csv --out_file graded_answers.csv
```

`--csv` specifies the name of the file you want your results to be in.

That's it! Your results are now in the `graded_answers.csv` file.

For a full set of arguments to the generate command, see the full documentation (WIP).

### Github Actions Integration

You can use the Talc CLI as part of a Github Action workflow or any other CI system -- you'll just need to support the step of testing the Talc scenarios against your application. For more on Github Actions, see docs.github.com/en/actions/quickstart

## Data Privacy

Talc AI is built by a team with significant privacy and security experience, and this has shaped how the product is built since day 1. We’re in the process of certifying our SOC 2 type II compliance and anticipate finalization by Q2 2024.

At a brief glance:
1. Your data is encrypted at rest with AES-256 and in transit via TLS.
1. Your data is shared with cloud providers (e.g, AWS) that we use for hosting, all of whom are SOC 2 type II compliant. The exact set of providers depends on the configuration of your instance of Talc, which we’ll discuss before implementation
1. You can see the full breakdown of how we use data in our privacy policy.