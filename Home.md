Welcome to the DSChaosMod wiki!

You can navigate to pages covering more specific topics via the sidebar.

## Creating Your Branch

Moving forward, all changes will be done by branching off of `main` and naming your branch after the feature you are adding or bug you are fixing. Ideally, this matches the name of an issue on the feature or bug, if there isn't one, you should probably open one first and assign yourself to it to let others know it exists and is being worked on. 

A valid branch might look something like `gwyndolin/14-loading-state` if your username is `gwyndolin` and you're contributing to addressing issue #14 for a `Loading State` feature.

Thus, you should follow the following steps:
- `git checkout main` and `git pull` to get the latest changes
- `git checkout -b your-name/issue#-issue-title` or for this example, `git checkout -b gwyndolin/14-loading-state` to checkout your new branch

In the case of no existing issue opened for your branch, or in a case where it might not make sense to open a new issue, simply exclude the issue number from both the branch and PR.

## Submitting a Pull Request

PRs, likewise, should be named after the feature. Using the previous branch and corresponding issue for example, a valid PR title might be `[14] Loading State`. Inside that PR, please make sure to link back to the issue or issues being resolved, and provide a brief description of the changes being made as well as the motivation for those changes.

## Project Structure

The repository is broken up into two major parts, with much of the logic being handled by the server portion.

- **TwitchVotingOverlay** containing an html file with some basic styling meant to be used as a browser source. In the scripts for this html file is the logic for interacting with the server part over websockets.
- **TwitchVotingServer** containing many different handlers that work alongside one another, offering a websocket server that transmits messages to the overlay for display. Inside this server are:
  - **Bots** containing the base logic for bots such as one for Twitch. As of this writing, the only bot in there is the Twitch bot. Any future platforms such as YouTube or the like should get one under here.
  - **ChaosHandler** which handles the memory editing portion of the application. Effects are performed by reading/writing to the game's memory via the pymem package.
  - **ConfigHandler** for reading/writing to config files for the app, such as user settings for the effects and Twitch integration settings.
  - **ServerGUI**, containing the files relating the the application's user interface.
  - **VotingHandler** which handles the actual logic pertaining to the voting state.
  - **WebsocketHandler** for handling logic as it pertains to the websocket server.
  
All of these parts rely on one another in one way or another, and communicate with each other's modules asynchronously.

I recommended starting with reading the `server.py` file to see at a base level how these different parts are able to access one another.

