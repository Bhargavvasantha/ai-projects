AI Projects

Agentic AI applications built with Python and the OpenAI Agents SDK.

🔎 Deep Research Agent

A multi-agent research assistant: enter any topic, and it investigates the web and produces a structured, well-sourced report.

How it works
Planner agent breaks the question into a set of targeted web searches (structured output)
Search agents run those searches in parallel and summarize the findings
Writer agent combines the results into a detailed markdown report
Email agent formats the report and delivers it by email

A research manager coordinates the pipeline and streams live progress updates to a Gradio web UI.

Tech stack

Python · OpenAI Agents SDK · Pydantic (structured outputs) · asyncio · Gradio · Hugging Face Spaces

Run locally
cd deep_research
pip install -r requirements.txt
# add OPENAI_API_KEY to a .env file
python app.py
Roadmap