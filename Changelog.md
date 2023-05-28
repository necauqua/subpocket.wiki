All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog], and this project uses the [Forge versioning scheme].

Dates in this file are in [Holocene Calendar] because it is amazing, logical, and I want more people to know about it.

## [[[v1.19-9.0.0.1](https://github.com/necauqua/subpocket/releases/v1.19-9.0.0.1)]] 12023-05-28
### Changed
  - This version has the correct metadata indicating it only works with 1.19.3 and 1.19.4

## [[[v1.19.2-10.0.0.0](https://github.com/necauqua/subpocket/releases/v1.19.2-10.0.0.0)]] 12023-05-28
### Fixed
  - Both Minecraft and Forge decided that 1.19.3 is a new major version and changed a few APIs, causing the version of subpocket for 1.19.3 to crash on 1.19.2.. Releasing a separate fixed version. ([#6](https://github.com/necauqua/subpocket/issues/6))

## [[[v1.19-9.0.0.0](https://github.com/necauqua/subpocket/releases/v1.19-9.0.0.0)]] 12023-01-20
### Changed
  - Updated the mod to the 1.19.3 minecraft version

## [[[v1.18-8.0.1.1](https://github.com/necauqua/subpocket/releases/v1.18-8.0.1.1)]] 12023-01-11
### Added
  - Prevent crashes when modded items do weird stuff in their rendering, add nice gui widget for detecting and reporting that
  - Support for Public Gui Announcement
  - Profiling info for the subpocket screen rendering
### Fixed
  - Fix a minor issue with GUI registration potentially causing bugs when lots of mods are installed
  - Crash when trying to pixel-pick a backpack from Sophisticated Backpacks ([#4](https://github.com/necauqua/subpocket/issues/4))
  - A rendering crash caused by some (unknown) modded item

## [[[v1.18-8.0.1.0](https://github.com/necauqua/subpocket/releases/v1.18-8.0.1.0)]] 12021-12-14
### Added
  - Now subspatial key breaks blocks at the same speed even in creative! :D
### Changed
  - Rewrote cringe JS transformer to mixins which are more stable at this point
### Fixed
  - Items dropping when broken by the key on 1.18.1

## [[[v1.18-8.0.0.0](https://github.com/necauqua/subpocket/releases/v1.18-8.0.0.0)]] 12021-11-30
### Changed
  - Updated the mod to 1.18 version of the game

## [[[v1.17-7.0.0.1](https://github.com/necauqua/subpocket/releases/v1.17-7.0.0.1)]] 12021-10-24
### Fixed
  - Fix the `/give` command creating a fake subspatial key item

## [[[v1.17-7.0.0.0](https://github.com/necauqua/subpocket/releases/v1.17-7.0.0.0)]] 12021-10-20
### Added
  - A few display options in the client config
  - A little menu that shows when holding Tab to change most of above display options in-game
### Changed
  - The mod was updated to 1.17 versions of Minecraft
  - `disable_pixel_picking` config was changed, see the 'added' section
  - The pixel picking was rewritten to shaders, nothing should change but this works better
  - The API was revisited a little - if anyone ever used it this would break your code!
### Fixed
  - If an item gets added while being dragged (by a command or something) the drag is no longer bugged.
  - Due to a lot of rewrites and code improvements, some other potential minor issues might've been fixed

## [[[v1.16-6.0.0.3](https://github.com/necauqua/subpocket/releases/v1.16-6.0.0.3)]] 12021-10-19
### Changed
  - The default value of subspatial_key_no_despawn now defaults to false (always should've been)
### Fixed
  - The subpocket command was registered incorrectly and might have been disappearing after resource reload because of that, fixed
  - Added correct mod metadata for the Forge and Minecraft dependencies

## [[[v1.16-6.0.0.2](https://github.com/necauqua/subpocket/releases/v1.16-6.0.0.2)]] 12021-02-06
### Fixed
  - Config updates might have had performance issues if in a running a big modpack

## [[[v1.16-6.0.0.1](https://github.com/necauqua/subpocket/releases/v1.16-6.0.0.1)]] 12021-01-02
### Fixed
  - Subpocket activation required that you break ender chest while NOT being in the End (and also due to other check being correct it was fast and didn't hurt you), instead of how it should be, it was a bug

## [[[v1.16-6.0.0.0](https://github.com/necauqua/subpocket/releases/v1.16-6.0.0.0)]] 12020-12-29
### Changed
  - Updated the mod to Minecraft 1.16.4
### Fixed
  - Harmless config-related crash when the server finishes shutting down

## [[[v1.15-5.0.0.1](https://github.com/necauqua/subpocket/releases/v1.15-5.0.0.1)]] 12020-12-28
### Fixed
  - Picking transparent items (like stained glass)
  - Picking items that have tile entity rendering (chests and such)
  - Picking just breaking when there is more than 32 item types (1.15 rendering regression)

## [[[v1.15-5.0.0.0](https://github.com/necauqua/subpocket/releases/v1.15-5.0.0.0)]] 12020-12-28
### Changed
  - Updated to Minecraft 1.15.2
  - The subspatial key now also does not trigger block left click event - meaning it can break things like the dragon egg

## [[[v1.14-4.0.0.0](https://github.com/necauqua/subpocket/releases/v1.14-4.0.0.0)]] 12020-12-27
### Changed
  - Updated to work with 1.14 minecraft versions
### Fixed
  - Potential random crash at world loading related to configs
  - Proper mod logo (the 1.13 one was not displayed by Forge anyway)

## [[[v1.13-3.0.0.0](https://github.com/necauqua/subpocket/releases/v1.13-3.0.0.0)]] 12020-12-22
### Added
  - Now you can disable subspatial key item no-despawn behavior through config
### Changed
  - Updated to the 1.13 Minecraft versions
  - Utilizing the new minecraft command system
  - Now the count argument in commands accepts legend suffixes
  - The subspatial key item is even more weird (floats and doesn't rotate)
### Fixed
  - The configs are now properly synced with the new Forge config system

## [[[v1.12-2.0.0.1](https://github.com/necauqua/subpocket/releases/v1.12-2.0.0.1)]] 12020-12-17
### Fixed
  - Broken localization for the blocked ender chest popup
  - A typo in the description of the `/subpocket lock` command
  - Forge always thinking that this mod needs to be updated (broken version string)
  - Subspatial key not looking activated when reopening single-player world

## [[[v1.12-2.0.0.0](https://github.com/necauqua/subpocket/releases/v1.12-2.0.0.0)]] 12020-12-01
### Added
  - A subspatial key item, it's cool
### Changed
  - Completely changed how the subpocket is obtained and opened, read updated mod description for details
  - A new versioning scheme is used
### Fixed
  - Now supports up to 16 777 215 item types (theoretical maximum)


## [[[1.0.2](https://github.com/necauqua/subpocket/tree/54cb8d17b94face01369ddb814a3505e944fccb7)]] 12017-08-28
### Changed
  - Now this can run on both 1.12 and 1.12.1
### Fixed
  - Fix ender chests being always blocked in creative
  - Fix 'help', 'show' and 'get' subcommands requiring op to run ([#2](https://github.com/necauqua/subpocket/issues/2))

## [[[1.0.1](https://github.com/necauqua/subpocket/tree/64e9799ace1f255dd1fb10ab123b7fb6e0081116)]] 12017-08-26
### Changed
  - Update for 1.12.1

## [[[1.0.0](https://github.com/necauqua/subpocket/tree/d7863060181a265b707db7848d68b9c583cacbc5)]] 12017-08-26
### Added
  - The first release

[Forge versioning scheme]: https://mcforge.readthedocs.io/en/latest/conventions/versioning/ "Forge versioning scheme"
[Keep a Changelog]: https://keepachangelog.com/en/1.0.0/ "Keep a Changelog"
[Holocene Calendar]: https://en.wikipedia.org/wiki/Holocene_calendar "Holocene Calendar"
