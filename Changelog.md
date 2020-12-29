## [1.16-6.0.0.0] 12020-12-29
### Changed
  - Updated the mod to Minecraft 1.16.4
### Fixed
  - Harmless config-related crash when the server finishes shutting down

## [1.15-5.0.0.1] 12020-12-29
### Fixed
  - Picking transparent items (like stained glass)
  - Picking items that have tile entity rendering (chests and such)
  - Picking just breaking when there is more than 32 item types (1.15 rendering regression)

## [1.15-5.0.0.0] 12020-12-28
### Changed
  - Updated to Minecraft 1.15.2
  - The subspatial key now also does not trigger block left click event - meaning it can break things like the dragon egg

## [1.14-4.0.0.0] 12020-12-27
### Changed
  - Updated to work with 1.14 minecraft versions
### Fixed
  - Potential random crash at world loading related to configs
  - Proper mod logo (the 1.13 one was not displayed by Forge anyway)

## [1.13-3.0.0.0] 12020-12-27
### Added
  - Now you can disable subspatial key item no-despawn behavior through config
### Changed
  - Updated to the 1.13 Minecraft versions
  - Utilizing the new minecraft command system
  - Now the count argument in commands accepts legend suffixes
  - The subspatial key item is even more weird (floats and doesn't rotate)
### Fixed
  - The configs are now properly synced with the new Forge config system

## [1.12-2.0.0.1] 12020-12-18
### Fixed
  - Broken localization for the blocked ender chest popup
  - A typo in the description of the `/subpocket lock` command
  - Forge always thinking that this mod needs to be updated (broken version string)
  - Subspatial key not looking activated when reopening single-player world

## [1.12-2.0.0.0] 12020-12-12
### Added
  - A subspatial key item, it's cool
### Changed
  - Completely changed how the subpocket is obtained and opened, read updated mod description for details
  - A new versioning scheme is used
### Fixed
  - Now supports up to 16 777 215 item types (theoretical maximum)
