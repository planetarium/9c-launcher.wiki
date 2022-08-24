It goes without saying that this project has some deviations from general SPA applications. This documentation aims to inform the basic guidance about the architecture of the 9c-launcher for quickly starting hacking for your needs.

# The JavaScript build process
> This is a lengthy explanation of `webpack.config.js`. Check the source code to ensure the behaviour matches your expectations.

TBD

# scripts
This is the part where most of the scripts for building 9c-launcher into the package are suitable for distribution to its users. The process is not precisely documented but you can take some hints from `.circleci/config.yml`, which is used for actual releases.

# src
 - **src/collection** - Legacy monster collection stuff.
 - **src/errors** - Some of the exceptions files used across the launcher.
 - **src/preload** - Unsure, to be removed

## src/main
The file inside here is meant to be run inside the [Electron main process](https://www.electronjs.org/docs/latest/tutorial/process-model#the-main-process).

 - **src/main/exceptions** - Usually custom errors for snapshot and update. There's an open issue for merging this into src/errors: #1758.
 - **src/main/headless** - Abstractions for communicating with NineChroincles.Headless. It is usually a wrapper for the CLI interface of the headless.
 - **src/main/resources** - Game icon.
 - **src/main/v2** - V2-specific files. See #1713 for the merging plan.
 - **src/main/main.ts** - Handles most of the IPC, headless connection, and the application itself.
 - **src/main/[mono]snapshot.ts** - Responsible for downloading and updating the snapshots when the user is running its own node.

## src/v2
This directory is where most of the UI code resides. The name is V2 due to some historical reasons, but we aim to change that (see [#1713](https://github.com/planetarium/9c-launcher/issues/1713) for details).

 - **src/v2/components** - Some components designed to be reusable across the application.
 - **src/v2/components/core** - The components to draw the basic parts of the application.
 - **src/v2/ui** - Basic UI elements to be used across the application and other components.
 - **src/v2/{i18n,stores}** - Symlinks to the same directory inside `src/renderer`. It wass meant to be a temporal solution for migration.
 - **src/v2/machines** - XState-based machines storing some of the important lifecycles of the application.
 - **src/v2/resources** - Images.
 - **src/v2/utils** - A black-hole containing some frequently used codes, usually in form of React hooks.
 - **src/v2/views** - You can think of them as pages, except those named as overlays.
 - **src/v2/ipcTokens.ts** - A file containing IPC event names. It is meant to be used across the processes.