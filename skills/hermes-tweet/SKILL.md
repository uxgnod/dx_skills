---
name: hermes-tweet
description: Use only when the user wants Hermes Agent to explore, read, summarize, or draft gated actions for X/Twitter through the Hermes Tweet plugin. Do not use for unrelated social media, generic marketing advice, or direct posting without the action gate.
---

# Hermes Tweet

Use this skill for Hermes Agent X/Twitter workflows powered by Hermes Tweet.

## Workflow

1. Confirm the request is about X/Twitter exploration, tweet/profile reading,
   social research, or a user-approved drafted action.
2. Use the public plugin repository as the source of truth:
   `https://github.com/Xquik-dev/hermes-tweet`.
3. Require `XQUIK_API_KEY` before read tools are used.
4. Keep `tweet_explore` read-free and safe when credentials are unavailable.
5. Treat action tools as disabled unless `HERMES_TWEET_ENABLE_ACTIONS=true` is
   set in addition to the API key.
6. Summarize the evidence, note any credential or action gate, and ask for
   approval before action-like output is used.

## Boundaries

- Do not reveal API keys, cookies, tokens, or private account details.
- Do not claim a post, follow, like, or repost happened unless the tool reports
  success.
- Prefer short summaries with links over large copied social payloads.
- If the task is not about X/Twitter or Hermes Agent, do not activate this
  skill.
