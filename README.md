# AI Training

Small, practical exercises for learning how to work with AI and large language models. Each day folder contains examples, notes, or assignment work.

## What’s inside

| Folder | Topic | Start here |
|---|---|---|
| [Day01](Day01/) | Prompting hosted models with Groq and running local models with Ollama | [Groq examples](Day01/groq/) · [Ollama setup guide](Day01/ollama/ollama_windows_powershell_guide.md) |
| [Day02](Day02/) | Classifying support tickets with zero-shot, few-shot, and JSON prompts | [Assignment files](#day-02-assignment) |
| [Day03](Day03/) | Retrieval-Augmented Generation (RAG) | [Local notebook](Day03/Rag.ipynb) · [Kaggle notebook](https://www.kaggle.com/code/abdulla03/sessions-3-rag) |

## Day 01: Language model basics

The Groq examples show how to:

- Send a prompt and read the model’s response.
- Give the model a system instruction.
- Continue a conversation with earlier context.
- Send a request directly to the Groq chat completions API.

Example responses are saved alongside the scripts. To run a script, open PowerShell in the Groq folder and run:

```powershell
python .\1_groq_demo.py
```

The direct API example needs the `requests` package and a Groq API key. Set the key in PowerShell before running it:

```powershell
$env:GROQ_API_KEY = "your-api-key"
python .\request_api.py
```

For local models, follow the [Ollama Windows guide](Day01/ollama/ollama_windows_powershell_guide.md).

## Day 02: Support-ticket assignment

The assignment uses five fictional tickets to compare zero-shot and few-shot routing prompts, then checks the JSON responses. Each question has its own file:

1. [Write and label five tickets](Day02/question1_tickets.md)
2. [Compare both prompts and routing scores](Day02/question2_prompt_comparison.md)
3. [Review the JSON prompt and responses](Day02/question3_json_results.md)
4. [See the scores and one limitation](Day02/question4_submission.md)

The recorded runs used Ollama’s `llama3.2` model with temperature `0`, top-p `1`, and a 120-token limit. Scores describe only these five examples.

## Day 03: Retrieval-Augmented Generation (RAG)

RAG gives a language model relevant information to use when answering a question. See the completed assignment in [Rag.ipynb](Day03/Rag.ipynb) or [on Kaggle](https://www.kaggle.com/code/abdulla03/sessions-3-rag).

## Requirements

- Python for the Groq examples.
- The `llm` package and Groq provider for the `llm` scripts.
- The `requests` package for the direct API script.
- A Groq API key for hosted Groq requests.
- Ollama and a downloaded model for local runs.

There is no dependency file in the repository yet; install the packages needed by the example you want to run.
