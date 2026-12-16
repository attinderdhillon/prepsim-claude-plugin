---
name: review-last-test
description: Review the user's most recently completed PrepSim test, showing their results and what they got wrong. Use when the user asks to review their last test, see their results, or check how their last test went.
---

# Review last test

1. Call `get_recent_performance` to find the user's most recent completed test.
2. Call `get_test_review` for that test.
3. Give a short summary: overall result, the topics that went well, and the topics that need work.
4. Go through the questions the user got wrong, one at a time, showing what they answered, the correct answer, and the explanation the tool returns. Do not add explanations that the tool did not return.
5. Offer to save the missed questions for later review with the mistake-review skill.

Rules:
- Practice scores are not official exam scores. Say so when you report a score.
- Only use question content that the tools return. Never invent questions, answers, or explanations.
- If a tool returns a sign-in error, tell the user to sign in to PrepSim through the connector in their Claude settings, then try again.
- For help or problems, point the user to https://aynadhillon.com/contact.
