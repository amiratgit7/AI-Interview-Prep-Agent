# AI Interview Preparation Agent

An automated AI agent that turns any job description into a tailored set of interview questions, model answers, and a personalized 4-week study roadmap — delivered straight to the candidate's inbox — using Groq AI and n8n.

## How It Works

```
        Candidate fills out a web form
        (Job Title, Job Description, Experience Level, Email)
                          |
                          v
        n8n Form Trigger captures the submission
                          |
                          v
        Groq AI (Llama 3.3 70B) generates a complete prep pack
        - Interview questions (categorized + difficulty rated)
        - A strong model answer for each question
        - A 4-week study roadmap
                          |
                          v
        Code node formats the JSON into a styled HTML email
                          |
                          v
        Email node sends the prep pack to the candidate
```

## Tech Stack

| Tool | Purpose |
|------|---------|
| n8n | Workflow automation, web form hosting, and orchestration |
| Groq AI (Llama 3.3 70B) | Generates interview questions, model answers, and the study roadmap |
| Code (JavaScript) node | Parses the AI's JSON response and builds the HTML email |
| Gmail / SMTP | Delivers the formatted prep pack to the user |

## Features

- Public web form where a user pastes any job description and selects their experience level
- Generates 10–12 interview questions across Technical, Behavioral, System Design, and Role-specific categories
- Each question is tagged with a difficulty level (Easy / Medium / Hard)
- Provides a strong, specific model answer for every question
- Builds a personalized 4-week study roadmap with topics, resources, and weekly goals
- Tailors depth and difficulty to the stated experience level (internship to senior)
- Delivers everything as a clean, styled HTML email
- Runs entirely on free tiers — no paid API keys required

## Sample Output

```
AI INTERVIEW PREP PACK
Machine Learning Intern  ·  Internship / Entry level

Summary:
This role tests your grasp of core ML fundamentals, hands-on Python
experience, and your ability to communicate trade-offs clearly.

Interview Questions & Model Answers
-----------------------------------
[Technical · Medium]
Q1. Explain the bias-variance trade-off and how you'd diagnose which
    one is hurting a model.
Model answer: Bias is error from overly simple assumptions; variance is
sensitivity to training-data noise. High bias shows as poor train AND
validation scores; high variance shows as great train but poor validation
scores. I'd plot learning curves to see the gap, then add complexity for
bias, or regularize / add data for variance.

[Behavioral · Easy]
Q2. Tell me about a project where your model didn't work as expected.
Model answer: Using STAR, I briefly set the situation, then focus on how
I debugged it systematically (data leakage? bad split? wrong metric?),
the measurable result, and the lesson learned.

... (10-12 questions total)

4-Week Study Roadmap
--------------------
Week 1 - ML Fundamentals refresh
  Topics: supervised vs unsupervised, loss functions, regularization
  Resources: Andrew Ng ML course, scikit-learn docs
  Goal: Explain any core algorithm out loud in 2 minutes.

Week 2 - Hands-on coding
  Topics: pandas, NumPy, end-to-end pipeline
  Resources: Kaggle Learn, a starter competition
  Goal: Ship one clean notebook from raw data to evaluation.

... (4 weeks total)
```

## Project Structure

```
AI-Interview-Prep-Agent/
├── README.md                  Project overview (this file)
├── SETUP_GUIDE.md             Full step-by-step build & deployment guide
├── ai-prompt.md               The exact AI prompt, with customization notes
├── email-template.html        Static preview of the emailed prep pack
├── local-test.html            Browser tool to preview the AI output
├── workflow/
│   └── interview-prep-agent.workflow.json   The importable n8n workflow
└── Screenshots/               Workflow canvas and sample email images
```

## Requirements

- An n8n instance (self-hosted free via Docker, or n8n Cloud)
- A free Groq API key (https://console.groq.com/keys — no credit card)
- A Gmail account for delivery (via Gmail OAuth or an SMTP App Password)

## Skills Demonstrated

- Designing and building a multi-step AI agent workflow in n8n
- Prompt engineering for structured, schema-constrained JSON output
- Integrating a Large Language Model (Groq / Llama 3.3) via REST API
- Parsing AI responses and generating styled HTML programmatically (JavaScript)
- Automated email delivery with SMTP / OAuth
- End-to-end automation: form input to AI processing to formatted delivery

## Author

Amir ([@amiratgit7](https://github.com/amiratgit7))
