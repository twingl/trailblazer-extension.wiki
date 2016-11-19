# Trailblazer's "Architecture"

## Domain concepts

Before we get into the code, some jargon:

### Assignment

This is the container to which browsing activity (Nodes) is attached.

As far as vernacular is concerned, it should be noted here that Assignment and Map essentially refer to the same construct, but from different contexts (and subsequently different boundaries regarding what they encompass).

When referring to it as an Assignment, this is usually from a context where the data model is being considered in some detail (e.g. interacting with the API). In these kinds of contexts it is often important to make the distinction between the Map as a whole (which encompasses the Assignment, its Nodes and often the User), and the Assignment component which acts as a container object for Nodes and a join model between a Project and a User. In the case where it is being referred to as a Map, it's less important to consider the intricacies of the data model, considering it as a 'sum of its parts' - often in the context of design and UI/UX.

### Node

This is the 'smallest' item in the data model, encompassing a visit to some web address in the context of an Assignment. It houses information about the site, as well as meta-data such as when the address was first visited. In future it may also house information such as return visits and time spent viewing/idle.

### Map/Trail

This is what the user sees when they view an assignment using Trailblazer's UI, i.e. it's the sum of an Assignment and all of its Nodes rendered in the graph layout.

## The extension

There are a few different logical parts of the extension:

- The background process
- The popup
- The trail UI
- The onboarding UI

The background process is by far the most complicated part of the extension (and currently the most in need of attention). It houses all of the logic around what browser events to monitor, how to record events, emitting events to UI listeners and the flux dispatcher (more on that later) - all of the plumbing that makes the extension function.

The UI - popup, trail, and onboarding - are all built with React (JSX), and *mostly* listen to data changes emitted by the background process so they can update their data.

### UI 

#### Popup

- `src/scripts/popup.jsx` the main entrypoint for the popup (webpack references this directly)
- `src/components/layouts/popup.jsx` the popup layout which manages the views
- `src/components/views/popup/` the individual views for the popup
- `src/style/popup.manifest.scss` the main stylesheet for the popup
- `src/markup/popup.html` the anchor for the app to be run (referenced in the extension manifest)

#### Tour

- `src/scripts/tour.jsx` the main entrypoint for the tour (webpack references this directly, also contains Route definitions)
- `src/components/layouts/tour.jsx` the tour layout (doesn't do much - React Router does most of the work)
- `src/components/views/tour/` the individual views for the tour
- `src/style/tour.manifest.scss` the main stylesheet for the tour
- `src/markup/tour.html` the anchor for the app to be run (linked to throughout the code)

#### Trail UI

- `src/scripts/main-ui.jsx` the main entrypoint for the UI (webpack references this directly, also contains Route definitions)
- `src/components/layouts/main-ui.jsx` the UI layout (doesn't do much - React Router does most of the work)
- `src/components/views/main-ui/` the individual views for the UI
- `src/style/main-ui.manifest.scss` the main stylesheet for the UI
- `src/markup/main-ui.html` the anchor for the app to be run (linked to throughout the code)

The Trail view itself warrants a little more explanation. The core of it is in the [Trail component (trail.js)](https://github.com/twingl/trailblazer-extension/blob/master/src/components/trail.js) which manages the layout of the graph. It's implemented using [ngraph](https://github.com/anvaka/ngraph), which has a very nice model for managing the graph data, and clear separation of concerns between the data structure, the layout algorithm, and the renderer (which is implemented in React + SVG here).

### Background Process

`src/scripts/background.js`

The background process is responsible for basically everything. When it starts up, it
- (If needed) creates the [IndexedDB stores](https://github.com/twingl/trailblazer-extension/blob/master/src/db.js) used to store all of the nodes and assignments locally
- Initializes the extension UI state (i.e. the browser action icon)
- Runs any update or install hooks that trigger from the extension lifecycle
- Instantiates the flux dispatcher and stores
  - It also does [some plumbing](https://github.com/twingl/trailblazer-extension/blob/master/src/scripts/background.js#L104) with chrome runtime messaging to ensure we can send events to listeners in any part of the extension, not just the same process, as well as handle queries to stores outside of the background process.
- Sets up listeners for all of the [Chrome events we care about](https://github.com/twingl/trailblazer-extension/blob/master/src/background/chrome-events.js)
- Set up listeners for certain Chrome events so we can inject a [content script](https://github.com/twingl/trailblazer-extension/blob/master/src/background/content-scripts.js) at an opportune time

The event handling is based on the Flux architecture, with Chrome events being at the heart of it. When tabs change, action creators are called and data flows through the system. If you open up the log of `background.js` and look at the output as you browse, that should paint a picture of what goes on.

There are some fundamental issues with the current implementation, however. It relies on action handlers emitting further actions (which undermines the value of Flux) so as a result the handling of these events and records is a mess, and it's unclear exactly what effect a certain action will have on the state of the extension.

> There are a lot of problems with the extension right now: its source is laid out inconsistently (it's confusing), there are too many actions being thrown around, the action handlers create other actions, and there are probably just too many actions to begin with.
> 
> I'm thinking of ways to improve this, piece by piece, and I'll put these out in the open as they come. If you have ideas on how this could be improved, please bring them up - discussion is definitely required around this one.
> -G