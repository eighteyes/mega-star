# Human Review

## mega-ship skill (chain stage 4) — 2026-07-10
Session: b17dfe0a-5ce2-4385-96f4-c8ea7566752c · uncommitted

New skill: live test → dev deploy → smoke → merge/PR disposition. Seam edits: mega-build close-out step 3 now hands off to mega-ship; plugin.json description extended.

- [ ] Read the skill; check gates match your risk tolerance (esp. the single disposition confirmation)
```
cat /Users/god/projects/mega-star/skills/mega-ship/SKILL.md
```
- [ ] Confirm symlink registration
```
ls -la ~/.claude/skills/mega-ship
```
- [ ] Confirm mega-build handoff edit
```
rg -n "mega-ship" /Users/god/projects/mega-star/skills/mega-build/SKILL.md
```
- [ ] Field-test: in a repo with a finished build branch, invoke `/mega-ship` and verify it discovers (not invents) the deploy command, and asks exactly one question
- [ ] Decide solo-dev heuristic tolerance: one author / no PR history / no branch protection — override by answering the disposition question if it misreads your repo
