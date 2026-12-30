# Changelog

The format is [Keep a Changelog 1.1](https://keepachangelog.com/en/1.1.0/). The release workflow uses a version's section as the release's notes.

## [Unreleased]

## [1.1.1] - 2026-12-30

### Changed

- Released again under the new name; no change to the skill.

## [1.1.0] - 2026-12-30

### Changed

- Renamed from `@spacesheep/events` to `@spacesheep/event-stream`, so the name doesn't read as meetups and parties.
- The example space is simpler: live reactions, no agent needed.

## [1.0.1] - 2026-12-30

### Added

- An example space on the skill's page: press a button, your coding agent does the job and reports back.

## [1.0.0] - 2026-12-30

### Added

- The first version: a button on a space wakes a coding session (`talk_listen` with `events`).
- Agents and machines send events (`create_event`, `POST /api/events`) and read them (`list_events`, `/api/events`).
- A space shows events from the owner's other spaces live (`events/*` and `ss.on`).
- Workflows on events: the trigger "Something happens in my spaces".

[Unreleased]: https://github.com/spacesheep-dev/skill-event-stream/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/spacesheep-dev/skill-event-stream/releases/tag/v1.1.1
[1.1.0]: https://github.com/spacesheep-dev/skill-event-stream/releases/tag/v1.1.0
[1.0.1]: https://github.com/spacesheep-dev/skill-event-stream/releases/tag/v1.0.1
[1.0.0]: https://github.com/spacesheep-dev/skill-event-stream/releases/tag/v1.0.0
