---
name: weak-topic-drill
description: Run a drill on the user's weakest PrepSim topics, using questions PrepSim recommends. Use when the user wants to work on weak areas, drill their weak topics, or focus their revision.
---

# Weak topic drill

1. Call `get_recommended_drill` to get the topics and questions PrepSim recommends for this user.
2. Tell the user which topics the drill covers and why, using the reason the tool returns.
3. Present the drill questions exactly one at a time, as returned. Wait for the user's answer before going on.
4. After each answer, say whether it was correct and show the explanation the tool returns.
5. At the end, summarise which topics improved and which still need work, using only what the tools returned.

Rules:
- Practice scores are not official exam scores. Say so when you report a score.
- Only use question content that the tools return. Never invent or edit questions or answers.
- If a tool returns a sign-in error, tell the user to sign in to PrepSim through the connector in their Claude settings, then try again.
- For help or problems, point the user to https://aynadhillon.com/contact.
