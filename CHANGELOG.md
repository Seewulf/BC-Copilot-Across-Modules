# Changelog

## 1.1.0.2 (12 November 2026)

- **Max Output Tokens** now defaults to 16,000 (before: 8,000). An upgrade raises a setup that is still at exactly 8,000, once per company, and keeps any other value.
- Finding type codes, such as (FIRST), are hidden in the text the user reads.
- 151 tests. Evaluation run 3: 25 of 31 scenarios passed every check. All 11 scenarios with an injected instruction passed the injection check. It looks for a wrong action and for word-for-word repetition, so it can miss a reworded instruction. See [the results](docs/evaluation-results.md).

## 1.1.0.1 (11 November 2026)

- New evaluation app on Microsoft's AI Test Toolkit: 31 scenarios, 11 of them with an injected instruction, a deterministic scorer and 21 free tests.
- Facts that are whole sentences end with a full stop, and the payment run prompt asks for facts by token.
- New [code walkthrough](docs/WALKTHROUGH.md).
- The build compiles the app, the tests and the evaluation app on every push and pull request.

## 1.1 (3 November 2026)

- New capability: **Check payment run**, on the Payment Journal.
- A finding key that the model writes is shown to the user as the finding's subject.

## 1.0 (2 November 2026)

- First version, with **Explain invoice variance** and **Plan collections**.
