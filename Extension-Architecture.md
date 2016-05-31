# Trailblazer's Architecture

There are a few different logical parts of the extension:

- The background process
- The popup
- The trail UI
- The onboarding UI

The background process is by far the most complicated part of the extension (and currently the most in need of attention). It houses all of the logic around what browser events to monitor, how to record events, emitting events to UI listeners and the flux dispatcher (more on that later) - all of the plumbing that makes the extension function.

The UI - popup, trail, and onboarding - are all built with React (JSX), and *mostly* listen to data changes emitted by the background process so they can update their data.

## UI 

### Popup

- `src/scripts/popup.jsx` the main entrypoint for the popup (webpack references this directly)
- `src/components/layouts/popup.jsx` the popup layout which manages the views
- `src/components/views/popup/` the individual views for the popup
- `src/style/popup.manifest.scss` the main stylesheet for the popup
- `src/markup/popup.html` the anchor for the app to be run (referenced in the extension manifest)

### Tour

- `src/scripts/tour.jsx` the main entrypoint for the tour (webpack references this directly, also contains Route definitions)
- `src/components/layouts/tour.jsx` the tour layout (doesn't do much - React Router does most of the work)
- `src/components/views/tour/` the individual views for the tour
- `src/style/tour.manifest.scss` the main stylesheet for the tour
- `src/markup/tour.html` the anchor for the app to be run (linked to throughout the code)

### Trail UI

- `src/scripts/main-ui.jsx` the main entrypoint for the UI (webpack references this directly, also contains Route definitions)
- `src/components/layouts/main-ui.jsx` the UI layout (doesn't do much - React Router does most of the work)
- `src/components/views/main-ui/` the individual views for the UI
- `src/style/main-ui.manifest.scss` the main stylesheet for the UI
- `src/markup/main-ui.html` the anchor for the app to be run (linked to throughout the code)