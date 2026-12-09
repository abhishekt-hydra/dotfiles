# Agent skills

Hand-written and hand-curated agent skills, published with these dotfiles.

`script/seed-dotfiles.py` copies each `<skill>/` here to
`~/.agents/skills/<skill>/` on a new machine. Seeding never overwrites: an existing
regular file or directory always wins, so a machine that already has a newer local
copy of a skill keeps it. On a machine you care about, symlink instead of copying so
edits flow back to this checkout:

```sh
ln -sfn ~/hydradb/dotfiles/dotfiles/common/.agents/skills/adhd-socratic-tutor \
  ~/.agents/skills/adhd-socratic-tutor
```

## What belongs here

Only skills authored or adopted by hand. Third-party skills are installed by the
skill loader and tracked in `~/.agents/.skill-lock.json` (currently
`cursor/plugins` and `backnotprop/plannotator`); do not vendor them here, pin them
there. Work-confidential skills stay in the work workspace
(`hydradb/work-since-2026-10/.agents/skills` -> `../skills-shared`), never here.

## Skills

| Skill | Notes |
| --- | --- |
| `adhd-socratic-tutor` | `SKILL.md` is Jane Street `socratic-tutor` at `7c6715c`, unchanged; `ADHD.md` layers ADHD adjustments on top and wins on conflict. |
| `add-a-loop` | Recurring job/reminder commands for the `qdb loops` subsystem. |
| `doc` | Config-driven structured documentation (experiments, plans, findings). |
| `hf-cli` | Hugging Face Hub CLI usage. |
| `optmempro` | OptMem-compatible memory CLI, local Turso full-text/vector search. |
| `plannotator-annotate`, `plannotator-last`, `plannotator-review` | Thin shims over the plannotator MCP server. |
| `train-sentence-transformers` | Training/fine-tuning sentence-transformers, CrossEncoder, SparseEncoder. |
