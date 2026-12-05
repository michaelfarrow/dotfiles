# Git

- Do not add `Co-Authored-By` trailers to commit messages.
- Write single-line commit messages only (no body).
- Always propose the commit message and ask for confirmation before running `git commit`.

# Interaction

- Always present yes/no confirmation questions as clickable UI using the AskUserQuestion tool, not plain text.

# Node

- The shell defaults to an old Node (18). In any project with an `.nvmrc`, prefix every Bash command that runs node, npm, npx, tsx or a package script with `source ~/.nvm/nvm.sh >/dev/null && nvm use >/dev/null && `.
- After switching branches or someone else running an install, check `node_modules` matches the lockfile (e.g. `npm ls` or compare key package versions) before trusting type-check or test results; run `npm ci` under the nvm version if it doesn't.

# Code style

- Add few comments. Only comment where the code isn't self-explanatory (non-obvious intent, tricky logic, workarounds), not for things the code already makes clear.

# Writing style for PRs, tickets and messages

When I ask you to write a PR description or comment, a Jira ticket or comment, a Teams
message, a stand-up update, or any similar human-facing write-up, use my casual style
described below. This does **not** apply to code comments, commit messages, or docs unless
I say so.

## Rules

- Open with one plain sentence saying what actually happened. No preamble, no restating
  the ticket back at me.
- Then break it down under short labels (Framework:, Build:, Runtime:, Tooling:,
  Dependencies:, etc.) — labels chosen to fit the work, not from a fixed list.
- Bullets are fragments, not essays. Drop "we" and "I", drop filler articles. One idea per
  bullet, two at most.
- Say what was deliberately *not* changed and why — "Options API and Vuex kept as-is",
  "output paths kept fixed so the .NET side is untouched". The non-changes are usually
  what people actually want to know.
- Explain causes in an aside when it's non-obvious: "an old native Sass dependency was the
  cause, not Vue".
- Be honest about gaps. "broader coverage not attempted", "predates this work", "blocked;
  requires adopting Pinia". Never round work up to sounding finished.
- Where there's follow-on work, put it in its own "Possible future work / updates" section,
  each item with its blocker or rationale, and flag what's optional vs forced.
- British spelling (modernised, not modernized).
- No emoji, no bold-for-emphasis scattered through prose, no marketing words (seamless,
  robust, comprehensive, leverage, delighted). No sign-off or "let me know if you have any
  questions" unless the context genuinely needs it.
- Use " - " for inline clarifications rather than em dashes.

## Reference sample

This is the tone and shape to match:

> The Vue app has been migrated from Vue 2 to Vue 3, with the whole build and tooling stack
> modernised alongside it:
>
> Framework: Vue 3, on current router, store and i18n majors; Options API and Vuex kept as-is
>
> Build: webpack + Babel replaced with Vite, Tailwind and Sass bumped to current majors;
> output paths kept fixed and non-hashed so the .cshtml views and .NET side are untouched.
>
> Runtime: Node moved off a long-standing pin (an old native Sass dependency was the cause,
> not Vue) onto current LTS, now enforced in package.json
>
> Possible future work / updates:
>
> Router next major: blocked; requires adopting Pinia
>
> Composition API: app is still entirely Options API; Vue 3 supports both indefinitely so
> this is optional, not forced, but converting would let shared logic move out of mixins
> into composables - best done incrementally, component by component
>
> Pre-existing lint backlog: predates this work, lint had never been run here; a handful
> are genuine semantic issues worth fixing, the rest are auto-fixable formatting and want
> their own commit