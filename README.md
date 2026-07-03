# 🔥 Roast My Code

Automated AI code review bot that reviews your code on every git push.

## Tech Stack
- n8n (Automation)
- GitHub Webhooks
- Groq LLM (Llama 3.1)
- Telegram Bot API

## How it works
1. You push code to GitHub
2. Webhook triggers n8n workflow
3. GitHub API fetches code diff
4. Groq AI reviews the code
5. Telegram sends the review instantly

## Features
- Code Score (out of 100)
- Readability/Performance/Security ratings
- Strengths & Issues with WHY explanation
- Learning tips
- Roast mode 
