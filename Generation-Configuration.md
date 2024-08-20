For more fine grained control, we can use the --config argument to add a data generation config.

The config file looks like this:

    {
        "name": "config_sample",
        "knowledge_bases": [
            "12345"
        ],
        "question_configs": [
            {
                "question_type": "SimpleQuestion",
                "question_limit": 5,
                "positive_examples": [
                    {
                        "question": "Is this an example of a question?",
                        "reference_answer": "Yes"
                    }
                ],
                "negative_examples": [],
                "extra_criteria": [
                    "Questions should be clear and concise.",
                    "Questions should never refer to 'the text', 'the article', or similar. If the source is a particular standard it's acceptable to refer to the standard by name, e.g, 'under ssap 21...'. Otherwise, questions should be answerable without the text."
                ]
            }
        }
    }

Notice that the configuration takes a knowledge_bases argument. This is because data generation is done in two steps:

1) Transforming an input source (ie. files, websites) into a knowledge base, and 
2) Creating a dataset from a given knowledge base.

Both 1 and 2 are done by default in the generate command, but can be split up with use of the config. This allows for tweaking of dataset properties without re-ingesting the same knowledge base.

In order to upload a knowledge base alone, use the `talc upload-kb`. For example,

`talc upload-kb --source "www.wikipedia.com/golden_state_warriors"`

The command will return a knowledge base ID when it's done running.

TODO: Max details about config file here.
