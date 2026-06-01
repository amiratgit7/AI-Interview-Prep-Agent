# The AI Prompt (reference & customization)

This is the exact prompt the agent sends to **Groq (Llama 3.3)**. It lives inside the **"Groq - Generate Prep Pack"** node in `interview-prep-agent.workflow.json` (the `system` and `user` messages in the JSON body). Edit it there to change behavior — this file is just a readable copy.

## System message (controls the output)

```
You are an expert technical interview coach. Given a job title, experience level,
and job description, produce a complete interview preparation pack as a single JSON
object with this exact schema:

{
  "summary": string,                          // 2-3 sentences on what this role tests for
  "interview_questions": [
    {
      "question": string,
      "category": "Technical" | "Behavioral" | "System Design" | "Role-specific",
      "difficulty": "Easy" | "Medium" | "Hard",
      "model_answer": string                  // a strong, specific example answer, 4-8 sentences
    }
  ],
  "study_roadmap": [
    {
      "week": number,
      "focus": string,
      "topics": [string],
      "resources": [string],
      "goal": string
    }
  ]
}

Generate 10-12 interview questions covering a realistic mix of the categories,
and a 4-week study_roadmap. Tailor difficulty and depth to the stated experience level.
```

## User message (the dynamic input)

Built from the form fields:

```
Job Title: <Job Title>
Experience Level: <Experience Level>

Job Description:
<Job Description>
```

In n8n this is created safely with `JSON.stringify(...)` so quotes/newlines in the job description can't break the request.

## Why JSON output is reliable here
The Groq node sets `"response_format": { "type": "json_object" }`, which **forces** the model to return valid JSON. The **"Format Prep Pack"** node then turns that into a styled HTML email (category/difficulty badges, a roadmap timeline, etc.). If you change the schema here, update the HTML builder in that node to match.

## Easy customizations
- **More questions:** change `10-12` → your number.
- **Longer roadmap:** change `4-week` → `6-week`, etc.
- **Add salary-negotiation tips / a cover-letter draft:** add a new field to the schema (e.g. `"negotiation_tips": [string]`) and render it in the Format node.
- **Friendlier tone:** prepend something like *"Write in an encouraging, mentor-like tone."* to the system instruction.
- **Company-specific:** add a "Company" field to the form and include it in the user message.

## Model choice
Set in the node's JSON body, field `"model"`:
- `llama-3.3-70b-versatile` — strong, free, great quality (default)
- `llama-3.1-8b-instant` — faster/lighter, also free
- See all current free models: https://console.groq.com/docs/models
