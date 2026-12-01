# CORE Labs repository topics

Use GitHub repository topics as public research categories. Teams are for access and collaboration; assigning a team does not assign a topic. Public search shows only public repositories when using the links below.

## Canonical research taxonomy

| Research area | Topic | When to use |
| --- | --- | --- |
| Tabular learning | [`tabular-learning`](https://github.com/search?type=repositories&q=org%3ACORE-COgnitive-softwaRE-Labs%20is%3Apublic%20topic%3Atabular-learning) | Learning from tabular or structured data; include this on all tabular foundation model projects. |
| Tabular foundation models | [`tabular-foundation-models`](https://github.com/search?type=repositories&q=org%3ACORE-COgnitive-softwaRE-Labs%20is%3Apublic%20topic%3Atabular-foundation-models) | Pretrained foundation models for tabular data, including their evaluation and tooling; also use tabular-learning. |
| Perception and segmentation | [`computer-vision`](https://github.com/search?type=repositories&q=org%3ACORE-COgnitive-softwaRE-Labs%20is%3Apublic%20topic%3Acomputer-vision) | Visual perception, imaging and segmentation. |
| Cognitive robotics | [`cognitive-robotics`](https://github.com/search?type=repositories&q=org%3ACORE-COgnitive-softwaRE-Labs%20is%3Apublic%20topic%3Acognitive-robotics) | Learning, reasoning and action in robotic systems. |
| Large language models | [`large-language-models`](https://github.com/search?type=repositories&q=org%3ACORE-COgnitive-softwaRE-Labs%20is%3Apublic%20topic%3Alarge-language-models) | Language model methods, applications and evaluation. |
| AI for software engineering | [`software-engineering`](https://github.com/search?type=repositories&q=org%3ACORE-COgnitive-softwaRE-Labs%20is%3Apublic%20topic%3Asoftware-engineering) | AI-driven software engineering, GUI design and program synthesis. |
| Explainable AI | [`interpretability`](https://github.com/search?type=repositories&q=org%3ACORE-COgnitive-softwaRE-Labs%20is%3Apublic%20topic%3Ainterpretability) | Explainable AI and mechanistic interpretability. |

## Classification policy

- For each actual research repository, select at least one applicable canonical research topic based on its scientific scope. Cross-disciplinary projects may have several.
- Apply both `tabular-learning` and `tabular-foundation-models` to tabular foundation model projects so the broader tabular search includes them.
- General infrastructure, community repositories and the research template itself are exempt from research-area classification; never assign an unrelated area just to satisfy the policy.
- Retain relevant existing topics (e.g. `pytorch`, `benchmark`, `in-context-learning`); use the exact canonical spelling for research areas. Propose taxonomy changes in this repository rather than silently creating near-duplicates.
- Use only non-sensitive topics, even on private repositories. Do not expose confidential project or dataset names through metadata.
- Team assignment is a separate access decision: recommend the relevant team(s), but never grant access or change visibility without approval.

## Apply and verify on GitHub

Topics are GitHub repository metadata, not files inherited automatically by creating a repository from a template. The project maintainer or an authorized agent must set them after creation or transfer.

**UI:** Open the repository, select the gear next to About, add the relevant topics, then save.

**CLI:** With an authenticated GitHub CLI and permission to edit repository metadata, inspect the existing topics and add only missing ones. Example for a tabular foundation model (replace OWNER/REPO with the verified destination):

```bash
gh repo view OWNER/REPO --json nameWithOwner,repositoryTopics,visibility
gh repo edit OWNER/REPO --add-topic tabular-learning,tabular-foundation-models
gh repo view OWNER/REPO --json repositoryTopics
```

Do not remove existing topics without review. If the agent cannot edit metadata, report the exact missing topics and the command or UI steps for a maintainer. Never claim that a README change assigned GitHub topics.

For public repositories, confirm that the relevant organization search links return the repository after GitHub indexes its metadata. Private repositories must stay private; do not make a repository public for the sake of discoverability.

## When to check

Check at project creation, onboarding/transfer, changes in research scope, and public release. Include the selected topics, verification status, and pending metadata actions in the onboarding report. This document is the shared source of truth for people and agents.
