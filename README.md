# Multi-Agents — Sequential Chat

AutoGen sequential chats: one conversation finishes, then the next conversation starts with the previous result.

This repo has two mini-projects.

## 1. Simple project — stand-up comedy

Folder: `1.SimpleProject-Sequential`

Agents take turns in a multi-agent conversation and produce stand-up comedy bits.

| Notebook | Model |
|---|---|
| `1_Openai_MultiAgent_Conversation_StandUp_Comedy.ipynb` | OpenAI |
| `2_Gemini_MultiAgent_Conversation_StandUp_Comedy.ipynb` | Google Gemini |
| `3_lLama_MultiAgent_Conversation_StandUp_Comedy.ipynb` | Local Ollama |

`utils.py` returns a dummy key string. Replace `"put your api key"` with your real key only on your machine, or load it from `.env`.

## 2. Customer onboarding

Folder: `2.Customer-Onboarding-Sequential`

A sequential onboarding flow: gather customer details, then continue into later steps such as preference collection and optional Google Sheets export.

| Notebook | Model |
|---|---|
| `1_Openai_Customer_Onboarding_Sequential.ipynb` | OpenAI |
| `2_Gemini_Customer_Onboarding_Sequential.ipynb` | Google Gemini |
| `3_Ollama_Customer_Onboarding_Sequential.ipynb` | Local Ollama |

Google Sheets cells expect a local service-account JSON file. Keep that file on your machine only. Do not commit it.

## Setup

```bash
pip install pyautogen python-dotenv pandas gspread oauth2client
pip install "ag2[gemini]"
pip install "pyautogen[ollama]" ollama
```

Create a `.env` file in the subfolder you are running:

```env
OPENAI_KEY=put your api key
GEMINI_KEY=put your api key
GOOGLE_APPLICATION_CREDENTIALS=add your service account json path
```

In each notebook, put `"put your api key"` in `llm_config` until you load a real key locally.

## Run

1. Open one subfolder.
2. Open the notebook for OpenAI, Gemini, or Ollama.
3. Run the cells from top to bottom.

Do not print API keys in notebook cells.

## Related Week 17 repos

- [Code Executor](https://github.com/SheikGH/HopeAI_W17_AI_Agents_1.TwoAgents_CodeExecutor)
- [Retrieval Chat RAG](https://github.com/SheikGH/HopeAI_W17_AI_Agents_2.TwoAgents_RetrivalChat_RAG)
- [Nested Chat](https://github.com/SheikGH/HopeAI_W17_AI_Agents_4.MultiAgents_NestedChat)
