# Contributing

Thanks for taking a look. This is a one-person project, so small, focused pull requests are the easiest to review.

## Good ways to help

- Report a finding that is wrong or missing, with the situation that caused it. Use made-up data, never real vendor, customer or bank data.
- Add an evaluation scenario in `eval/resources`, especially an injected instruction that the current 11 do not cover.
- Work on an item under **Planned releases** in the [README](README.md#planned-releases). Open an issue first, so we can agree on the checks and the allowed actions.
- Improve a message, a tooltip or the documentation.

## Build

Open `BC-Copilot-Across-Modules.code-workspace` in Visual Studio Code with the AL Language extension.

Every push and pull request compiles `app`, `test` and `eval` with CodeCop, UICop and PerTenantExtensionCop. Any warning fails the build. The steps are in [.github/workflows/build.yml](.github/workflows/build.yml).

## Test

The build does not run the tests. They need a Business Central 29 sandbox.

1. Publish `app` and then `test` to a sandbox. Never use a production environment: the demo actions create and post documents.
2. Run the test codeunits. The AI provider is a mock, so they make no paid calls.
3. If you change a prompt, the engine or the scorer, publish `eval` too and run its free tests, codeunits 58307 and 58308.
4. The full evaluation calls your own AI provider, which bills you for it. How to run it is in [eval/README.md](eval/README.md#running-it).

Say in the pull request which tests you ran and what the result was.

## Rules the code keeps

- Business Central computes every figure. Each figure goes to the model with a token and its value, and the model is told to write only the token. Business Central then fills in its own value.
- Figures that the model writes itself are flagged to the user in the common formats, such as amounts, currency values and percentages.
- The model can only choose an action that `IsActionAllowed` accepts for that finding.
- `ApplyKeep` is the only place where a capability changes Business Central records, and it runs only after a person chooses **Keep it**. Nothing is posted and no email is sent.
- Text that people type goes into the request as untrusted context, never into the system prompt.
- Bank details and email addresses from vendor and customer cards are never part of a request.
- A new check comes with a test that fails without it.

## Add a capability

A capability is one codeunit behind the `EXR Capability Handler` interface. The end of [Project layout](README.md#project-layout) lists everything a new one needs. It has to be added in this repository, because the prompts and the list of actions belong to the main app.

## Licence

By contributing, you agree that your contribution is licensed under this project's [MIT licence](LICENSE).
