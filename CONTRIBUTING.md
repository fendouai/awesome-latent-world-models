# Contributing

Thanks for helping make this list useful. The bar is intentionally higher than "paper mentions embeddings somewhere."

## Scope

Good candidates use latent representations for at least one of:

- world modeling or future prediction
- latent dynamics, imagination, rollout, or simulation
- planning, control, model-predictive control, or tree search over hidden states
- JEPA-style predictive representation learning
- latent reasoning, hidden-state deliberation, or concept-space language modeling
- latent visual reasoning in VLMs or MLLMs
- latent action modeling or action-conditioned prediction
- embodied or robotics models where the latent state supports prediction or action

Out of scope:

- generic contrastive learning, embeddings, retrieval, or representation-learning papers with no dynamics, reasoning, planning, or control role
- link dumps without a relevance argument
- speculative blog posts without a primary source
- duplicate entries with only a new wrapper around an existing paper

## Entry Format

Use this format:

```markdown
- **Paper Title** — One concise sentence explaining why it matters. [![arXiv](https://img.shields.io/badge/arXiv-id-b31b1b.svg)](link) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](link-if-available)
```

Notes:

- Prefer arXiv, OpenReview, official conference pages, official project pages, and official GitHub repositories.
- Do not invent code links. If a paper says code is coming soon, either omit the code link or link only the official project/repo that exists.
- Keep the explanation specific to latent prediction, reasoning, planning, control, or world modeling.
- Place entries by conceptual lineage, not alphabetically.

## Quality Bar

Before proposing a paper, check:

- The latent space is central to the method, not incidental.
- The link is real and points to the paper/project/repo you claim.
- The one-line explanation would help a reader decide why to read it.
- The section is the best conceptual fit.
- The addition does not make an existing section noisy or redundant.

## Pull Requests

1. Keep PRs focused: one theme, section, or small batch of closely related papers.
2. Add or update only the entries needed for the change.
3. Include primary links and optional official code/project links.
4. Run markdown checks if you have them locally.
5. In the PR description, explain why each new entry belongs in a latent world-model list.

## Paper Suggestions

If you are unsure, open a paper suggestion issue instead of a PR. Include the title, venue/year, paper link, optional code/project links, target section, and a short explanation of the latent-model relevance.

Please do not submit a pile of links without context. A good suggestion tells readers what the latent state is doing.
