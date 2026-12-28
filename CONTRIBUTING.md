# Contributing to TCG Card Recognizer

Start with [the setup guide](README.md). For an issue, include the Python version, database snapshot, image dimensions and top five returned IDs. Use the smallest reproducible example. Report sensitive problems privately using [the security guide](SECURITY.md).

## Before a pull request

Use a synthetic image and temporary database for new ranking tests. Include ties or missing records when relevant.

```sh
python -m unittest discover -s tests -v
```

Keep the change focused, describe what you tested and note anything you could not verify. Update the relevant example or screenshot when behavior changes.
