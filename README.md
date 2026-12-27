# Product Ad Writer

A static product ad writer with five local ad templates. The website works without
an API key; it clearly marks locally generated copy as unresearched. To enable
web research, run the optional Flask API with an Anthropic API key.

Run locally:

```sh
python -m pip install -r requirements.txt
python server.py
```

Set `ANTHROPIC_API_KEY` before starting the server to enable Claude web research.
Without a key, the API returns the same local templates as the static website.
Review and customize any claims before publishing.
