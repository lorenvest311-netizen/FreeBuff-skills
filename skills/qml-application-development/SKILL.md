---
name: qml-application-development
description: "Build Linux desktop graphical apps and settings interfaces with Qt and QML, including native UI, dashboards, settings pages and reusable components. Use for any Qt/QML application work."
---

# Qt and QML Application Development

## Purpose
Write Qt/QML desktop applications that are fast, accessible, and look designed. This skill covers structure, state, styling, and testing for any Qt project.

## When to use
- A new QML app, settings page, dashboard, or widget.
- Wiring QML to C++ or Python backends.
- Fixing performance, layout, or binding problems in QML.

## Project structure
- Keep QML files in a module folder with `qmldir`. Register types properly instead of loading loose files by path.
- Separate UI (QML) from logic (C++ or Python). Expose only narrow, typed objects to QML.
- One component per file. Small, focused components beat one large screen.
- Use `QtQuick`, `QtQuick.Controls`, `QtQuick.Layouts`, and `Kirigami` where it fits Plasma.

## State and data
- Use models (`ListModel`, `QAbstractListModel`) for lists. Never build long lists of items by hand.
- Use `required property` for component inputs.
- Avoid binding loops: never have two bindings depend on each other.
- Avoid heavy work in bindings or in `Component.onCompleted`. Move it to the backend or run it asynchronously.
- Persist settings through a backend or a config object, not by writing files from QML.

## Layout and sizing
- Use layouts (`RowLayout`, `ColumnLayout`, `GridLayout`) and anchors with intent.
- Set `Layout.fillWidth`, `Layout.minimumWidth`, and `preferredWidth` so windows can resize cleanly.
- Test at small and large window sizes and at several scale factors.
- Do not hardcode pixel sizes for text; use theme font sizes.

## Styling and accessibility
- Use one theme source: a Qt style, Kirigami/KDE tokens, or your own token singleton. No scattered hex colours across files.
- Meet contrast requirements and support keyboard focus and tab order.
- Add `Accessible.name` and `Accessible.role` to interactive items that have no visible label.
- Respect reduced motion and system animations.
- Give every interactive control hover, pressed, focused, and disabled states.

## Performance
- Keep item counts low. Use `Loader` for heavy parts that appear on demand.
- Avoid `ShaderEffect` and blur unless measured and needed.
- Use `qsTr()` for user-facing text.

## Testing
- `qmltestrunner` for component tests with `TestCase`.
- Run the real app in a VM or with a virtual display (`QT_QPA_PLATFORM=offscreen` or Wayland in a VM) and take screenshots.
- Check console output for QML warnings (binding errors, missing types). Warnings are bugs.
- Run with `QML_DISABLE_DISK_CACHE=1` while debugging so stale caches do not hide issues.

## Deliverables
Source, component tests or a recorded manual test, screenshots at key sizes, and a note of any warnings left and why.
