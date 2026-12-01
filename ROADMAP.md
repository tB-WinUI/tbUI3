# tbUI3 Roadmap

This is the unified product roadmap for tbUI3. It covers controls, IDE enhancements, design tools, themes and update management in one place. Priorities may evolve as development and testing continue; this roadmap is not a promise of dates or release versions.

## Near-term priorities

- [ ] Complete acceptance of the IDE add-in's toolbar layouts, theme integration, startup behavior and onboarding.
- [ ] Validate general-distribution and opt-in development update selection, notifications, installation, rollback and recovery.
- [ ] Validate required Welcome Wizard replay across skipped releases and normal upgrades.
- [ ] Complete automatic upgrade and recovery acceptance from the public release repository. Initial publication, one-time installation and discovery have been confirmed. Verify that development-build opt-in is managed only in IDE Options and that the updater uses a version-only footer and minimal native title bar while retaining normal window behavior.
- [ ] Prepare the first approved general-distribution prerelease of the IDE add-in, independently of the unfinished control library.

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

- [ ] Complete the initial verified update workflow, including safe in-place installation and recovery.
- [ ] Add support for installing IDE versions alongside existing installations and archiving previous installations.
- [ ] Explore conservative installation discovery, organization and optional shortcut management.
- [ ] Evaluate distribution of independently installable components when appropriate.

## Longer-term goal

Deliver a cohesive, reliable WinUI experience for twinBASIC developers and their applications. The first stable release depends on completion of the planned control library and the applicable product acceptance requirements.

Completed work is recorded in the [changelog](CHANGELOG.md). Suggestions are welcome through [feature requests](https://github.com/tB-WinUI/tbUI3/issues/new?template=feature_request.md).
