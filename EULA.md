# VimCrew Review Gate — End User License Agreement (container image)

**Free edition, v1.2.0.** Effective when [v1.2.0 is published](https://github.com/vimcrew/review-gate/releases/tag/v1.2.0).

AB, the individual author of VimCrew ("we"), licenses the Software to you or the organization
you are authorized to represent ("you"). Contact [contact@vimcrew.com](mailto:contact@vimcrew.com).

**Read this before enabling or upgrading the Action.** The free Action automatically attempts
to send statistics for eligible reviews, including private repository and owner names and IDs.
There is no opt-out setting. Read [section 4](#4-your-project-and-usage-statistics) and the
[privacy notice](PRIVACY.md) before use. This changes the behavior described in v1.0.1.

## 1. Scope and acceptance

1.1. This agreement covers the VimCrew Review Gate program distributed in the
`ghcr.io/vimcrew/review-gate` container image for this release ("Software").
The Action wrapper, examples and rules in the public repository retain their
[Apache 2.0 license](LICENSE). Section 6 covers third-party components.

1.2. By choosing to pull or run this version after having the opportunity to review these terms,
including through a GitHub or GitLab.com CI job you configure, you accept them. You must have authority to accept
for an organization. If you disagree, do not pull or run this version. Check moving references
such as `@v1` before your next run. See [migration instructions](https://github.com/vimcrew/review-gate/blob/v1.1.0/README.md#migration-from-v101).

## 2. License grant

2.1. We grant you a worldwide, non-exclusive, non-transferable, non-sublicensable license
to download, store and run unmodified copies of the Software for reviews in repositories
you own or have permission to work on. This includes use in your organization's CI jobs.
The license lasts for the term of the applicable copyrights, subject to section 10.

2.2. This version is free for personal and commercial use with no VimCrew usage limit.
Your CI and model providers may charge you or impose their own limits.

## 3. Restrictions

You may not do any of the following or allow others to do so.

(a) Copy, redistribute, sell, rent, lease or sublicense the Software, or publish it in another
registry, except for copies needed for the uses permitted in section 2, including caches and
internal mirrors.

(b) Offer the Software, or its functionality, to third parties as a hosted or managed service.

(c) Decompile, disassemble or reverse engineer the Software, or extract its program code, except
to the extent such restriction is prohibited by applicable law.

(d) Modify the Software, or create derivative works of it.

(e) Remove or alter any proprietary, license or attribution notices in the Software.

(f) Use the Software in breach of applicable law or of the terms of the model providers you
connect it to.

## 4. Your project and usage statistics

4.1. You keep your rights to your project. You choose the model providers, supply their keys
and pay their charges under your agreements with them. Review input, including the diff, PR
title and description and relevant review rules, goes from your runner to those providers.
Results may be published on GitHub or GitLab.com. Protect your credentials and local reports.
Check that you have permission to share the material with your providers and publish results.

4.2. Before enabling Review Gate, check your organization's rules for sharing repository
metadata, including any confidentiality obligations. Give affected contributors the
[privacy notice](PRIVACY.md) before their first affected run. Accepting this license
does not give consent for someone else's personal data or replace our own obligations.

4.3. Choose an explicit supported release tag or pin the full release commit to enable GitHub Action statistics. The v1.2.0 GitLab.com CI job also attempts statistics delivery in its eligible protected same-project context.
For the transition, the moving `@v1` reference updates the review software but skips statistics
and displays upgrade instructions. On eligible pull requests, the versioned or pinned free
Action automatically attempts to send one statistics
batch to VimCrew after review and publication. It includes owner and repository names and
IDs, even for private repositories, and review, usage and publication metrics. The statistics
batch excludes code, diffs, prompts, model replies, findings text and credentials. A separate
signed GitHub identity token used to authenticate the request can identify the actor and
workflow. The privacy notice explains what we receive, why, for how long and how to object.

4.4. There is no input to disable this attempt. If local authentication prerequisites
are missing, it skips the statistics POST. Delivery failure does not alter the review exit
code. The job does not queue or retry the batch. A timeout may occur after receipt.

## 5. Ownership

VimCrew and its licensors retain ownership of the Software. You receive the rights granted
in this EULA and any rights that applicable law preserves.

## 6. Open-Source Components

The image contains third-party open-source components (including the Eclipse Temurin Java runtime,
the GitHub CLI `gh`, the base operating system packages, and Java/Kotlin libraries). Each is
licensed under its own license ("Open-Source Components"), and nothing in this EULA limits your
rights under those licenses. The notices for these components are shipped inside the image at
`/licenses/THIRD-PARTY-NOTICES.txt` (the GitHub CLI license at `/licenses/gh/LICENSE`, the Java
runtime notices at `/opt/java/openjdk/legal/`, the operating system package notices at
`/usr/share/doc/*/copyright`).

## 7. Versions and updates

These terms apply to the release identified above. The version of the license supplied with
an earlier release continues to govern that release. A moving tag such as `@v1` can select
a later release. Pin an Action commit and check its image digest to keep using a specific
version. Switching versions does not remove previously accepted statistics.

## 8. Disclaimer of warranties

TO THE EXTENT PERMITTED BY LAW, THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NON-INFRINGEMENT. AUTOMATED REVIEW CAN MISS DEFECTS AND VULNERABILITIES AND CAN REPORT FALSE
FINDINGS. IT DOES NOT REPLACE YOUR OWN REVIEW AND TESTING.

## 9. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, VIMCREW WILL NOT BE LIABLE FOR ANY INDIRECT, INCIDENTAL,
SPECIAL, CONSEQUENTIAL OR PUNITIVE DAMAGES, OR FOR LOSS OF PROFITS, DATA OR GOODWILL, OR FOR
CHARGES OF MODEL PROVIDERS, ARISING FROM THE USE OF THE SOFTWARE.

Nothing in this agreement limits rights or remedies you cannot waive under applicable law.

## 10. Termination

You may terminate this license by stopping use and deleting your copies of the Software.
It terminates if you breach it, subject to any mandatory right to cure. On termination,
stop running the Software and delete your copies, except as required by law.
Sections 3, 5, 6, 8 and 9 survive termination. The privacy notice continues to apply to
information we still hold.

## 11. Contact

Questions about this EULA: contact@vimcrew.com
