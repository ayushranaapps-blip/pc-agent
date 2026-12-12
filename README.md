<div align="center">

# 🖥️ PC Agent

**Give an AI hands on your computer, with you in control.**

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

## ✨ Features
- Runs shell commands and writes files
- Asks before every action
- Logs approved actions to `agent.log`
- Works with OpenAI-compatible APIs, no dependencies

## 🚀 Quick start (Windows CMD)
```bat
set AGENT_API_KEY=your_key
set AGENT_MODEL=model_name
python agent.py
```
For other providers, also set `AGENT_API_URL`.

## ⚠️ Safety
The AI has the same access as your user account. Read each action before approving.
Command output and file contents it reads are sent to your API provider.
`python agent.py --auto` skips approval and can damage your system; use it only in a virtual machine.

## 📄 License
MIT © elcohole
