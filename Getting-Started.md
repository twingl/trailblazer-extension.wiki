# Getting Started

Well done on finding your way here! Not long before your first pull request now.

First, though, you'll need to set up the extension on your machine.

## Requirements

- A computer!
  - We know this all works on OSX and Linux, but aren't too sure about Windows. If you have Windows and want to see if it works, let us know what's different about the setup process and we'll add it here
- Some software
  - Node 5.9 or newer (we use [nvm](https://github.com/twingl/trailblazer-wash/wiki/Using-NVM) to manage this)
  - npm 3.7 or newer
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
git clone git@github.com:yourgithubusername/trailblazer-wash.git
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

Visit [chrome://extensions](chrome://extensions) and turn on "developer mode" - this will allow you to load what's called an unpacked extension; the code you've just built.