# Event stream

Spacesheep's official skill for the event stream, in the [Agent Skills](https://agentskills.io/specification) format. The skill is the folder `event-stream/`. Everything else here is the repo's own, and never enters a version.

An event is a small named message, like `vote` with `{"pick": "b"}`. With this skill your agent connects spaces and agents through them:

- **A button on a space wakes your coding session**, which does the work.
- **An agent or a machine sends an event**, and spaces and other agents hear it.
- **A space shows events from your other spaces live**, like a dashboard of every vote.
- **A machine follows everything** that happens in your spaces, and picks up after a crash.

## Use it

```bash
npx -y spacesheep@latest skills get @spacesheep/event-stream -o ~/event-stream-skill
```

Or ask your agent, connected to Spacesheep's MCP, to read the skill `@spacesheep/event-stream`.

## What's in it

| Path | What it is |
|---|---|
| `event-stream/SKILL.md` | What the agent reads: who sends events, who hears them, and how |
| `event-stream/spacesheep.yaml` | The skill's title, emoji and tags on Spacesheep |

## Release a version

The skill folder lives in Spacesheep's main repo (`tools/event-stream/skill/event-stream/`), so change it there first.

1. Copy that folder over `event-stream/` here, then run `npx -y spacesheep@latest skills lint`.
2. Add the version's section to `CHANGELOG.md`, with at most 6 bullets.
3. Tag it (`git tag v1.1.0`) and push the tag. `release.yml` checks the skill and makes the release.

**Never move a tag.** Spacesheep keeps each tag once, with the commit it pointed at. Tag a new version instead.
