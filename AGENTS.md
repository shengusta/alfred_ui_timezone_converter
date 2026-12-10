# Project guidance

Build a time zone converter for Alfred 6 using the native Alfred UI toolkit. The final distributable should be an importable `.alfredworkflow` package published through GitHub Releases.

## References

Before implementing Alfred UI components or workflow wiring, read:

- Official docs: https://www.alfredapp.com/help/alfredui/
- Agent skill: https://github.com/Hemmingsson/alfred-ui-skill/blob/main/skills/alfred-ui/SKILL.md
- The skill's relevant files in `references/`, especially `components.md`, `ui-json.md`, and `workflow.md`.

Verify API keys and event syntax against those sources. Do not infer Alfred 6 UI APIs from classic Script Filters.

## Implementation and verification

- Keep workflow source under `workflow/` when implementation begins; generate release artifacts under `dist/`.
- Use IANA time zone identifiers and date-aware conversion. Cover daylight saving transitions and ambiguous or nonexistent times in meaningful conversion tests.
- Keep UI script stdout to one JSON action; send diagnostics to stderr.
- Keep `info.plist` in XML format. Validate with `plutil -lint`.
- Run the Alfred UI skill's checker when a workflow bundle exists, and verify scripts with sample inputs.
- Test layout, focus, keyboard behavior, and import/export in Alfred 6. Clearly report any runtime checks that have not been performed.
- Keep credentials, machine-specific settings, generated packages, and private user data out of Git.
- Before releasing, document runtime requirements, choose a project license, preserve third-party notices, and verify the exported package imports successfully.
