# Project guide for Claude

The founder does not write Python. **Delegate all Python work** (features,
bugs, reviews, architecture, tests, dependencies, "how should we build X?")
to the `python-cto` subagent defined in `.claude/agents/python-cto.md`, and
relay its plain-language status report back to the founder.

Stack: FastAPI backend for the Claude API — see `README.md`.
