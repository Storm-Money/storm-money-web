# Contributing to Storm Money

Thanks for helping. Storm Money spans three repositories: [contract](https://github.com/Storm-Money/storm-economy-contract), [backend](https://github.com/Storm-Money/storm-money-backend) and [web](https://github.com/Storm-Money/storm-money-web). The [README](README.md) explains how they fit together. Read it first.

## Picking an issue

- Comment on the issue before you start, so two people don't work on the same thing. A maintainer will assign it to you.
- Issues labelled `good first issue` need no knowledge of the other repositories.
- Every issue should say what's wrong, give evidence, set out scope, list "done when" checks, and say what's out of scope. If one doesn't, ask in the issue before you write code.
- Want something that has no issue yet? Open one first and wait for a maintainer to agree to it.

## Making a change

1. Fork the repository, and branch from `main`.
2. Keep each pull request to one issue, and put `Closes #<number>` in its description.
3. Run the checks below before you push.
4. In the PR description, say how you verified the change, and paste output or screenshots. "It compiles" is not verification.

## Checks

There is no build step. Serve the folder with `python3 -m http.server 8743`, then on testnet:

- create an identity, get it funded, join, and play at least one round;
- check that the browser console shows no errors;
- for layout changes, attach screenshots at 390 px and 1280 px width.

Keep it free of dependencies: plain HTML, CSS and one ES module, with the Stellar SDK loaded from the CDN.

## Changes that touch more than one repository

The contract ID connects all three repositories. If your change needs a new contract deployment, a new event, or a new API field, say so in the issue. Link the matching issues in the other repositories, and follow the cut-over order in [storm-economy-contract#14](https://github.com/Storm-Money/storm-economy-contract/issues/14).

## Security

Don't open public issues for vulnerabilities. Use GitHub's private vulnerability reporting: the repository's **Security** tab, then **Report a vulnerability**. Never commit secret keys, including testnet keys or `.env` files.

## Licence

By contributing, you agree that your contributions are licensed under the repository's [Apache-2.0 licence](LICENSE).
