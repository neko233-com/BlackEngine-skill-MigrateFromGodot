# BlackEngine Godot Migration Skill

Standalone Agent Skill for migrating an existing Godot project to BlackEngine and Wang.

Install this repository directly as the skill directory named blackengine-migrate-from-godot:

    git clone https://github.com/neko233-com/BlackEngine-skill-MigrateFromGodot.git .agents/skills/blackengine-migrate-from-godot

For a project using OpenCode, the same files can live under .opencode/skills/blackengine-migrate-from-godot.

The skill treats the Godot project as the behavioral source of truth. It separates implemented runtime behavior from design specs, unfinished scenes, and missing reference material. It asks the migration agent to use BlackEngine's current project contract and to fix reusable engine gaps when the project needs them.

## Files

- SKILL.md — migration workflow and evidence rules.
- references/audit-template.md — source and target audit checklist.
- references/parity-matrix.md — behavior mapping and differential verification template.
- references/platform-evidence.md — target build and device evidence rules.

This skill does not bundle or copy GodotPrompter content. It relies on the target project's BlackEngine skills and documentation for current engine APIs.

## License

MIT. See LICENSE.
