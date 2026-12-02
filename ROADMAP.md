# tbUI3 Roadmap

This is the unified product roadmap for tbUI3. It covers controls, IDE enhancements, design tools, themes and update management in one place. Priorities may evolve as development and testing continue; this roadmap is not a promise of dates or release versions.

## Near-term priorities

- [ ] Complete build verification and publish the approved 0.4.2.2 general-distribution preview, retaining the functionality of 0.4.2.1. Confirm both architectures and that the release appears in automatic update discovery.
- [ ] Complete acceptance of Classic, Hybrid and Ribbon, the four WinUI3 themes, startup cover, onboarding, keyboard access and DPI handling.
- [ ] Validate general and opt-in development update selection, including Developer mode, manual-install defaults, reminder persistence and correct installed/available version presentation.
- [ ] Validate required Welcome Wizard replay across skipped releases and normal upgrades.
- [ ] Verify upgrade, restore and recovery paths from public releases, including normal save/exit cancellation, multiple installations, protected forward updates and restart behavior. Initial publication, installation and discovery have been confirmed.
- [ ] Verify content-fitted updater window, recovery view, long release notes, toast presentation and native window behavior across supported themes and DPI settings.

## WinUI control library

- [ ] Complete Button behavior, styling, keyboard interaction, accessibility and designer persistence.
- [ ] Refine TabView and TabPage, including page management, overflow, keyboard interaction and design-time integration.
- [ ] Complete form/window theme integration, icon collection tooling and shared rendering foundations.
- [ ] Expand the control library to cover practical WinUI control families, including inputs, selection controls, navigation, layout, dialogs and feedback.
- [ ] Improve high-contrast support, accessibility, DPI handling and architecture compatibility.
- [ ] Validate control behavior and visual fidelity against WinUI references before declaring stable coverage.

## IDE experience and design tools

- [ ] Continue refining Classic, Hybrid and Ribbon toolbars across supported IDE versions and themes.
- [ ] Improve contextual design-time tooling and TabView/MultiPage authoring.
- [ ] Develop a Message Box Builder.
- [ ] Develop a visual Wizard Builder for creating editable twinBASIC forms and navigation.
- [ ] Refine optional IDE styling, responsiveness, keyboard access and compatibility with normal projects.

## Installation and updates

- [ ] Complete native acceptance of the implemented in-place update and intentional rollback workflows, including unavailable or modified restore points, interrupted rollback, shared components and compatible updater self-rollback.
- [ ] Explore independently verified protected-folder intentional rollback and historical-release retrieval when a retained restore point is unavailable.
- [ ] Consider an earlier warning when another IDE instance prevents a shared-component rollback.
- [ ] Add support for installing IDE versions alongside existing installations and archiving previous installations.
- [ ] Explore conservative installation discovery, organization and optional shortcut management.
- [ ] Evaluate distribution of independently installable components when appropriate.

## Longer-term goal

Deliver a cohesive, reliable WinUI experience for twinBASIC developers and their applications. The first stable release depends on completion of the planned control library and the applicable product acceptance requirements.

Completed work is recorded in the [changelog](CHANGELOG.md). Suggestions are welcome through [feature requests](https://github.com/tB-WinUI/tbUI3/issues/new?template=feature_request.md).
