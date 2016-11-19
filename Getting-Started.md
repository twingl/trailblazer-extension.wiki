# Getting Started

Well done on finding your way here! Not long before your first pull request now.

First, though, you'll need to set up the extension on your machine.

## Requirements

- A computer!
  - We know this all works on OSX and Linux, but aren't too sure about Windows. If you have Windows and want to see if it works, let us know what's different about the setup process and we'll add it here
- Some software
  - Node 5.9 or newer (we use [nvm](https://github.com/twingl/trailblazer-wash/wiki/Using-NVM) to manage this)
  - npm 3.7 or newer
  - [EditorConfig plugin](http://editorconfig.org/) added to your editor of choice
- A GitHub account
- A Trailblazer account (make sure you can sign in and [view the developer console](https://app.trailblazer.io/oauth/applications))

## Let's do it

### Create an OAuth Application

Start by [creating a new set of credentials](https://app.trailblazer.io/oauth/applications/new) on the Trailblazer Developer Console.

Name it anything you want, and use `urn:ietf:wg:oauth:2.0:oob` as the redirect URI for now (we'll add one later that lets the Chrome Extension sign in).

Once you've created that, you'll be able to see some details about the application, specifically a `Client ID` and `Secret` - we will need the `Client ID` later on, so leave the tab open.

### Get the code

Make sure you're signed in to GitHub, and start by forking this repository.

Then you'll want to clone your copy of the code by running the following command in a terminal (or use the [GitHub git client](https://desktop.github.com/)):

```sh
git clone https://github.com/yourgithubusername/trailblazer-extension.git
```

That will create a directory `trailblazer-wash`, and pull down all of the history of the project into it (which might take a while depending on the speed of your internet connection. Coffee passes the time well :sparkles: :coffee: :sparkles:)

When that's done, install all of software necessary to build the extension. Fortunately, this is simple:

```sh
npm install
```

### Set up your development copy

Now that the code is on your machine, it's time to create a configuration for it. Remember when you created that OAuth application earlier? Now you need to put it, along with some other information, into a file called `.env` in the top level folder of the repo.

The file should look like this (`anciqira37cmr3wnig8cargkrgu3cakmu3aci` is a fake, example client ID):

```conf
# .env
CLIENT_ID=anciqira37cmr3wnig8cargkrgu3cakmu3aci
API_HOST=https://app.trailblazer.io
LOGGING_ENABLED=true
```

Save that, and build the extension for the first time:

```sh
npm run build
```

That command should take anywhere between 3 seconds and a minute to finish (really depends on your computer), but when it's done the extension has been built. Check and see what's in the `build/` directory if you're curious.

### Load the extension in Chrome

Visit [chrome://extensions](chrome://extensions) and turn on "developer mode" (this is a check box up the top of the page). Turning this on will give you the option to "Load unpacked extension...", letting you pick a folder on your computer and loading it into Chrome as an extension.

Do this now: click the button and navigate to your copy of the extension. You should choose the base project directory - the one that contains `manifest.json` (this is the file that Chrome checks for when attempting to load extensions like this).

![Trailblazer Extensions entry](http://static.twin.gl/trailblazer-wash/img/extensions-listing.png)

Once you've loaded the unpacked extension, your extensions list should include an entry for Trailblazer like the screenshot above. It will also open the onboarding interface immediately (something that is designed to happen when the extension is installed) - that means it's working, but we aren't quite done setting it up yet. If you try and sign in, the API won't let you and instead will show an error about authentication failing. This is normal: we haven't yet told the API about this copy of the extension.

Go back to the [Trailblazer Developer console](https://api.trailblazer.io/oauth/applications) and click 'Details' on the application you created before (where you got `Client ID` from).

Down the bottom of the page, click the 'Edit' button. In the text field for 'Redirect URIs', we need to add a special link so that the API will give us back the required information to sign in.

This link looks like this:

```
https://YOUR_EXTENSION_ID_FROM_CHROME.chromiumapp.org/
```

The Extension ID is visible in <chrome://extensions/> - in the screenshot above, the ID is highlighted, so that redirect URI would look like `https://imjkblmgiimaaaaffoojepkpeocejghb.chromiumapp.org/`

Don't just copy the one in this guide, though - it's different for every browser, so copy the ID from your browser and form the link from that.

Once you've done that, hit save and then you should be able to sign in to the extension.

---

That's it - you're set up. Now you can start making changes.

## Next steps

Check out the [extension architecture](https://github.com/twingl/trailblazer-extension/wiki/Extension-Architecture) page and see where certain parts of the app are located