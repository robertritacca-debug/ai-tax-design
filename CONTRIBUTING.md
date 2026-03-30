# Contributing to AI Tax Design

## Who this is for

Anyone joining the **Wednesday lunch & learn** (or async) who wants to share an AI-related tax experiment: prompts, small scripts, UI sketches, evaluation notes, etc.

## Add an experiment

1. **Create a folder** under `experiments/`:

   `experiments/<your-github-username-or-initials>-<short-slug>/`

   Example: `experiments/rr-prompt-compare-v1/`

2. **Add a `README.md`** in that folder with:

   - **Title** and one-line summary  
   - **What you tried** (bullets are fine)  
   - **How to run or reproduce** (commands, links, model names)  
   - **Risks / limitations** (especially for anything touching real taxpayer data — use synthetic fixtures only unless your org approves otherwise)

3. **Optional:** Put code, notebooks, or static assets in the same folder. Keep secrets and credentials **out** of the repo.

4. **Surface it on the home page:** Edit `docs/index.html` and add a card in the experiments grid linking to your folder on GitHub:

   `https://github.com/robertritacca-debug/ai-tax-design/tree/main/experiments/your-folder-name`

5. Open a **pull request** (or push if you have access). In the lunch session we can review together.

## Pull requests

- Small, focused PRs are easiest to discuss in 30–45 minutes.  
- If you only have notes and no code, a `README.md`-only experiment is still welcome.

## Code of conduct

Be constructive and assume good intent. Critique ideas and implementations, not people.
