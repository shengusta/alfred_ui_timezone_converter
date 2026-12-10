# Alfred UI Time Zone Converter

A time zone converter workflow for Alfred 6 on macOS, built with the native Alfred UI toolkit.

## Status

Repository setup is complete. The converter and its interface have not been implemented yet, and no installable release is available.

## Target environment

- macOS
- Alfred 6 with the Powerpack

## Development references

- [Official Alfred UI toolkit documentation](https://www.alfredapp.com/help/alfredui/)
- [Alfred UI agent skill](https://github.com/Hemmingsson/alfred-ui-skill)
- [Skill entry point](https://github.com/Hemmingsson/alfred-ui-skill/blob/main/skills/alfred-ui/SKILL.md)

Use the official documentation and the skill's references to verify API syntax before implementing the workflow.

## Release plan

The intended deliverable is an importable `.alfredworkflow` file published as an asset on [GitHub Releases](https://github.com/shengusta/alfred_ui_timezone_converter/releases).

Before the first release:

1. Implement the workflow and native Alfred UI bundle.
2. Validate conversion behavior, including daylight saving transitions and ambiguous or nonexistent local times.
3. Validate the workflow plist and UI definitions, and test the interface in Alfred 6.
4. Document installation, usage, requirements, and version changes.
5. Choose a project license and include any third-party notices.
6. Export and test importing the `.alfredworkflow` package, then attach it to a versioned GitHub Release.

## Repository

[shengusta/alfred_ui_timezone_converter](https://github.com/shengusta/alfred_ui_timezone_converter)
