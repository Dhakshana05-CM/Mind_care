# MindCare – AI Mental Health Support Chatbot

A Flask web app that offers empathetic emotional support using the Mistral
AI API, with user authentication and saved chat history via Supabase.
Deployed on Render.

## Features
- Sign up / sign in with Supabase Auth
- Context-aware chat powered by Mistral (last 20 messages as memory)
- Crisis keyword detection with instant helpline resources
- Multiple conversations per user, stored in Supabase with Row Level Security
- Relaxation and wellbeing recommendations (videos, yoga, motivation)

## Tech Stack
Python, Flask, Gunicorn, Mistral AI API, Supabase (Auth + PostgreSQL), Render

## Setup
1. Clone the repo and create a virtual environment
2. `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and fill in your keys
4. Run `supabase_schema.sql` in the Supabase SQL Editor
5. `python app.py` and open http://localhost:5000

## Deployment
See [DEPLOY_RENDER.md](DEPLOY_RENDER.md).

## Team
Team project.
Dhakshana C M · [LinkedIn](https://www.linkedin.com/in/dhakshana-c-m)
