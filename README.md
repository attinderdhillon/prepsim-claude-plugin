# PrepSim plugin for Claude Code

Practise exam questions and review completed tests with [PrepSim](https://aynadhillon.com) from inside Claude Code.


PrepSim's AI connections are for adult users only: you must be 18 or older and confirm your age when you connect your PrepSim account.

## What it does

- **Daily practice**: answer PrepSim questions one at a time (`/prepsim:practice`)
- **Review last test**: see your latest test results and what you got wrong (`/prepsim:review`)
- **Weak-topic drill**: work on your weakest topics (`/prepsim:drill`)
- **Mistake review**: go over questions due in your mistake queue (`/prepsim:mistakes`)
- **Socratic tutor**: work out a missed question with guiding questions before the answer is shown

The plugin connects to the PrepSim remote MCP server at `https://aynadhillon.com/api/mcp`. Sign-in is handled automatically with OAuth.

Practice scores are not official exam scores.

## Install

Add the marketplace (replace the placeholder with the public repository URL once it is published):

```
/plugin marketplace add attinderdhillon/prepsim-claude-plugin
```

Then install the plugin:

```
/plugin install prepsim@prepsim
```

## Sign in

The first time a PrepSim tool is used, Claude Code will ask you to sign in to PrepSim. If a tool reports a sign-in error, sign in through the PrepSim connector and try again.

## Support

- Help and contact: https://aynadhillon.com/contact
- Privacy: https://aynadhillon.com/privacy

## Licence

MIT. See [LICENSE](LICENSE).

## Example prompts

- "Give me 5 UGC NET Paper 1 practice questions, one at a time."
- "Review my last PrepSim test and tell me my weakest topics."
- "Give me a weak-topic drill for UGC NET Paper 1."
- "Show the mistakes due for review today and quiz me on them."
- "Save this question to my mistake queue with a note."
