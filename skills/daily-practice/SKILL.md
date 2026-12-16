---
name: daily-practice
description: Run a practice session of PrepSim exam questions, one question at a time. Use when the user wants to practise, do questions, or study for an exam.
---

# Daily practice

Run a practice session using the PrepSim tools.

1. If the user has not named an exam, call `get_exam_catalog` and ask which exam they want. If useful, call `get_exam_syllabus` for the chosen exam to see its topics.
2. Call `get_practice_questions` for the chosen exam (and topic, if the user gave one).
3. Present exactly one question at a time. Show the question and its options exactly as returned. Wait for the user's answer before going on.
4. Send the user's answer with `submit_practice_answer`. Tell the user whether it was correct, and show the explanation the tool returns.
5. Ask whether they want the next question or to stop. Keep a running count of correct answers in this session.

Rules:
- Practice scores are not official exam scores. Say so when you report a score.
- Only use question content that the tools return. Never write, invent, or change a question, option, or answer.
- If a tool returns a sign-in error, tell the user to sign in to PrepSim through the connector in their Claude settings, then try again. Do not ask for passwords or tokens.
- For help or problems, point the user to https://aynadhillon.com/contact.
