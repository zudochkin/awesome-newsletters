# Contribution Guidelines

Thanks for helping improve awesome-newsletters! Please make sure your pull request follows these guidelines.

## What we accept

- Newsletters and regular email digests that are active and publicly accessible.
- One newsletter per pull request. If you have several suggestions, open separate PRs.
- Not accepted: blogs, tools, repositories, or generic content sites without an email newsletter. Job boards must not require payment just to see the listings.
- Non-English newsletters are welcome — write the description in English and mention the newsletter's language.
- If you are affiliated with the newsletter, or it is paid/contains sponsorships, disclose that in the PR description.

## Before submitting

- Search the README and existing open/closed pull requests to avoid duplicates.
- Make sure the link works and opens publicly. Use the final canonical URL.
- Link to the official website or signup page over HTTPS.
- Do not use tracking or referral parameters (`utm_*`, `ref`, `via`, etc.) or URL shorteners.
- Prefer a permanent official domain over temporary/free-hosted URLs (`vercel.app`, `onrender.com`, `github.io`, ...) when one exists.

## Entry format

Use this format:

`- [Newsletter Name](https://example.com). A short description of what it covers and how often it is sent.`

Rules:

- Add the entry to the bottom of the most relevant subcategory.
- Start the description with a capital letter and end it with a full stop/period.
- Keep descriptions short, simple and descriptive. Do not use ` - ` between the link and the description.
- Descriptions must be in English.
- If the newsletter is not in English, mention the language in the description.
- You may add an archive link: `[Archive](https://example.com/archive)`.
- If you are updating an existing entry, edit it in place instead of adding a duplicate.
- If two newsletters share a name, clarify the name, e.g. `Barista by The Coder Cafe`.
- Avoid trailing whitespace and extra blank lines.

Examples:

- `- [Example Weekly](https://example.com). A weekly roundup of engineering news and articles. [Archive](https://example.com/archive).`
- Not: `- [Example Weekly](https://example.com) - weekly roundup`

## New categories

New categories are welcome if no existing one fits. Please create a `## Category Name` heading, add it to the table of contents, add the entry under it, and explain why the new category is needed in the PR description.

## Pull request title and description

- Use a useful title, e.g. `Add <Name> to <Section>` or `Update <Name> link`. Avoid titles like `Update README.md`.
- Include a link to the newsletter, why it should be included, and any affiliation or paid/sponsored details.

## Checks

Run the linter locally before submitting:

`markdownlint-cli2 README.md`

CI uses the same `.markdownlint.yaml` configuration (`MD013` and `MD041` are disabled). Fix all reported issues, including trailing spaces and multiple blank lines.

Thank you for your suggestions!
