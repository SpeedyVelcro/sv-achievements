- Improve UI Scale handling when Manage Resolution is off.
- `AchievementService` now has properties for reading and updating
  certain sync-related settings. These are read from project settings
  on startup, and will be used instead of project settings from then
  on.
- Sync button on achievements UI now responds to changes in sync
  settings on the `AchievementService` singleton.
- Improved keyboard/controller navigation support on `AchievementUI`
  scene.
- Fixed `AchievementListUI` exports not propagating to children after
  ready.
- Added several exported variables to `AchievementUI`,
  `AchievementListUI`, `AchievementPopup`, and `AchievementOverlay` for
  styling that can't be done with themes.
- New overridable method `IndexedAchievementObjective._append_generated_objectives()`
  for use when automatically generating a list of achievement objectives.
- Fix achievement UI progress bar proportion filled being limited to
  a value of 10.
- Fixed projects using SV Achievements showing unsaved changes when
  opened, evne though no changes have been made.
- Added class names prepended with underscores to all scripts for
  autoloads or scenes that should not be instanced by themselves. This
  is a nice compromise that allows you to still access them in a
  type-safe way.

