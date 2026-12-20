# AI Prompt Toolkit

A small, free collection of reusable prompt templates for working with any AI assistant. Copy a template, replace the `[brackets]`, and use it.

Works with any chat-based AI tool. No installation, no accounts, no keys.

## 1. The core structure

Most good prompts have the same five parts:

```
Role:     You are [role, e.g. a senior marketing analyst].
Task:     [What you want done, in one clear sentence].
Context:  [Background the AI needs: audience, goal, constraints].
Format:   [How the answer should look: table, bullet list, 200 words, etc.].
Quality:  [What "good" means: tone, level of detail, things to avoid].
```

## 2. Templates

### Summarize and extract
```
Summarize the text below for [audience] in [number] bullet points.
Then list any decisions, deadlines and action items separately.

Text:
[paste text]
```

### Improve my writing
```
Rewrite the text below to be clearer and more professional.
Keep my meaning and voice. Show the result first, then a short list of what you changed and why.

Text:
[paste text]
```

### Research a topic
```
Explain [topic] to someone who is [beginner / intermediate / expert].
Structure: 1) short definition, 2) how it works, 3) real examples, 4) common mistakes, 5) what to learn next.
Be honest about anything that is uncertain or debated.
```

### Plan a project
```
I want to build [idea]. My skills are [skills] and I have [time / budget].
Create a step-by-step plan with milestones, the smallest useful first version, risks, and what I should do this week.
```

### Automate a workflow
```
I repeat this task often: [describe the steps].
Suggest how to automate it with no-code or low-code tools. For each option give: tools needed, setup steps, limits, and rough effort.
```

### Review and critique
```
Act as a critical reviewer. Review the work below against these criteria: [criteria].
Give the 3 biggest problems first, then smaller issues, then what is already strong.

Work:
[paste work]
```

## 3. Habits that improve results

- Give context. The more the AI knows about your goal and audience, the better the answer.
- Ask for a specific format (table, checklist, email, outline).
- Iterate. Treat the first answer as a draft and ask for changes.
- Ask the AI to list its assumptions and to say when it is unsure.
- Always check facts, numbers and sources yourself before using them.

## License

Free to use, copy and adapt. Attribution is appreciated but not required.
