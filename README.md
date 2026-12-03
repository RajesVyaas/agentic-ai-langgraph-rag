# Agentic AI: LangGraph + RAG Advisor (synthetic demo)
A multi-agent-style workflow where an assistant recommends machine parameters to a human operator, grounded in SOP documents (RAG) and checked by a deterministic safety guardrail.

```
read_sensors -> retrieve_sops -> recommend -> validate --approved--> END
                                                   \--escalate--> human
```

- `advisor/core.py` — dependency-free logic: retrieval, recommendation rules, safety validation
- `advisor/graph.py` — LangGraph workflow with a conditional escalation edge
- `tests/` — unit tests for the logic

## Design points
- **Human in the loop:** recommendations are advisory; out-of-bounds cases escalate.
- **Guardrails outside the LLM:** validation is deterministic code, not a prompt.
- **Pluggable LLM:** replace `recommend` with an LLM call; keep retrieval and validation.
- **Evaluate:** keep a golden set of scenarios and run it on every prompt/model change.

## Run
```
python -m unittest discover -s tests
pip install -r requirements.txt && python -m advisor.graph
```
**Skills:** LLMs, Agentic AI, LangGraph, RAG, Prompt Engineering, GenAI, Python. All data and SOPs are synthetic; no client or employer data.
