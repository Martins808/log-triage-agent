# Log Triage Agent

A small AI agent that labels log lines SAFE or SUSPICIOUS, traced with Sentry. It uses fake test data and is a learning project, not a production security tool.

## Run it (Windows PowerShell)

```
python -m pip install -U sentry-sdk google-genai
$env:SENTRY_DSN="your_dsn"
$env:GEMINI_API_KEY="your_key"
python triage_agent.py
```

## Write-up

[Can a Log Line Trick My AI Agent?](https://dev.to/martins808/can-a-log-line-trick-my-ai-agent-tracing-it-with-sentry-504f)
