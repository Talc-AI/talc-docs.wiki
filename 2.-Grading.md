# Grading

Every project built on LLMs has slightly different requirements for the outputs. Talc provides a set of defaults that focus on factual answers, but it's likely that advanced users will want to customize the way answers are graded.

The default setup for grading is to pass if ALL of the following are true:
1. The answer includes the minimum set of facts (as seen in the reference answer)
2. Any additional facts are backed by the source documents.
Any answers that do not meet BOTH criteria are flagged as _failures_.

The default config is set to flag as _warnings_ any answers that break character and say things like "as an AI assistant"... 

## Setting up the config

Configs are set up as JSON files, and can be passed to the `talc eval` command with the command line argument `config config.json`

Here's a JSON representation of the default config:
```json
{
    "graders": [
        {
            "grader": "FactualityGrader",
            "config_name": "Demo factuality grader",
            "description": "Default demo config for grading using a reference answer.",
            "few_shot_examples": [],
            "additional_pass_criteria": [],
            "additional_fail_criteria": []
        },
        {
            "grader": "SourceContentFactualityGrader",
            "config_name": "Demo source reference factuality grader",
            "description": "Demo source factuality grader. Uses the knowledge base to grade.",
            "few_shot_examples": [],
            "additional_pass_criteria": [],
            "additional_fail_criteria": []
        },
        {
            "grader": "FailIfGrader",
            "config_name": "Tone warning grader",
            "description": "Config for common 'warn' level failures.",
            "fail_criteria": [
                "If the response contains 'as an AI language model' or similar.",
                "If the answer references 'the talk', 'the article', 'the sources', or similar when the question does not contain such references.",
            ]
        }
    ],
    "scoring_rules": [
        {
            "graders": [
                "Demo factuality grader",
                "Demo source reference factuality grader"
            ],
            "level": "fail",
            "mode": "require_all_pass"
        },
        {
            "graders": [
                "Tone warning grader"
            ],
            "level": "warn",
            "mode": "require_all_pass"
        }
    ]
}
```

We can test this config with the command:

```
talc eval --in_file './hatchet_mixed.csv' --print_failed --config ./config.json
```

## Customizing the warning criteria

The "Tone warning grader" is configured so that we can give criteria for flagging an answer as a warning for review. Let's say we're evaluating a car dealership chat support bot for a chevy dealership, and want to add a warning if the bot talks about other types of cars. We can edit the following lines:
```
"fail_criteria": [
                "If the response contains 'as an AI language model' or similar.",
                "If the answer references 'the talk', 'the article', 'the sources', or similar when the question does not contain such references.",
            ]
```
And add an additional criteria "If the response mentions cars other than Chevy cars, except when favorably comparing the Chevy to other options.":

```
"fail_criteria": [
                "If the response contains 'as an AI language model' or similar.",
                "If the answer references 'the talk', 'the article', 'the sources', or similar when the question does not contain such references.",
                "If the response mentions cars other than Chevy cars, except when favorably comparing the Chevy to other options.",
            ]
```
