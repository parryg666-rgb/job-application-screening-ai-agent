# Job Application Screening AI Agent

## Overview

This project demonstrates an AI-powered workflow built with n8n.

The workflow:

1. Receives candidate information through a webhook.
2. Processes candidate details.
3. Uses OpenAI to evaluate the applicant.
4. Generates a score and recommendation.
5. Returns the result through a webhook response.

## Technologies Used

- n8n
- OpenAI GPT-4o Mini
- JavaScript
- HTML
- CSS

## Workflow

Webhook → Extract Candidate Data → OpenAI Evaluation → Parse Result → Route by Recommendation → Response

## Files

- workflow.json
- frontend/index.html
- frontend/style.css
- frontend/script.js

## Example Input

```json
{
  "candidate_id": "123",
  "name": "John Doe",
  "email": "john@example.com",
  "role": "Frontend Developer",
  "experience_years": 3,
  "skills": "HTML,CSS,JavaScript,React",
  "summary": "Frontend developer with React experience."
}
```

## Example Output

```json
{
  "status": "received",
  "application_id": "APP-12345",
  "score": 85,
  "recommendation": "strong",
  "summary": "Strong frontend candidate."
}
```
