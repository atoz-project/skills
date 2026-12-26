# The canonical install block

One install story, one wording. `README.md`, `.changeset/*`, and every page under `docs/` must say **this** and nothing else. Change it here first, then propagate.

## Managed installs first

Lead with installs that update themselves. Fall back to skills.sh, labelled "manual updates", only for agents that have no such install. Call a route managed only if it updates without the user running a command. Put any one-time opt-in beside its install command. Never promise "instant".

The marketplace name in `.claude-plugin/marketplace.json` is `atoz-project`. Its plugin entry and `.claude-plugin/plugin.json` must agree on `atoz-skills` and its version. Use `atoz-project/skills` as the source for this fork. The Release workflow runs `npm run version` to sync both version fields with `package.json`.

| Agent         | Route                            | Updates itself?                                                  |
| ------------- | -------------------------------- | ---------------------------------------------------------------- |
| Claude Code   | `@atoz-project` marketplace      | Yes, after enabling auto-update for this marketplace             |
| Codex         | `@atoz-project` marketplace      | Yes, at startup, by default                                      |
| Copilot CLI   | `@atoz-project` marketplace      | Yes, after a one-time `autoUpdate: true`                         |
| VS Code       | Chat: Install Plugin From Source | Yes, daily, by default                                           |
| Gemini CLI    | `gemini skills install` (copies) | No. A Gemini extension would need a flat `skills/<name>/` layout |
| Everyone else | skills.sh                        | No. Run `npx skills update`, and re-run `add` for new skills     |

See [Claude Code updates](https://code.claude.com/docs/en/plugins/install#keep-plugins-updated), Codex `core-plugins/src/manager.rs`, [Copilot settings](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference), VS Code `pluginAutoUpdate.ts` and Gemini `skillLoader.ts`.

Nobody has run Auggie, Droid, Qwen or Goose against this repo, so they stay on skills.sh until someone does.

## Claude Code

<canonical-block name="claude-code">

```bash
claude plugin marketplace add atoz-project/skills
claude plugin install atoz-skills@atoz-project
```

To enable automatic updates, open `/plugin`, select **Marketplaces**, choose `atoz-project` and enable auto-update. To update manually, run `claude plugin update atoz-skills@atoz-project`.

</canonical-block>

## Codex

<canonical-block name="codex">

```bash
codex plugin marketplace add atoz-project/skills
codex plugin add atoz-skills@atoz-project
```

Updates itself at startup.

</canonical-block>

## GitHub Copilot (CLI and VS Code)

Copilot CLI reads the marketplace key from user settings. It must match the name in the marketplace manifest.

<canonical-block name="copilot">

```bash
copilot plugin marketplace add atoz-project/skills
copilot plugin install atoz-skills@atoz-project
```

For automatic updates, merge this entry into `~/.copilot/settings.json`.

```json
{
  "extraKnownMarketplaces": {
    "atoz-project": { "source": { "source": "github", "repo": "atoz-project/skills" }, "autoUpdate": true }
  }
}
```

In VS Code, run **Chat: Install Plugin From Source** and enter `https://github.com/atoz-project/skills`. It updates daily.

</canonical-block>

## Gemini CLI

Gemini doesn't read `.claude-plugin`, and `--path` takes one bucket. Install both promoted buckets to include the interview helpers.

<canonical-block name="gemini">

```bash
gemini skills install https://github.com/atoz-project/skills.git --path skills/engineering
gemini skills install https://github.com/atoz-project/skills.git --path skills/productivity
```

Re-run both commands to update.

</canonical-block>

## Every other agent, or editable files (skills.sh)

Let the user select the agent and skills. Avoid `--all` because the installer also discovers skills in `misc/` and `in-progress/`.

<canonical-block name="other-agents">

```bash
npx skills@latest add atoz-project/skills
```

Select your agent and include `setup-matt-pocock-skills`. Pick the related skills for each workflow you use.

| Workflow | Install together |
| --- | --- |
| Design interviews | `grilling`, `reframe`, `sharpen` |
| Reviews with downstream checks | `code-review`, `blast-radius` |
| Thermo-nuclear reviews | `thermos`, `thermo-nuclear-review`, `thermo-nuclear-code-quality-review` |
| Recurring mistakes | `correct`, `principle-encode-lessons-in-structure`, `blast-radius` |
| Instruction audits | `no-prose`, `principle-encode-lessons-in-structure`, `writing-for-agents` |

Run `npx skills@latest update` to refresh installed skills and repeat `add` to pick up new ones.

</canonical-block>

For a single skill, replace `loop-me` with the requested skill name. `docs/` pages don't use this block, because ai-hero renders the install widget above the page body. See [writing-docs.md](./writing-docs.md).

<canonical-block name="skills-sh-one-skill">

```bash
npx skills@latest add atoz-project/skills --skill loop-me
```

```bash
npx skills@latest update loop-me
```

</canonical-block>

Use `skills@latest` for the ordinary install and update commands.

## Install at a specific commit

<canonical-block name="pinned">

To install a specific revision, replace `<full-sha>` with a commit from this fork.

```bash
npx skills@1.10.1 add "https://github.com/atoz-project/skills/tree/<full-sha>/skills/engineering/domain-modeling" --copy
```

`skills-lock.json` records the commit it came from.

</canonical-block>

## The two routes are exclusive

The plugin manages a bundle. skills.sh installs editable files. Recommend one method per agent so the same skill does not load twice.
