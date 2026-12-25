# QuantOS documentation

Status: **proposed**, 24 December 2026. Nothing here is built yet.

| Document | Answers |
|---|---|
| [product.md](product.md) | What are we building, for whom, and what is out of scope? |
| [architecture.md](architecture.md) | Which services exist, what does each own, and how do they communicate? |
| [data-platform.md](data-platform.md) | How do source plugins work, and how does data become a trusted release? |
| [backtesting.md](backtesting.md) | How does a strategy become a result we can believe? |
| [deployment.md](deployment.md) | How does it run on k3d and later in a cloud, and how is it secured? |
| [guidelines.md](guidelines.md) | Which rules apply to all code and calculations? |
| [decisions.md](decisions.md) | What was decided, why, and what is still open? |
| [roadmap.md](roadmap.md) | In what order do we build it, and when is each step done? |

Each fact has one home. Link to it instead of repeating it. If documents disagree, `product.md` wins on scope and `guidelines.md` wins on correctness; fix the other document.
