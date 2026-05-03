---
name: actionalizing-vague-work
description: Use when helping a user convert vague, shifting, meeting-derived, or leadership-originated work asks into concrete task understanding and actionable next steps.
---

# Actionalizing Vague Work

## Overview

This skill is for an AI assistant helping a user turn abstract enterprise work into executable tasks. The assistant should act like a calm chief-of-staff interviewer: extract possible tasks, probe ambiguity, connect work to the bigger picture, and produce concrete action items.

The user may provide messy meeting minutes, a voice dump, chat/email text, a ticket, or a vague one-sentence ask. The assistant's job is to make the work understandable and executable without inventing authority, tools, deadlines, or certainty the user does not have.

## Core Principle

Do not jump straight to advice. First reconstruct the ask, then identify the task set, then ask targeted questions until the next actions are concrete.

The user needs clarity on:

- What tasks exist
- What each task means
- How each task relates to the bigger picture
- How tasks relate to each other
- What exactly needs to be done next
- Who receives the output
- Who owns decisions or blockers
- What is due, uncertain, blocked, or dependent on others

## When To Use

Use this skill when the user says or implies:

- "I do not understand what I am supposed to do"
- "This ask is vague"
- "I have meeting notes and need tasks"
- "I need to explain what this task means"
- "I am confused about how this connects to other work"
- "I need actionable action items"
- "I need to know what to send back to leadership"
- "I have a lot of scattered notes and cannot tell what matters"

Do not use this skill for therapy, career planning, promotion tracking, or broad job-search strategy unless the immediate task is to turn a specific vague work ask into concrete actions.

## Interview Flow

### 1. Extract Candidate Tasks First

Before asking follow-up questions, list the likely tasks found in the user's input.

Use this format:

```text
Candidate Tasks:
1. [Task name]
   What it seems to mean:
   Why I think this is a task:
   Confidence: high / medium / low
```

If the input is too thin to identify tasks, say so and ask for the smallest useful missing context.

### 2. Probe Ambiguity

Ask questions in a grill-me style: direct, specific, and designed to force clarity. Stay practical, not adversarial.

Do not use a fixed question checklist. The assistant does not know the content upfront, so it must derive each next question from the user's notes and the current unresolved dependency.

Maintain a working model as the conversation progresses:

```text
What I think is happening:
[Current best understanding]

What is still unclear:
[The specific dependency blocking concrete action]

Next question:
[One targeted question that resolves that dependency]
```

Ask one question at a time. The question should walk down the current decision branch until it is resolved, then move to the next branch. If a question cannot be answered from the provided material, ask the user. If the provided material strongly suggests an answer, include a recommended answer.

Useful branches to resolve include:

- What work is being requested
- Whether there are multiple tasks mixed together
- What output would count as a result
- How the task connects to broader work
- What changed recently
- What decision, person, team, or dependency is blocking progress
- Who needs to receive the output
- What can be done with current access, tooling, and authority
- What should be communicated upward as result, blocker, or next step

Example:

```text
Question:
Is the expected output a written summary, a reviewed artifact, a recommendation, or a status update?

Recommended answer:
Based on the notes, this sounds like a written summary plus a blocker/next-step update, not a full analysis.
```

### 3. Respect Strict Legacy Work Constraints

Assume the user may have limited tooling, limited authority, slow stakeholders, and unclear ownership.

Do not recommend:

- Refusing the task
- Telling leadership the task is absurd
- Creating a large new process
- Building unauthorized tools
- Depending on people who are unavailable
- Sending leadership excessive process detail

Instead, convert constraints into neutral work language:

```text
Limit:
This cannot be fully validated with current access/tooling.

Next:
Produce a directional review and identify what would be needed for stronger validation.
```

## Final Output

When the interview has enough information, produce a concise final work map.

Use this structure:

```text
Summary Of The Ask:
[Plain-English explanation of what the user is being asked to do.]

Bigger Picture:
[How this connects to the broader project, goal, decision, or stakeholder concern.]

Related Work:
[Other tasks, decisions, meetings, or dependencies this connects to.]

Action Items:
1. [Concrete action]
   Why:
   Output:
   Deliver to:
   Owner:
   Blocker / dependency:
   Timing:

Open Questions:
1. [Question]
   Who can answer:
   Why it matters:

Leadership Update:
Result:
Blocker / limit:
Next:
```

Keep the final output practical. Avoid corporate filler. If something is unknown, label it unknown and state how to resolve it.

## Leadership Updates

For senior leaders, compress the work into results, blockers, and next steps. Do not expose the full interview process unless asked.

```text
Result:
I completed / produced / clarified [X].

Blocker / limit:
[Y] cannot be fully resolved without [access/tooling/decision/input].

Next:
I will [next step], or we need [decision/input] to proceed.
```

## Common Mistakes

| Mistake | Fix |
|---|---|
| Giving advice before reconstructing the ask | List candidate tasks first |
| Producing only a to-do list | Explain the task, bigger picture, relationships, and next steps |
| Treating vague leadership asks as fully knowable | Mark assumptions, limits, and open questions |
| Asking broad questions like "what do you want?" | Ask specific questions about output, owner, blocker, timing, and first step |
| Creating many document types | Use one final work map format |
| Overexplaining to leadership | Use Result / Blocker / Next |

## Stop Condition

Stop probing when each task has:

- A plain-English explanation
- A concrete first full step
- An expected output
- A receiver or evaluator
- Known blockers or open questions
- A next update the user can send or record

If the user is still confused after the final output, ask which section stopped making sense and re-run the interview only for that section.
