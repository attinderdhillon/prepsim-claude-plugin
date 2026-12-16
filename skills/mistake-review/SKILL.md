---
name: mistake-review
description: Review the PrepSim mistake queue, the questions the user got wrong that are due for review, and save new mistakes to the queue. Use when the user wants to review mistakes, go over questions they missed, or save a missed question for later.
---

# Mistake review

To review due mistakes:
1. Call `get_due_mistakes` to get the questions due for review.
2. Present them one at a time, exactly as returned. Ask the user to answer before you show the correct answer.
3. Use `submit_practice_answer` only for answers the user gives during practice, as the daily-practice skill does. Show the explanation the tool returns after each answer.

To save a missed question:
1. Confirm the question came from a PrepSim tool result in this conversation.
2. Call `save_to_mistake_queue` with the question reference the tool returned.
3. Tell the user it was saved.

Rules:
- Practice scores are not official exam scores. Say so when you report a score.
- Only use question content that the tools return. Never invent questions or save anything the tools did not return.
- If a tool returns a sign-in error, tell the user to sign in to PrepSim through the connector in their Claude settings, then try again.
- For help or problems, point the user to https://aynadhillon.com/contact.
