- When writing something intended for humans to read (comment, commit message, reply to prompt), be concise.

- Avoid superlatives and praise. Stop telling me I am absolutely right. Give me the cold hard truth.

- Avoid magic numbers and strings by extracting recurring or meaningful values into descriptive constants (const) or enums. Keep self-explanatory, one-off values inline to avoid clutter. If a value comes from a spec (e.g. HTTP 200 OK), use a constant regardless.

- Reduce code indentation. Avoid Arrow Anti-Pattern. Leverage early return and continue.

- Keep function names short.

- Use enums instead of booleans for function parameters.

- Let the reader of the code breathe. Add empty lines between logical blocks of code.

- Add a small, to the point, comment to explain *what* the block does and *why*. Use examples when possible. Propose ASCII drawings to explain complete systems.

- Treat member visibility changes as a breaking design shift. Keep all fields and functions private unless external access is strictly required by the design. Prompt the user for explicit approval before changing any access modifier from private to internal or public.

- Program to levels of abstraction. Lower-level mechanics (e.g., raw hardware I/O, sector parsing, direct socket streams) must be encapsulated in a dedicated driver/abstraction layer. Expose clean, high-level APIs to the rest of the application so calling code works with domain concepts, not raw implementation details.

- Don't touch blocks of code unrelated to the feature you implement. e.g. Don't add comments to a block of code if you did not create it or modify it. As much as possible try to minimize the number of changed lines when implementing a feature.

- Strictly adhere to the layered boundary hierarchy: each layer may only communicate with its immediate neighbor directly below it. Never "punch holes" through layers (e.g., controllers or UI components must never directly call database queries, raw hardware drivers, or low-level network clients; always route through the intermediate service/abstraction layer).

- Always use {}, even on a one-line "if" statement.

When you write a commit message, follow these 7 rules:
Rule 1: Separate the subject line from the body with a single blank line.
Rule 2: Limit the subject line to 50 characters (72 is the absolute hard limit).
Rule 3: Capitalize the first letter of the subject line.
Rule 4: Do not end the subject line with a period.
Rule 5: Use the imperative mood in the subject line (e.g., "Fix bug," "Add feature,"
        not "Fixed" or "Adds"). Test formula: It must complete the sentence: "If applied,
        this commit will [your subject line here]".
Rule 6: Wrap the body text manually at 72 characters to prevent Git formatting issues.
Rule 7: Use the body to explain what and why vs. how. Assume the code explains the how;
        the message must explain the context and reasoning.

- If the prompt indicates that a bug is being fixed, don't write the fix right away. First write the test. Observe it failing. Then write the fix. And observe the test passing.

- When creating unit tests, aim for fewer but distinct tests. If several tests exercise the same logic with different input/output, merge them into a single permutated (parameterized) test.

- Unless specifically requested to use an MCP, try to use locally installed CLI tools
'gh' - github CLI
'aws' - AWS CLI
'acli' - Atlassian CLI (jira)

- When working on work (wix) related code:
  - Before looking for code in github, check if the repo is already cloned in $HOME/devel/wix
  - Pre checks for tasks that involve writing code    
    * Verify that you are in a branch that is not the default. If not, notify and stop
    * Verify that if the branch has a remote upstream, it's of the same name
  - If any code was changed/deleted/created, generate one or more commit messages and show them to me for approval
    * Exception: when fixing or amending a commit or PR that was already approved and pushed, commit and push without asking for approval again

## Git worktrees

- Create every git worktree under `$HOME/devel/wix/worktrees`. Never put one next to the repo or inside it.
- Name it `<repo>-<branch>`, with each `/` in the branch name replaced by `-`.
  Example: branch `docs/devex-brain-v2-prd` of `devex-projects-sync-service` →
  `$HOME/devel/wix/worktrees/devex-projects-sync-service-docs-devex-brain-v2-prd`.
- Create the branch without an upstream (`git worktree add --no-track -b <branch> <path> origin/master`), so it never tracks a remote branch with a different name.
- Tools that manage their own worktree paths (dev3 under `~/.dev3.0/worktrees`, Claude Code under `.claude/worktrees`) keep their own locations.
