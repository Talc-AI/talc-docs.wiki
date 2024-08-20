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