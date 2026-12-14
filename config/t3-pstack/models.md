# pstack model configuration (T3). One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat's model (`delegate_task` omits `target`). Alias entries in a panel list still count toward its fan-out.
# Single sheet for both hosts (Claude + Codex). Mixed panels are intentional.
# defaults: 3
# budget: medium (high; swarm workers low)
feature, refactoring: codex/gpt-6.3-astra reasoningEffort=high
bug-fix: codex/gpt-6.3-astra reasoningEffort=high
perf-issue: codex/gpt-6.3-astra reasoningEffort=high
hillclimb: codex/gpt-6.3-astra reasoningEffort=high
judgment and prose: claudeAgent/claude-opus-5-5 effort=high
arena runners: codex/gpt-6.3-astra reasoningEffort=high, claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=high
arena cross-judge pool: claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=high
swarm workers: codex/gpt-6.3-astra reasoningEffort=low
interrogate reviewers: claudeAgent/claude-opus-5-5 effort=high, codex/gpt-6.3-astra reasoningEffort=high, antigravity/gemini-4-neon thought_level=high
session hook: on
