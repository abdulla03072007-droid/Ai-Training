# AI Training

Small, practical exercises for learning how to work with AI and large language models. Each day folder contains examples, notes, or assignment work.

## What’s inside

| Folder | Topic | Start here |
|---|---|---|
| [Day01](Day01/) | Prompting hosted models with Groq and running local models with Ollama | [Groq examples](Day01/groq/) · [Ollama setup guide](Day01/ollama/ollama_windows_powershell_guide.md) |
| [Day02](Day02/) | Classifying support tickets with zero-shot, few-shot, and JSON prompts | [Assignment files](#day-02-assignment) |
| [Day03](Day03/) | RAG: chunking, retrieval, and grounded answers | [Local notebook](Day03/Rag.ipynb) · [Kaggle notebook](https://www.kaggle.com/code/abdulla03/sessions-3-rag) |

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

 Retrieval-Augmented Generation (RAG) is a way to help an AI answer questions by first finding useful information, then using it to write an answer. It is like looking up a rule in a guide before replying.

The notebook shows how RAG can help answer customer support questions using company policies:

- It prepares AcmeCloud policy text so related rules and conditions stay together.
- It searches the policies for information related to a customer's question, using both word matching and MiniLM.
- It gives the matching policy text to Qwen, which writes an answer and cites the policy it used.
- It changes how many policy sections are provided and compares the answers.

Open the [notebook in this folder](Day03/Rag.ipynb) or [view it on Kaggle](https://www.kaggle.com/code/abdulla03/sessions-3-rag). The notebook uses Qwen and MiniLM models, which may need to download when it runs.

## Requirements

- Python for the Groq examples.
- The `llm` package and Groq provider for the `llm` scripts.
- The `requests` package for the direct API script.
- A Groq API key for hosted Groq requests.
- Ollama and a downloaded model for local runs.

There is no dependency file in the repository yet; install the packages needed by the example you want to run.
