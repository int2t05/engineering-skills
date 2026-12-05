# Material Design

Use [Material Design 3](https://m3.material.io/) and the documentation for the target platform when the project uses Material. For Android, start from the [Android design guides](https://developer.android.com/design/) and the project’s components.

| Concern | Application |
|---|---|
| Color | Use a semantic role and its corresponding foreground role. Test rendered pairs in supported schemes and states, including dynamic color where available. See [Android color guidance](https://developer.android.com/design/ui/mobile/guides/styles/color). |
| Typography | Use the component or platform roles for display, headings, body text and labels. Test larger system font settings and representative languages. |
| Elevation and shape | Choose surface roles that express containment, overlap or navigation. Check legibility and meaningful separation in light and dark schemes. |
| Interaction states | Start from the implemented component. Check focus, pressed, disabled and selection behavior for actual input methods. |

Material guidance can inform a web design without selecting a component library. [Material Web](https://github.com/material-components/material-web) identifies itself as being in maintenance mode. Check project requirements, current maintenance and component support before adopting it. For an existing project, validate against the version it ships and preserve its established behavior.
