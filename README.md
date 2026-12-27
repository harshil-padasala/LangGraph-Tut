# LangGraph Workflows

Hands-on notebooks for learning [LangGraph](https://langchain-ai.github.io/langgraph/), from a single-node graph to LLM workflows that branch, run in parallel and loop. The LLM examples use Google Gemini.

## Notebooks

Work through them in order; each builds on ideas from the earlier ones.

| # | Notebook | What it builds | Main concepts | Needs API key |
|---|----------|----------------|---------------|---------------|
| 1 | [Temperature Conversion](1_Temperature_Conversion_workflow.ipynb) | Convert a temperature, label the weather, give advice | State, nodes, edges, `invoke()`, `stream()` | No |
| 2 | [Simple Q&A](2_Simple_QA_LLM_Workflow.ipynb) | Answer questions with an LLM | LLM nodes, system messages, token streaming | Yes |
| 3 | [Prompt Chaining](3_Prompt_Chaining_Workflow.ipynb) | Write a blog post: outline, draft, evaluation | Chained prompts, structured output | Yes |
| 4 | [Employee Analytics](4_Employee_analytics_Workflow.ipynb) | Calculate salary, bonus and project metrics together | Fan-out / fan-in, supersteps, reducers | No |
| 5 | [Essay Evaluation](5_Essay_workflow.ipynb) | Grade an essay on three dimensions at once | Parallel LLM calls, dict reducer, scoring rubric | Yes |
| 6 | [Content Moderation](6_Content_Moderation_Workflow.ipynb) | Approve, flag or reject a social media post | Conditional edges, path maps, rules combined with an LLM | Part 3 only |
| 7 | [Review Response](7_Review_workflow.ipynb) | Reply to a customer review based on its sentiment | LLM-driven routing, issue diagnosis | Yes |
| 8 | [Iterative Post Writer](8_Iterative_Workflows.ipynb) | Generate, evaluate and improve a Facebook post until it is approved | Loops, iteration limit, history reducers | Yes |

## Diagrams

Open these at [excalidraw.com](https://excalidraw.com) or with the Excalidraw extension for VS Code.

| File | Topic |
|------|-------|
| [demo.excalidraw](demo.excalidraw) | Sequential, parallel, conditional and iterative workflows |
| [Persistence.excalidraw](Persistence.excalidraw) | Saving and restoring state with checkpointers and threads |
| [HITL.excalidraw](HITL.excalidraw) | Human-in-the-loop workflows |
| [Subgraphs.excalidraw](Subgraphs.excalidraw) | Graphs embedded inside other graphs |

## Setup

The notebooks were written with Python 3.12.

1. Create and activate a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   ```

2. Install the dependencies, plus `ipykernel` to run the notebooks:

   ```bash
   pip install -r requirements.txt ipykernel
   ```

3. For the LLM notebooks, get a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) and put it in a `.env` file in the project root:

   ```env
   GOOGLE_API_KEY=your-key-here
   ```

   Keep `.env` out of version control.

4. Open a notebook in VS Code, select the `.venv` kernel and run the cells from top to bottom.

## Notes

- The LLM notebooks use `gemini-3.5-flash-lite`. To try another model, change the `model` argument of `ChatGoogleGenerativeAI`.
- LLM output varies between runs, so your results may differ from the saved ones.
- Some notebooks draw graphs with `draw_mermaid_png()`, which calls the mermaid.ink web service by default and needs an internet connection.
