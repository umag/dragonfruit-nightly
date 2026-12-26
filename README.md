# dragonfruit-nightly

Unofficial macOS Intel builds of the `dev` branch of
[DragonFruit](https://github.com/Open-Resin-Alliance/DragonFruit) (AGPL-3.0).

Download: [`dev-latest`](../../releases/tag/dev-latest). Each release links the
exact source commit.

The app is signed ad hoc, not notarized. After copying it to Applications:

    xattr -dr com.apple.quarantine /Applications/DragonFruit.app

A workflow checks upstream hourly and builds when `dev` has moved. `.version`
holds the last published commit.
