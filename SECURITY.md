# Security policy

## Supported version

Only the latest version on `main` is maintained.

## Report a problem privately

Please do not open a public issue for a security problem. Open the **Security** tab of this repository and choose **Report a vulnerability**. If that button is not there, open an issue that says only that you have a security report, without any details, and I will arrange a private way to send it. This is a one-person project, so a reply can take a few days.

Never include real customer, vendor or bank data in a report. Use the demo data in the test app instead.

## What counts as a security problem

- The API key is stored, shown, logged or sent anywhere it should not be.
- Bank details or an email address from a vendor or customer card end up in a request to the AI provider.
- Injected text makes the app use an action outside the allowed list, or change a record before a person chooses **Keep it**.
- Someone can read or change runs, findings or the setup without the right permission set.

An explanation that is simply wrong is not a security problem. Please open a normal issue for it, with made-up data.
