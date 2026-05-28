# Contributing

Thanks for adding to the marketplace! Each contribution is either a **skill** or an **agent**.

## Adding a skill

1. Create a folder under `skills/` with a kebab-case name: `skills/my-skill/`.
2. Inside, add a `SKILL.md` file with this frontmatter at the top:

   ```markdown
   ---
   name: my-skill
   description: One-sentence summary of what the skill does and when to use it.
   ---

   # my-skill

   Body of the skill — instructions Claude follows when the skill is invoked.
   ```

3. Add any supporting files the skill needs (scripts, templates, examples) in the same folder.
4. Add a row to the **Skills** table in the top-level `README.md`.

## Adding an agent

1. Create a single markdown file under `agents/` with a kebab-case name: `agents/my-agent.md`.
2. Use this frontmatter:

   ```markdown
   ---
   name: my-agent
   description: When this agent should be used and what it specializes in.
   tools: Read, Grep, Bash   # optional — comma-separated list, or omit for all
   model: sonnet             # optional — sonnet | opus | haiku
   ---

   # my-agent

   System prompt for the agent. Describe its role, the steps it should follow,
   and what it should return.
   ```

3. Add a row to the **Agents** table in the top-level `README.md`.

## Conventions

- **Names** are kebab-case (`code-reviewer`, not `CodeReviewer`).
- **Descriptions** are one sentence, present tense, written from the perspective of *when to use this*.
- Keep skills focused — one capability per skill.
- Prefer editing existing entries over creating near-duplicates.

## Submitting

Open a pull request with your new skill or agent. Include in the PR description:

- What it does.
- Why it's worth sharing (an example use case).
- Anything it depends on (external tools, env vars, etc.).
