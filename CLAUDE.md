# CLAUDE.md

**Quick-start guide for Claude Code - Complete details in linked docs**

---

## Project Overview

VIGLA Road Alert — variante/copie antérieure du projet VIGLA (GPS
navigation et alertes de sécurité routière pour motards). Voir
`bwc03200/vigla-road-sense` pour la version active la plus récente ;
vérifier si ce dépôt est toujours utilisé avant d'y travailler.

**Tech Stack**: React + Vite + TypeScript, Playwright (E2E), bun

**Skill `watch` (depuis claude-video — github.com/bradautomates/claude-video, MIT) :**
- `.claude/skills/watch/` — donne à Claude la capacité de "regarder" une vidéo
  (URL YouTube/TikTok/Vimeo ou fichier local) : téléchargement, extraction de
  frames, transcription, puis analyse par Claude.
- Deux moteurs : `gemini` (clé gratuite sur https://aistudio.google.com/apikey)
  ou `local` (ffmpeg + yt-dlp + WhisperX/Groq/OpenAI en fallback). Prérequis :
  Python 3.10+, ffmpeg/ffprobe, yt-dlp.
- Hook `SessionStart` associé (lecture seule, toujours exit 0, n'avertit que).
- N'auto-génère PAS de skill permanent à partir d'une vidéo — analyse ponctuelle.

**Skills `superpowers` (depuis obra/superpowers — github.com/obra/superpowers,
MIT, Jesse Vincent) :**
- 15 skills dans `.claude/skills/` : `brainstorming`, `writing-plans`,
  `executing-plans`, `test-driven-development`, `systematic-debugging`,
  `using-superpowers`, `writing-skills`, `subagent-driven-development`,
  `dispatching-parallel-agents`, `using-git-worktrees`,
  `finishing-a-development-branch`, `requesting-code-review`,
  `receiving-code-review`, `verification-before-completion`,
  `diagnosing-superpowers`. Méthodes de travail (planification, TDD, debug
  systématique, code review).
- Hook `SessionStart` associé (lecture seule, exit 0) : peut ne pas injecter
  le contexte automatiquement hors installation plugin officielle — les
  skills restent utilisables via l'outil Skill dans tous les cas.

---

## Session Start Protocol ⚡

**MANDATORY** at start of each session:

```bash
# Load essential docs (~800 tokens - 2 min read)
✓ .claude/COMMON_MISTAKES.md      # ⚠️ CRITICAL - Read FIRST
✓ .claude/QUICK_START.md          # Essential commands
✓ .claude/ARCHITECTURE_MAP.md     # File locations
```

**At task completion:**
- Create completion doc in `.claude/completions/YYYY-MM-DD-task-name.md`
- Move session file to `.claude/sessions/archive/` (if created)

**⚠️ NEVER auto-load:**
- Files in `.claude/completions/` (0 token cost)
- Files in `.claude/sessions/` (0 token cost)
- Files in `docs/archive/` (0 token cost)

---

## Quick Start Commands

```bash
# Add your common commands here
```

---

**Last Updated**: 2026-11-12
**Optimized with**: [Claude Token Optimizer](https://github.com/nadimtuhin/claude-token-optimizer)
