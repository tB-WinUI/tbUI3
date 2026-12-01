# tbUI3 Changelog

A single user-facing history of tbUI3, covering the control library, IDE enhancements, themes, design tools and installation/update experience. Entries are organized by date or coordinated release milestone, not by separate component changelogs.

This initial summary records earlier development work. It does not imply that every feature has been released from this repository or has completed acceptance testing. Future published release entries will identify the corresponding downloadable release and its changes.

## December 1, 2026

### Development preview

- Added source-level support for distinguishing approved general-distribution releases from opt-in development builds.
- Added a development-build update preference and cumulative Welcome Wizard replay tracking, so required onboarding can be carried across skipped releases.
- Established this public home for downloads, product documentation and feedback. The [first development preview](https://github.com/tB-WinUI/tbUI3/releases/tag/tbUI3IDE-v0.4.0.34) was published and its initial installation and update check were confirmed.
- Published [development preview 0.4.0.35](https://github.com/tB-WinUI/tbUI3/releases/tag/tbUI3IDE-v0.4.0.35), with development-build opt-in exclusive to IDE Options and a version-only updater footer. Upgrade acceptance remains pending.
- The next development candidate simplifies the native updater title bar, retaining normal window controls while removing redundant title text and the fallback icon. Publication and visual acceptance are pending.

These changes are undergoing integration and acceptance. They are not yet a general-distribution release.

## November 2026

### IDE experience

- Expanded the IDE add-in with Classic, Hybrid and Ribbon toolbar layouts, task-oriented commands, Quick Access controls and contextual form-design tools.
- Refined WinUI 3 Light and Dark themes, optional IDE styling and support for the IDE's selected theme.
- Added experimental TabView/MultiPage designer integration for applicable projects while keeping ordinary IDE projects independent of the control library.
- Improved startup sequencing and workspace readiness, including first-run Welcome presentation.

### Installation and updates

- Introduced the integrated Welcome Wizard and bundled resource provisioning for the IDE add-in.
- Implemented an update manager for supported twinBASIC IDE and tbUI3 releases, including release review, update notifications, installation consent, progress and recovery.
- Refined update notifications, reminder controls, component release notes and theme-aware presentation.
- Added verification and rollback safeguards for supported update operations.

### Control library

- Continued development of reusable controls, shared rendering and theme integration.
- Refined TabView/TabPage rendering and designer-related behavior, including a correction for visible repaint flicker.

## October 2026

### Control library foundations

- Established the WinUI control-family design and fidelity goals.
- Developed initial window/form theme integration, button and icon infrastructure.
- Added theme and accent handling, shared icon selection, icon resources and early designer property pages.
- Continued work on TabView, TabPage and reusable rendering foundations.

## Release information

See [Releases](https://github.com/tB-WinUI/tbUI3/releases) for available packages, release-specific compatibility and known limitations. See the [roadmap](ROADMAP.md) for remaining work.
