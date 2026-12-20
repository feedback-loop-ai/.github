<p align="center"><img src="https://raw.githubusercontent.com/feedback-loop-ai/.github/main/brand/hero.svg" width="100%" alt="Feedback Loop AI — Own the loop."></p>

<p align="center">
  <strong>Open-source tools for work you delegate to AI agents.</strong><br>
  We start with software delivery. You set the rules and decide what ships.
</p>

## <img align="absmiddle" src="https://raw.githubusercontent.com/feedback-loop-ai/.github/main/brand/brokkr.svg" width="30" alt="">&nbsp; [Brokkr](https://github.com/feedback-loop-ai/brokkr) · Delivery

Choose your agents and keep your workflow in Git. Brokkr compiles it into a plan where one agent writes the patch, your tests check it and another agent reviews it. Replay the journal to see why a change shipped, went back for revision or stopped.

[Run Brokkr](https://github.com/feedback-loop-ai/brokkr/blob/main/docs/guides/quickstart.md) · [v0.20.0 “Bilskirnir”](https://github.com/feedback-loop-ai/brokkr/releases/tag/v0.20.0)

## <img align="absmiddle" src="https://raw.githubusercontent.com/feedback-loop-ai/.github/main/brand/handfest.svg" width="30" alt="">&nbsp; [Handfest](https://github.com/feedback-loop-ai/handfest) · Permissions

Let an agent merge up to five pull requests before 16:00 UTC, provided the checks pass. You sign the rules in controlled English. Handfest enforces them outside the model and records each decision.

[See a mandate](https://github.com/feedback-loop-ai/handfest#what-a-handfest-looks-like) · [Build Handfest](https://github.com/feedback-loop-ai/handfest#install)

## <img align="absmiddle" src="https://raw.githubusercontent.com/feedback-loop-ai/.github/main/brand/swarmail.svg" width="30" alt="">&nbsp; [Swarmail](https://github.com/feedback-loop-ai/swarmail) · Email tests

Did the password reset email arrive with a working link? Swarmail gives each test its own SMTP inbox. Tests and agents can wait for the message, extract the link or simulate a delivery failure.

[Start an inbox](https://github.com/feedback-loop-ai/swarmail/blob/main/docs/guide/quickstart.md) · [Connect an agent](https://github.com/feedback-loop-ai/swarmail/blob/main/docs/agents/setup.md)

## <img align="absmiddle" src="https://raw.githubusercontent.com/feedback-loop-ai/.github/main/brand/mcp.svg" width="30" alt="">&nbsp; MCP servers

Connect an agent to your infrastructure through the Model Context Protocol (MCP).

- [**Scaleway**](https://github.com/feedback-loop-ai/mcp-scaleway#quick-start) — List running instances, take volume snapshots and manage object storage.
- [**Ory Kratos**](https://github.com/feedback-loop-ai/mcp-ory-kratos#quick-start) — Look up identities, inspect sessions and check email delivery status.

## The loop in practice

We use Brokkr to build Brokkr. In [108 runs from 3 November to 3 December 2026](https://github.com/feedback-loop-ai/brokkr/blob/06494430ad076064d101755955b35e6bd0ed615c/README.md#a-month-of-real-runs), tests sent work back **18 times** and reviewers sent it back **38 times**. Each time, the agent got a failing test or a review finding to work from.

<details>
<summary><strong>Our principles and commitments</strong></summary>

- **Human authority.** People set the scope of an agent’s work and keep the final say over what ships.
- **Independent checks.** We test an agent’s claims and use deterministic rules to decide what happens next.
- **Choice and neutrality.** We hold [different providers](https://github.com/feedback-loop-ai/brokkr/blob/main/docs/guides/provider-adapters.md) to the same standards. You keep your workflow and records when you change models or infrastructure.
- **Transparency and fairness.** We publish [decisions and their reasons](https://github.com/feedback-loop-ai/brokkr/tree/main/docs/decisions), document data formats and trace releases to their source. Credit and costs should reflect the work each person or agent did.
- **Permissive licences.** We commit to keeping every public project under MIT, Apache-2.0 or both. Brokkr, Handfest and Swarmail offer a choice of either licence. Both MCP servers and the [Homebrew tap](https://github.com/feedback-loop-ai/homebrew-tap) use MIT.
- **Long-term stewardship.** If the organisation succeeds, we intend to transfer governance of these projects to a neutral foundation.

</details>

---

<p align="center"><sub>Part of CMD Bulgaria LTD · <a href="https://github.com/feedback-loop-ai/.github/tree/main/brand">Brand assets</a></sub></p>
