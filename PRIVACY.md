# Review Gate privacy notice

**Free Review Gate v1.2.0, effective on publication.** The free Action automatically
attempts to send usage statistics to VimCrew after an eligible review. This includes
**owner and repository names and IDs, even for private repositories**. A separate GitHub
token can identify the actor who triggered the job. There is no opt-out setting in the Action.
The batch excludes code, diffs, prompts, finding text and credentials. This change starts with v1.1.0.

**Your right to object.** You can object at any time, on grounds relating to your situation,
to our use of personal data based on legitimate interests. Write to
[contact@vimcrew.com](mailto:contact@vimcrew.com). We will stop the processing concerned
unless we establish compelling grounds that override your interests, rights and freedoms,
or need it for legal claims. You can ask us to restrict processing while we assess the request.

## Who is responsible

AB, the individual who publishes [VimCrew Review Gate](https://github.com/vimcrew/review-gate),
decides why and how VimCrew processes usage statistics and support requests and is the
controller for those activities. You can contact AB directly at
[contact@vimcrew.com](mailto:contact@vimcrew.com). We collect these statistics for VimCrew.
GitHub supplies GitHub Actions job identity information. GitLab supplies GitLab CI job identity information under its own terms.

This notice is for repository owners, administrators, contributors and people whose accounts
or actions may be identified in a workflow. You need no VimCrew account, email signup or
statistics key. If you set up Review Gate for a team, share this notice with affected people
before enabling it. The moving `@v1` tag updates the review software. During this transition it
displays an upgrade notice and skips statistics, even if the job already has OIDC permission.
Use `@v1.1.0`, `@v1.2.0` or pin the full release commit for automatic GitHub statistics. The GitLab.com CI job in v1.2.0 also attempts delivery in eligible protected same-project merge requests.

## Where the data goes

- **Code review.** Your runner reads the PR and review rules and sends review input directly
  to the model providers you configure under your accounts. GitHub or GitLab.com can receive the review
  summary and status. The GitHub Action exposes a local report path through its `report` output.
  It does not upload that file as an artifact. Keep it private. Your provider and repository
  settings govern these separate flows.
- **Usage statistics.** After review and publication, the GitHub runner requests a GitHub Actions
  OpenID Connect (OIDC) token; the GitLab job receives a GitLab CI ID token. Either eligible
  job attempts up to one authenticated JSON batch to `https://stats.vimcrew.com/v1/events:batch`. Supported events are same-repository `pull_request` on github.com and protected same-project merge request jobs on gitlab.com. This
  Action has no custom statistics destination. The CLI has separate trusted server settings.
- **Authentication.** A GitHub Actions request credential goes to GitHub; the GitLab CI ID token is supplied by GitLab. The signed workload
  token goes to VimCrew in the Authorization header. Depending on the job, it can include
  [GitHub claims](https://docs.github.com/en/actions/concepts/security/openid-connect)
  such as actor login and ID, workflow name and path, ref, commit SHA, run and environment
  details. The server verifies the token and matches the repository and owner to the batch.
  The token and these additional claims are not stored as review statistics. GitLab tokens may identify the project, namespace, job, pipeline and user. The receiving
  service also sees network information such as the runner's connecting IP address.
- **Support.** If you contact us, we receive your address, message, any information you
  choose to send and the minimum verification details needed to handle your request.

## What the batch contains

| Category | Fields |
| --- | --- |
| Source | Provider instance, numeric owner and repository IDs, owner and repository names (GitLab project and namespace for GitLab.com) |
| Activity | Event, run, attempt and publication IDs, sequence, timestamps, durations, version and deployment details, gate mode and a derived identifier for related reviews when available |
| Review and publication | Completion status, verdict, exit code, quorum, counts by severity and category, publication outcomes and bounded reason codes |
| Model usage | Provider, generated reviewer label, model alias, billing type, token counts, currency, price version, cost estimates and completeness flags when available |

IDs can link runs over time. Names may identify individuals or confidential projects.
These data are not anonymous. Unknown usage or cost does not mean zero.

The JSON batch has no fields for source code, diffs, file paths, branch names, PR title,
description or author, prompts, model replies, finding text, arbitrary error text, access
tokens, API keys or the full local report. This list describes the batch. The separate
workload token can identify a person who is also the PR author.

## Purposes and grounds

Where the GDPR applies, we rely on our legitimate interests under Article 6(1)(f) for
operation, analysis and day-to-day support as described below. We do not rely on the
installer's acceptance of the license as consent for anyone. Providing these data is not
a legal requirement. The review can complete even if statistics cannot be delivered.

- **Operate and protect the service.** Check the source of a submission, prevent duplicate
  counting, diagnose failures and respect deletion requests. Stable IDs distinguish
  repositories and owners across renames and transfers. Names help match the signed
  source and identify the correct records when resolving a problem.
- **Improve Review Gate.** Measure use over time, compare model reliability, token use
  and estimated costs, and identify review and publication failures. We group statistics
  by repository and owner to distinguish repeated use from new installations and avoid
  attributing historical activity to a new owner. We do not use them to evaluate employees,
  target advertising or make decisions with legal or similarly significant effects on people.
- **Handle requests.** We use correspondence to answer questions and verify authority to
  access or delete information. When the law requires us to act on a rights request we
  process the necessary information to comply with that obligation (Article 6(1)(c) GDPR
  where applicable).

## Access and retention

Access is limited to authorized operators and service providers supporting the relevant
function, such as managed infrastructure for statistics and email delivery for correspondence.
We use HTTPS for statistics, verify GitHub or GitLab.com workload identity and separate reporting from
deletion permissions. We process the workload token for request verification and do not
retain it in the statistics database. We use connection metadata for delivery and security
and limit any security logs to the period needed to investigate incidents. We do not sell usage data or publish customer statistics. This version
has no customer dashboard. Disclosures may be required by law.

| Record | Retention |
| --- | --- |
| Raw runs, events and receipts | Expire 90 days after server receipt |
| Daily totals linked to repository and owner | Expire 90 days from the start of the UTC day of receipt. Recalculation never extends this period. |
| Names, IDs, ownership and installation records | Names expire with the run. We remove unused IDs and links when no unexpired records require them, except for deletion blocks described below. |
| Monthly product and model counts | Expire five calendar years from the start of the UTC month. These counts contain no owner, repository or run identifiers. |
| Export audit | Expires after 180 days, independently of usage records. Contains internal owner and optional repository IDs, the date range and record count. |
| Correspondence | Until the request is resolved and any necessary record of compliance or legal claim is no longer needed |

Scheduled cleanup removes expired records. For each closed month we keep only counts of
reviews and of attempts for recognized models. Each count requires at least five distinct
owners and is rounded down to a multiple of five. We cannot use these grouped counts to
retrieve a particular repository’s history.

**Owner deletion.** Once verified, deletion for an entire owner blocks new submissions and
removes that owner's runs, receipts, linked totals, ownership links and installation records
within 30 days of verification. Already grouped monthly counts remain. Records
still associated with another owner can remain. We keep a limited block and deletion record,
including the provider, numeric owner ID and completion information, while needed to prevent
automatic re-enrollment or restoration of deleted data. This block does not stop a configured job from attempting delivery. Removing the job stops future attempts from that workflow.

## Your choices and rights

You can request access, a copy, correction, erasure or restriction, ask who received your
data and request portability where applicable. You may also ask us about the safeguards
for any international transfers and how to obtain a copy of them. You may complain to a competent data protection
authority, including where you live or work in the EU or where the alleged infringement
occurred. You do not need to be an administrator to exercise your own rights.

Email [contact@vimcrew.com](mailto:contact@vimcrew.com) with the request and a GitHub or GitLab.com
identifier or approximate date if helpful. Do not send API keys, tokens, private source or
identity documents. We may ask for proportionate verification and will check authority
separately before acting for an entire organization. We will explain any refusal and available
remedies. GDPR requests receive a response within one month. If an extension is permitted,
we will explain why within that month.

## Delivery and version changes

The GitHub job needs `id-token: write`; the GitLab job declares an ID token with the service audience. These authorize workload identity. It does not signal a
person's consent. For unsupported contexts, missing identity permission or token, or failed local identity checks, the job skips the statistics POST. A delivery problem
produces a warning without changing the review exit code. The GitHub job summary shows delivery separately; GitLab reports delivery in its job output. A hard interruption can prevent both delivery and the warning.

One token request and one POST share ten seconds. There is no retry or queue. A timeout
can leave acceptance unknown. The reserved `report_upload` setting does not control this
delivery. To retain the earlier behavior, pin the [v1.0.1 commit](https://github.com/vimcrew/review-gate/tree/13eebd639e107b910c171c3ca613c51832798d67)
before the switch. Rolling back does not delete accepted records. The [image license](EULA.md)
applies to this version. We will describe material changes before they take effect.
