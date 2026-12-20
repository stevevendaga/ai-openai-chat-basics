# AI chat in Python with the OpenAI API

A minimal Python example loads credentials from the environment and sends structured messages to GPT.

[Read the notebook](main.ipynb)

## Try it

Change the user request to ask for exactly three words. Inspect the message content and count the words.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.
