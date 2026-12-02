# MifSpecialClientMarker

[![CCgather: #9 worldwide, December 2026](https://img.shields.io/badge/CCgather-%239%20worldwide%20%C2%B7%20Dec%202026-7C4DEB?style=flat-square&labelColor=1a1038)](https://ccgather.com/leaderboard?u=mifsopo1)

Marks special clients with a ring, badge and box overlay in Drug Dealer Simulator 2.

A mod for **Drug Dealer Simulator 2**, built with the
[DDS2 Cooked Editor SDK](https://github.com/631Brando/DDS2_CookedEditorSDK_GameProject).

## Download

Grab the latest build from [Releases](../../releases).

## Installing

Easiest way is the [DDS2 Mod Manager](https://github.com/631Brando/DDS2ModManager) - it
installs the mod, checks it against your other mods for conflicts, and tells you when a new
version of this one is out.

By hand, extract the release into:

```
DrugDealerSimulator2\Content\Paks\LogicMods\SpecialClientMarker\
```

You will also need [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (experimental build) for
logic mods to load at all.

## Automatic updates

This mod publishes its update address, so the DDS2 Mod Manager can spot new releases without
anyone having to check manually. It reads a `ModUpdateUrl` variable off the mod's
`ModActor`, pointing here:

```
ModUpdateUrl = https://github.com/mifsopo1/MifSpecialClientMarker
```

Updates come from this repository rather than through Nexus, which means they have not been
through Nexus's virus scanning. The manager always shows you where an update came from and
what changed before downloading anything, and never installs silently unless you have
explicitly marked the author as trusted.

## Source

The source assets are kept in a separate private repository. This repo hosts the built mod
and its changelog.

## Issues

Found a bug, or a conflict with another mod? [Open an issue](../../issues).
