# AI onboarding flows

Onboarding patterns for apps that have an AI feature at their core, and the prompt I give an AI coding agent to build each one. The goal of onboarding is the first useful result, not a tour.

By Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app), a desktop app for building apps with the AI subscription you already pay for.

## The principles

1. **Show the result before the setup.** Let people try one thing before asking them to connect accounts.
2. **One step per screen** on phones. Two at most on desktop.
3. **Pre-fill the first prompt.** An empty text box is the hardest screen in an AI app.
4. **Say what the AI can't do** up front. It saves a bad first impression.
5. **Make skipping safe.** Every step after sign-up should be skippable and findable later.

## Patterns

| Pattern | When it fits | File |
|---|---|---|
| Starter prompts | Chat-style products | [`patterns/starter-prompts.md`](patterns/starter-prompts.md) |
| Connect-later | Apps that need an API key or account | [`patterns/connect-later.md`](patterns/connect-later.md) |
| Sample project | Builders and editors | [`patterns/sample-project.md`](patterns/sample-project.md) |

## Measure it

Track one number: the share of new users who get their first useful result within ten minutes. Everything in onboarding should move that number.

## License

MIT
