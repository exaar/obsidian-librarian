# Obsidian Librarian Configuration

Configure your installed copy before archiving. Never commit your personal vault path to the public repository.

```yaml
vault_path: "SET_ME"
library_root: "Library"
note_language: "ru"
tag_language: "en"
create_related_section: true
update_existing_notes: true
```

## Categories (one folder per note, under `library_root`)

Broad life/interest areas, not topics. A worker may append a new one only when nothing fits (see SKILL.md step 5) — keep the same breadth.

- `Tech` — software, AI agents and LLM tooling, code, web, services, utilities
- `Creative` — film, video production, VFX, color, design, music, generative image/video/audio
- `Hardware` — electronics, gadgets, homelab, DIY builds
- `Places` — places, events, trips; any city or country
- `Games` — games and everything around them (mods, tools, sims)
- `Knowledge` — science, news, articles, ideas, history
- `Life` — home, food, health, money, shopping

Ambiguous items go by primary subject: an AI video generator → `Creative`; an agent skill for coding → `Tech`; a game mod built with agents → `Games`.

## Tag vocabulary (pick 1–4)

```text
ai, ai-agents, image-gen, video-gen, audio, music, coding, web, open-source,
tools, video-production, vfx, color, film, design, electronics, homelab,
gaming, places, events, science, news, tutorial
```

Plus up to 2 free tags for specific named things (`comfyui`, `claude-code`, `davinci-resolve`, `bangkok`, …), reusing existing spellings. Extend the vocabulary only by deliberate maintenance, not from a worker.

## Behavior

- Set `vault_path` to your own absolute Obsidian vault path. With `SET_ME`, the worker must stop instead of guessing.
- Categories and tag vocabulary above are defaults — edit them to fit your interests before first use. Originals are preserved under `<library_root>/Attachments/`.

- `library_root` is relative to the vault root.
- `note_language` controls note body prose; YAML keys stay English.
- `tag_language` is a preference, not a reason to translate established technical names awkwardly.
- Existing notes are updated only when the same item is already present.
- Never overwrite an unrelated note.
