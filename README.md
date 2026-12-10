# AI Training

Small, practical exercises for learning how to work with AI and large language models. Each day folder contains examples, notes, or assignment work.

## What’s inside

| Folder | Topic | Start here |
|---|---|---|
| [Day01](Day01/) | Prompting hosted models with Groq and running local models with Ollama | [Groq examples](Day01/groq/) · [Ollama setup guide](Day01/ollama/ollama_windows_powershell_guide.md) |
| [Day02](Day02/) | Classifying support tickets with zero-shot, few-shot, and JSON prompts | [Assignment files](#day-02-assignment) |
| [Day03](Day03/) | RAG: chunking, retrieval, and grounded answers | [Local notebook](Day03/Rag.ipynb) · [Kaggle notebook](https://www.kaggle.com/code/abdulla03/sessions-3-rag) |
| [Day04](Day04/) | Use AI tools and connect them through MCP | [Local notebook](Day04/Tool%20Calling%20%26%20MCP.ipynb) · [Kaggle notebook](https://www.kaggle.com/code/abdulla03/session-4-tool-calling-model-context-protocol) |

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

## Day 04: Tool Calling and MCP

The [Day04 notebook](Day04/Tool%20Calling%20%26%20MCP.ipynb), also available [on Kaggle](https://www.kaggle.com/code/abdulla03/session-4-tool-calling-model-context-protocol), covers:

- **Tool calling:** lets an AI ask an application to do something, such as check a refund status. The application runs the tool and returns the result.
- **MCP:** a standard way for AI applications to connect to tools, useful information (resources), and reusable prompts.
- **How they fit with RAG:** RAG finds relevant information, tools access live systems or perform actions, and MCP standardizes those connections.
- **Notebook examples:** direct tool calling, connecting an LLM through MCP, and a customer-support workflow that checks permissions and returns external system results.
- **Next challenge:** completing multi-step tasks, using earlier results to decide what to do next, and handling failures.

## Requirements

- **Day01 Groq examples:** Python, the `llm` package with its Groq provider, and a Groq API key. The direct REST example also needs `requests`.
- **Day01 Ollama guide:** Ollama installed and a model downloaded (the guide uses `llama3.2`).
- **Day03 RAG notebook:** PyTorch (`torch`), Hugging Face `transformers`, and `sentence-transformers`. The notebook downloads Qwen and MiniLM model weights when needed; Kaggle internet may be required.
- **Day04 tool calling and MCP notebook:** PyTorch, `transformers`, `jsonschema`, and the MCP Python package with CLI support (`mcp[cli]`). It also uses the notebook's local `acme_data` helper module.

Each day's examples have their own requirements. Install the packages for the notebook or script you plan to run; the repository does not yet include a shared dependency file.
