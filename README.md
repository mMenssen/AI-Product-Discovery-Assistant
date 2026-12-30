# DiscoveryOne: AI Product Discovery and Planning Assistant

The [Jupyter notebook](Studio.ipynb) turns the supplied Technology Consulting brief into one product concept, a reviewed plan and a framework recommendation. Read the [project report](PROJECT_REPORT.md) for results and limitations or open the [screenshots](screenshots/) for evidence from each stage.

## Setup

Tested in a Linux lab with Python 3.12.3, VS Code and its Python and Jupyter extensions. Open the repository folder in VS Code. From its terminal run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
```

Open `Studio.ipynb` from VS Code Explorer. Choose **Select Kernel > Python Environments > .venv**. Use an Azure OpenAI deployment that supports tool calling.

## Azure configuration

The first cell prompts privately for missing settings. Paste each value without quotes. The notebook also reads environment variables or a local `.env` file. Keep real settings out of the repository and screenshots.

| Variable | Value to supply |
|---|---|
| `AZURE_OPENAI_ENDPOINT` | Full lab gateway chat completions URL, including the deployment path and `/chat/completions`. The notebook extracts the deployment base URL. |
| `AZURE_OPENAI_API_VERSION` | API version supplied by the lab |
| `AZURE_OPENAI_DEPLOYMENT` | Deployment name matching the URL |
| `AZURE_OPENAI_API_KEY` | Azure API key supplied by the lab |

## Run the notebook

Run the cells from top to bottom in one kernel. Keep the original brief unchanged. Each stage uses the previous stage's results. Azure calls consume quota and generated answers may vary.

1. **LangChain:** Confirm that the discovery report has two distinct personas and five distinct prioritized features.
2. **LangGraph:** Check the roadmap, feasibility assessment, review outcome and routing tests. A proposal below 80 after two revisions requires human review.
3. **Google ADK and serial review:** Confirm all five agents completed. A custom ADK adapter reuses the Azure client after LiteLLM returned HTTP 404 on the lab gateway. The two serial roles use Azure chat chains in a Microsoft-style pattern.
4. **Comparison:** Review the framework scores, best practices and recommendation. The final cell checks all four stages and writes `REPORT.md` in the working folder.

`PROJECT_REPORT.md` documents the submitted run. The notebook regenerates `REPORT.md` separately. If you repeat the workflow, verify any run-specific text in the export against the new results. The submitted run scored 88/100 on proposal review and 85.25/100 on the internal project rubric.
