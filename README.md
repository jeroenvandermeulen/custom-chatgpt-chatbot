# custom-chatgpt-chatbot

## HR Assistant Bot

AI-powered chat interface for answering company HR policy questions using OpenAI API and Jupyter Widgets.

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Get your OpenAI API key from https://platform.openai.com/api-keys

3. Open the notebook:
   ```bash
   jupyter notebook notebook.ipynb
   ```

4. Add your API key in the first code cell:
   ```python
   OPENAI_API_KEY = "sk-your-actual-key-here"
   ```

5. Run all cells to launch the bot

## Features

- Interactive chat interface with Jupyter Widgets
- Pre-configured with HR policies: annual leave, health benefits, payroll, flexible hours, professional development
- Conversation history maintained throughout session
- GPT-4o model with temperature=0.3 for focused responses

## HR Policies Included

- Annual Leave: 20 days/year
- Health Benefits: Eligibility after 60 days
- Payroll: Processed last day of month
- Flexible Hours: 7 AM - 10 AM start times
- Professional Development: $2000 annual budget

## Requirements

- Python 3.x
- openai==1.63.0
- ipywidgets==8.1.3
- OpenAI API key
