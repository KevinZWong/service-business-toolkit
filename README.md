# Service Business Toolkit

Installable AI-agent workflows for plumbers, HVAC companies, electricians, cleaners, roofers, landscapers, restoration companies, pest-control companies, and similar field-service businesses.

## Included skills

- `service-business-context` — creates a grounded company and customer profile.
- `service-business-deep-dive` — rigorously interviews the owner and creates a detailed operating brief.
- `service-business-pdf` — creates employee and customer documents, with PDF delivery when supported.
- `service-business-graphics` — creates truthful, platform-specific campaign graphics or creative briefs.
- `service-business-training` — creates employee training, role-plays, assessments, and field checklists.
- `service-business-competitor-research` — compares public competitor information and review themes.
- `service-business-seasonal-images` — creates seasonal advertising and educational-image concepts.

## Install with an AI assistant

Paste this into a Codex conversation that has the built-in skill installer:

> Use the skill installer to review and install every skill from `https://github.com/KevinZWong/service-business-toolkit`. Install the seven folders under `skills/`, report exactly which skills were installed, and tell me when they will become available. Do not install anything outside those skill folders.

Installed skills are normally available on the next turn. In ChatGPT, type `@` to select an enabled skill. In Codex, type `$` to mention one.

## Direct installation

The OpenAI skill installer's GitHub workflow can install all seven folders from this repository. Users can also install individual skill folders.

GitHub distribution is best suited to Codex and local skill-capable clients. ChatGPT web and mobile users may need this repository approved as a public plugin, or enabled by their workspace administrator.

## Example requests

- `Build a reusable business context for my residential plumbing company.`
- `Grill me about my business until you can explain how it really operates.`
- `Create a customer warranty packet for a replacement HVAC system.`
- `Design a spring tune-up campaign for Facebook and Google Business Profile.`
- `Create technician training on protecting the customer's home and explaining options.`
- `Compare these five electrical contractors using public sources.`
- `Create an educational image showing how a clogged filter restricts airflow.`

## Capability notes

These skills provide workflows and quality controls. File rendering, web research, and image generation still depend on the capabilities, plan, and permissions available in the user's environment. Each skill returns a useful fallback when the preferred capability is unavailable.

## Safety and accuracy

The toolkit never treats plausible text as a verified business fact. Users must verify employment policies, legal terms, safety procedures, building codes, licenses, insurance statements, warranties, prices, promotions, testimonials, statistics, and competitor information before publishing or distributing it.

## License and acknowledgments

MIT. See [LICENSE](LICENSE) and [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).
