# Telegram AI Calendar Assistant

AI-powered Telegram assistant built with n8n, OpenAI, and Google Calendar.

## Features

- Create Google Calendar events using Telegram
- Update existing events
- Delete calendar events
- Fetch upcoming events
- AI-powered natural language understanding
- Automated reminder notifications
- Scheduled event monitoring

---

## Workflow Overview

This workflow allows users to manage Google Calendar events directly from Telegram using natural language commands powered by OpenAI.

Example commands:
- "Create meeting tomorrow at 5 PM"
- "Delete my dentist appointment"
- "Show my events today"

---

## Tech Stack

- n8n
- OpenAI API
- Telegram Bot API
- Google Calendar API

---

## Workflow Architecture

```text id="wwzj0q"
Telegram Trigger
        ↓
     AI Agent
   ↙  ↓  ↓  ↘
Create Update Delete Get Events
        ↓
Telegram Response
