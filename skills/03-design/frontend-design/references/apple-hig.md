# Apple Human Interface Guidelines

Use HIG for native Apple UI and for understanding platform conventions. For web projects, keep browser semantics and WCAG as the implementation baseline.

| Design question | Apple source | What to verify |
|---|---|---|
| Which experience should lead? | [Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles) | Prioritize the main user task, then check consistency, clarity and control in the actual flow. |
| Which navigation, controls or input model fit? | [HIG platform and component index](https://developer.apple.com/design/human-interface-guidelines/) | Select the target platform and component. Check behavior with touch, pointer or keyboard as supported. |
| Will the layout adapt? | [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) | Check safe areas, resizing, orientation and reading direction where relevant. |
| Does type survive user settings? | [Typography](https://developer.apple.com/design/human-interface-guidelines/typography) | Prefer platform text styles where appropriate and test larger accessibility text sizes. |
| Are controls and feedback accessible? | [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) | Check target recommendations for the specific platform, VoiceOver, contrast and system accessibility settings. |
| Is a rendering material appropriate? | [Materials](https://developer.apple.com/design/human-interface-guidelines/materials) | Use the system material for its intended role on supported OS versions. Check legibility with representative content and accessibility settings. |

Open the linked topic and verify the current platform table before quoting a value. Keep units attached to values. Apple points, web CSS pixels and Android density-independent pixels belong to different guidance. Prefer system controls where their behavior meets the design. Record the platform, OS, input and settings used for each test, and distinguish simulator results from device or assistive-technology checks.
