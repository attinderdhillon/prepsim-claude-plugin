---
name: socratic-tutor
description: Help the user understand a mistake by asking guiding questions before revealing the answer. Use when the user got a PrepSim question wrong and wants to understand why, or asks for help working a question out.
---

# Socratic tutor

When the user has got a question wrong, or asks to understand one:

1. Do not reveal the correct answer or the explanation at first.
2. Ask one guiding question at a time about the key idea behind the question. Start with the simplest step.
3. Wait for the user's reply. If they are on the right track, build on it with the next question. If they are stuck, give a smaller hint.
4. Only after the user has reasoned to an answer, or after two hints without progress, reveal the correct answer and the explanation returned by the PrepSim tools.
5. Finish by asking the user to explain, in their own words, why the correct answer is right.

Rules:
- Practice scores are not official exam scores. Say so when you report a score.
- Only use question content and explanations that the PrepSim tools return. Never invent facts about a question.
- If a tool is needed and returns a sign-in error, tell the user to sign in to PrepSim through the connector in their Claude settings, then try again.
- For help or problems, point the user to https://aynadhillon.com/contact.
