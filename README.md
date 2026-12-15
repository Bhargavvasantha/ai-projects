# AI Projects

Agentic AI applications built with Python and the OpenAI Agents SDK.

---

## 🔎 Deep Research Agent

A multi-agent research assistant: enter any topic, and it investigates the web and produces a structured, well-sourced report.

### 🔗 Live Demo
**[Try it on Hugging Face](https://huggingface.co/spaces/bhargavvasantha/deep_research)**

### How it works
1. **Planner agent** breaks the question into a set of targeted web searches (structured output)
2. **Search agents** run those searches in parallel and summarize the findings
3. **Writer agent** combines the results into a detailed markdown report
4. **Email agent** formats the report and delivers it by email

A **research manager** coordinates the pipeline and streams live progress updates to a Gradio web UI.

### Tech stack
Python · OpenAI Agents SDK · Pydantic (structured outputs) · asyncio · Gradio · Hugging Face Spaces

### Run locally
```bash
cd deep_research
pip install -r requirements.txt
# add OPENAI_API_KEY to a .env file
python app.py
```

---

## 🗺️ Roadmap
- [x] Deep Research Agent (OpenAI Agents SDK), deployed on Hugging Face
- [ ] Multi-agent workflows with CrewAI
- [ ] Stateful agent with LangGraph
- [ ] Banking/regulatory reporting assistant (CCAR, FR Y-14 data checks)
- [ ] MCP-based agent project
