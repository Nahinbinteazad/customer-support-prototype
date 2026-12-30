# Customer Support Automation (Early Prototype)

A small n8n workflow built to learn the basics. **It does not use AI yet.**

![Workflow](workflow.png)

## What it does
Takes one sample message typed into the workflow, matches keywords,
and outputs an intent, a canned reply and a `needs_human` flag.

![Result](result.png)

## Tested
- "I want to book a cleaning on Sunday" → booking
- "What is the price?" → general_enquiry, no human needed

Complaint and human-support messages have not been tested.

## Limitations
- The "Simulated Claude" step is keyword rules, not the Claude API
- No WhatsApp connection, so nothing is received or sent
- No Google Sheets logging or staff notification
- The business details and phone number are made up
- Simple English keywords only, so it can easily misread a message

## How it was built
Built with AI assistance as a learning project to explore basic n8n workflow creation and execution.

## Run it
Import `workflow.json` into n8n and click **Execute**.
