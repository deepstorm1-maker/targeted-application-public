# AI wrote the code. What did you actually contribute?

[Русский](README.ru.md) · [First run](docs/FIRST-RUN.md) · [Feedback](https://github.com/deepstorm1-maker/targeted-application-public/issues/1) · [MIT](LICENSE)

**Targeted Application** is a Codex skill for explaining your contribution to a project. It checks claims against evidence, compares your experience with a job description and helps you decide whether to apply.

## A fictional résumé line, before and after

> **Before** — “I built and launched a booking service that prevents double bookings.”
>
> **After** — “I defined the acceptance criteria for two people trying to book the last seat at once.”

The meeting notes credit you with the rule. An AI agent wrote the code. One local test passed. The log does not say who ran it, whether the client signed off or whether the service launched.

## Would you apply?

An analyst role calls for writing acceptance criteria. You may describe your contribution and the other terms fit. **Open a condition below** to see how the advice changes. No installation needed.

<details>
<summary>The employer wants a short example</summary>

**SEND · Prepare a draft.** “I defined the acceptance criteria for two simultaneous requests for the last seat. One person should receive a confirmation and the other should see ‘Sold out.’ An AI agent wrote the code.”

</details>

<details>
<summary>The first email must include a previous work sample</summary>

**REVISE · Check the sample first.** Find the excerpt with your criterion and confirm you may share it with this employer. Hold off on writing until both conditions are met.

</details>

<details>
<summary>You already sent this example and have nothing new to add</summary>

**DO NOT SEND · Skip the repeat.** The employer has the same example and the agreed reply date has yet to pass. Reassess if a new question arrives or the agreed reply date passes.

</details>

These examples are prewritten. SEND is advice only. Approve the exact message, recipient, channel and attachments separately before any external action.

## Try it yourself

- **Without an account** — Download the [offline demo](demo/TA-first-run.html) with **Download raw file**. Open it in your browser, select **EN** if needed, and try the résumé exercise.
- **With Codex** — [Verify the release and install one file](docs/FIRST-RUN.md). Choose `$targeted-application-public` in a new project chat and try the [fictional prompt](docs/FIRST-RUN.md#first-prompt).
- [Where did you pause?](https://github.com/deepstorm1-maker/targeted-application-public/issues/1) A sentence is enough. Keep personal information and work documents private.

## Use your own example

<details>
<summary>Try your own bullet, without a job listing</summary>

Use only information you have permission to share with your agent. Remove names, client details and confidential data. Do not post a résumé or chat log in an issue.

```text
$targeted-application-public
I'm the candidate. This is a private review. Use only the facts below. Do not open files or links, send anything or fill in forms.
Current bullet: [remove identifiers]
My part: [one decision or action and its source]
Other contributors: [what people and AI agents did]
Evidence: [what was tested, by whom, any client sign-off]
Flag unsupported words. Suggest one accurate bullet and a short answer about my contribution. Separately, tell me what remains unknown.
```

</details>

<details>
<summary>Decide whether a paid project is worth pursuing</summary>

```text
$targeted-application-public
I am the candidate. Use only these anonymized details. Do not send anything, open links or fill in forms.
Role and required evidence: [what the client needs]
My contribution and permission to share it: [facts and sources]
Time before payment: [application effort, trial scope, paid or unpaid, due date]
Acceptance and payment: [who accepts the work, criteria, amount, payment trigger and date]
Contact history: [what was already sent, what changed, reply date]
Recommend SEND, REVISE or DO NOT SEND. Identify the most important missing fact, who can confirm it and what to do next. Keep estimates separate from agreed terms.
```

</details>

You can also prepare a recruiter reply, an interview answer, a project proposal or a follow-up. Specify the audience, contact history, job requirements and sources you may use. The skill provides instructions and cannot enforce permissions.

## Evidence and limits

**Public Edition v0.1.2 is a pre-release.** Earlier tests covered 12 fictional cases and two variants of one vacancy. Check who approved the work, what you can do and what you have agreed to do. The tests did not measure hiring outcomes.

The last-seat exercise was written for this project and adapted with OpenAI Codex. The vacancy, meeting notes and test log are fictional. The examples contain no applicant records, client documents or transcripts of model tests.

[Skill instructions](SKILL.md) · [Release files](https://github.com/deepstorm1-maker/targeted-application-public/releases/tag/v0.1.2) · [Tree checksums](SHA256SUMS.txt) · [Report a bug with fictional data](https://github.com/deepstorm1-maker/targeted-application-public/issues/new)

Further reading in Russian includes [usage](docs/USAGE.md), [evidence](docs/EVIDENCE_AND_LIMITATIONS.md), [examples](examples/first-contact.md), [test notes](tests/README.md), [cases](tests/PUBLIC_REGRESSION_MATRIX.md), [changelog](CHANGELOG.md), [release checklist](RELEASE_CHECKLIST.md) and [origins of v0.1.2](PROVENANCE.md).
