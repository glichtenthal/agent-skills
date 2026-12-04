# Judgment Infrastructure for Human-Led AI

Portable agent skills by Greg Lichtenthal for people who want AI to strengthen human creativity, judgment, and agency.

This catalog is built around judgment infrastructure for human-led AI work: organize messy context, pressure-test the thinking, deliberate consequential decisions, and test ideas before trusting them.

Read the short thesis: [Judgment Infrastructure for Human-Led AI](https://glichtenthal.github.io/agent-skills/manifesto/)

Start with the guided workflow: [Start Here](https://glichtenthal.github.io/agent-skills/start-here/)

Browse the four independent core skills in the [Judgment Infrastructure collection](https://glichtenthal.github.io/agent-skills/judgment-infrastructure/).
Their [skill folders](judgment-infrastructure/) contain release snapshots; each skill also remains available from its own source repository.

See the full loop in one scenario: [Judgment Infrastructure Demo](https://glichtenthal.github.io/agent-skills/demo/) ([Markdown source](examples/judgment-infrastructure-demo.md))

Browse practical use cases: [Product Strategy](https://glichtenthal.github.io/agent-skills/use-cases/product-strategy/) · [Founder Decisions](https://glichtenthal.github.io/agent-skills/use-cases/founder-decisions/) · [Research Synthesis](https://glichtenthal.github.io/agent-skills/use-cases/research-synthesis/) · [Career Decisions](https://glichtenthal.github.io/agent-skills/use-cases/career-decisions/)

Awesome list: [awesome-judgment-infrastructure](https://github.com/glichtenthal/awesome-judgment-infrastructure)

## Install the four core skills for Codex

The suite installer downloads the pinned stable release of the four core judgment skills into Codex's current user-skills directory:

```bash
git clone https://github.com/glichtenthal/agent-skills.git
cd agent-skills
bash install.sh --target codex
```

Use `--dry-run` to preview the installation, `--update` to replace existing copies, or `--skill the-quorum` to install one skill. AI Project Steward installs separately from the four-part judgment suite and is recommended for people who regularly build with AI; install it with `bash install.sh --skill ai-project-steward`. Run `bash install.sh --help` for all options.

For Claude, import each `.skill` release through the product's Skills settings. For ChatGPT Work, [download a skill ZIP and follow the install steps](https://glichtenthal.github.io/agent-skills/releases/#chatgpt-work).

For Product Design Director and Production Frontend Engineer alongside Steward, use the separate [product development installation guide](applied-judgment-systems/README.md).

## Start here

You do not need the full loop every time. Start with the part that matches what you have.

| If you have... | Use... | Output |
| --- | --- | --- |
| Messy notes, transcripts, research, or context | [The Briefing Room](https://github.com/glichtenthal/briefing-room) | A brief you can think with |
| A claim, plan, draft, or idea that needs honest critique | [Ground Truth](https://github.com/glichtenthal/ground-truth) | Weak assumptions, missing evidence, and sharper next steps |
| A consequential decision with real trade-offs | [The Quorum](https://github.com/glichtenthal/the-quorum) | Structured disagreement and a calibrated recommendation |
| An idea, claim, or decision that needs proof before commitment | [Test Drive](https://github.com/glichtenthal/test-drive) | The smallest credible test and the signal that would change your mind |

## Skills

### [The Briefing Room](https://github.com/glichtenthal/briefing-room)

<img src="assets/briefing-room-social-preview.png" width="520" alt="Turn messy context into a clear brief. A margin bracket groups facts, assumptions, and open questions. Claude and Codex.">

Turn messy context into a brief you can think with.

- Install: [Claude download](https://github.com/glichtenthal/briefing-room/releases/download/v1.2.1/briefing-room.skill) · [Codex install steps](https://github.com/glichtenthal/briefing-room#install-for-codex) · [ChatGPT Work install steps](https://glichtenthal.github.io/agent-skills/briefing-room/#install)
- Best for: messy notes, transcripts, research dumps, meeting context, customer feedback, and personal sensemaking.
- Quick demo: https://github.com/glichtenthal/briefing-room/blob/main/examples/quick-demo.md

### [Ground Truth](https://github.com/glichtenthal/ground-truth)

<img src="assets/ground-truth-social-preview.png" width="520" alt="Ground Truth. Pressure-test ideas. Find the weakest assumption. See what holds up. Two supports hold a loaded beam while a third shows a fracture. Claude + Codex.">

Calibrated honesty and anti-sycophancy for plans, decisions, reviews, and ideas.

- Install: [Claude download](https://github.com/glichtenthal/ground-truth/releases/download/v1.2/ground-truth.skill) · [Codex install steps](https://github.com/glichtenthal/ground-truth#install-for-codex) · [ChatGPT Work install steps](https://glichtenthal.github.io/agent-skills/ground-truth/#install)
- Best for: pressure-testing ideas, reviewing work, avoiding easy validation.
- Quick demo: https://github.com/glichtenthal/ground-truth/blob/main/examples/quick-demo.md

### [The Quorum](https://github.com/glichtenthal/the-quorum)

<img src="assets/quorum-social-preview.png" width="520" alt="The Quorum. Five expert lenses. One calibrated call. Keep dissent visible. Five people sit at a round table. One is turned at a different angle. Claude + Codex.">

A five-member expert council that pressure-tests consequential decisions.

- Install: [Claude download](https://github.com/glichtenthal/the-quorum/releases/download/v1.4.1/the-quorum.skill) · [Codex install steps](https://github.com/glichtenthal/the-quorum#install-for-codex) · [ChatGPT Work install steps](https://glichtenthal.github.io/agent-skills/the-quorum/#install)
- Best for: strategy calls, hiring decisions, build-vs-buy choices, and other consequential trade-offs.
- Quick demo: https://github.com/glichtenthal/the-quorum/blob/main/examples/quick-demo.md

### [Test Drive](https://github.com/glichtenthal/test-drive)

<img src="assets/test-drive-social-preview.png" width="520" alt="Test Drive. Learn before you commit. Design a trial around the evidence that would change your mind. A gauge marks the decision threshold. Claude and Codex.">

Test an idea before you trust it.

- Install: [Claude download](https://github.com/glichtenthal/test-drive/releases/download/v1.6.1/test-drive.skill) · [Codex install steps](https://github.com/glichtenthal/test-drive#install-for-codex) · [ChatGPT Work install steps](https://glichtenthal.github.io/agent-skills/test-drive/#install)
- Best for: testing ideas, messages, prompts, skills, strategies, decisions, and data claims before overcommitting.
- Quick demo: https://github.com/glichtenthal/test-drive/blob/main/examples/quick-demo.md

## Compatibility

Use these skills in Claude, Codex, or ChatGPT Work. The [release map](https://glichtenthal.github.io/agent-skills/releases/) lists tested versions and downloads for each skill.

## How they fit together

- **The Briefing Room** organizes messy context into a structured brief.
- **Ground Truth** pressure-tests the brief, claim, plan, or draft.
- **The Quorum** convenes multiple expert lenses for consequential decisions.
- **Test Drive** turns ideas, claims, and decisions into small evidence-seeking trials.

**Ready to build?** [AI Project Steward](https://github.com/glichtenthal/ai-project-steward) helps the human and AI manage the build as a whole, from visible choices and approvals through decision continuity and verification.

## Applied Judgment Systems

Applied Judgment Systems carry human-led judgment into a specific domain or stage of work.

### [AI Project Steward](https://github.com/glichtenthal/ai-project-steward)

<img src="assets/ai-project-steward-social-preview.png" width="520" alt="AI Project Steward. Shape what you build with AI. Weigh the trade-offs. Carry your choices through the build. Blue drafting compass. Claude + Codex.">

**Bring your ideas to life with AI, while your judgment shapes what gets built.**

AI Project Steward helps you navigate consequential technical decisions, preserve choices throughout development, and verify that what gets built works as intended. It works alongside coding, design, and deployment tools, keeping significant decisions and approval boundaries visible without adding process to routine changes.

- Install: [GitHub release](https://github.com/glichtenthal/ai-project-steward/releases/latest) · [ChatGPT Work install steps](https://glichtenthal.github.io/agent-skills/ai-project-steward/#install-heading)
- Best for: human-led AI builds where data, cost, security, portability, deployment, or maintenance choices matter.
- Four scenarios: https://github.com/glichtenthal/ai-project-steward/tree/main/examples
- Evaluation evidence: https://github.com/glichtenthal/ai-project-steward/tree/main/evals

### Product design and frontend engineering

Two complementary skills work alongside AI Project Steward:

- **[Product Design Director](https://glichtenthal.github.io/agent-skills/product-design-director/)** defines the product experience, workflows, interaction design, and visual direction, then critiques the rendered result.
- **[Production Frontend Engineer v1.3.2](https://glichtenthal.github.io/agent-skills/production-frontend-engineer/)** implements the interface and checks its behavior, visual fidelity, and technical readiness.

Install all three for the combined workflow; use the roles each task needs. A narrow frontend fix does not require a new design cycle.

[Install the product development skills](applied-judgment-systems/README.md)

## Licensing and attribution

The three product development skills are MIT-licensed, with copyright notices naming Greg Lichtenthal:

- [AI Project Steward license](https://github.com/glichtenthal/ai-project-steward/blob/main/LICENSE)
- [Product Design Director license](applied-judgment-systems/gtm-product-experience/skills/product-design-director/LICENSE)
- [Production Frontend Engineer license](applied-judgment-systems/gtm-product-experience/skills/production-frontend-engineer/LICENSE)

MIT permits personal and commercial use, modification, and redistribution, including within an employer's teams. Copies or substantial portions must retain the applicable copyright and license notices. MIT does not require prominent creator credit in a product or marketing, and does not require private modifications to be published.

For other skills linked from this catalog, consult the license in the corresponding repository or release. These skill licenses do not establish a blanket license for every catalog page, asset, or external resource.

## Continue development on another Mac

Read [project status](PROJECT_STATUS.md) and the [two-Mac setup and GitHub workflow](docs/two-mac-workflow.md).
Offline evaluation needs only Python 3.9+ and Git; run `python3 -B scripts/check_offline.py`.
