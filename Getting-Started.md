# Goal
This document guides you through building and running the Nine Chronicles launcher (a.k.a. 9c-launcher) with the game on your own computer from scratch.  
Following this guide, you can play NineChronicles with launcher which is connected to mainnet and works like released launcher.  
We hope you can easily start participating and/or contributing NineChronicles from here.

# Instructions

## 1. Environment
- Windows 10 or 11 is recommended.
- Linux/macOS also works, but the compatibility is not guaranteed.
  - Also, Apple Silicon devices won't be able to launch the game itself.

## 2. Requirements
- [Node.js](https://nodejs.org/)
  - LTS version is recommended. (In Aug. 2022, v16 is recommended)
- [yarn](https://yarnpkg.com/)
- .NET
  - [.NET 6](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
  - [.NET Core 3.1](https://dotnet.microsoft.com/en-us/download/dotnet/3.1)

## 3. Prepare repository
In this chapter, you will get NineChronicles soruce code and install required packages to build project.
```bash
git clone -c core.symlinks=true https://github.com/planetarium/9c-launcher --recursive
cd 9c-launcher
git checkout main  # In case you're contributing, skip this
git pull
git submodule update --recursive
yarn install
```

## 4. Build 9c-launcher
In this chapter, you will build 9c-launcher with loading included projects, NineChronicles and Headless.
```bash
yarn build-headless && yarn bundle-player
```
- `yarn build-headless`
  - This builds NineChronicles Headless server.
- `yarn bundle-player`
  - This downloads latest version of NineChronicles Unity client form bundle storage(Amazon S3).

## 5. Config and run 9c-launcher
In this chapter, you'll config launcher and run the game.
```shell
curl https://download.nine-chronicles.com/9c-launcher-config.json -o dist/config.json
yarn codegen
yarn dev
# Press `Ctrl + C` on terminal to shut down the launcher
```
- `curl ... dist/config.json`
  - Downloads the latest configuration of the mainnet, which allows you to use it just like a released launcher.
- `yarn codegen`
  - Generates graphQL code from defined schema.

**That's it! Enjoy the game with your own launcher! 🎮**

---

# Troubleshooting
1. `yarn bundle-player` does not work
  - Most in case, it's because new version of NineChronicles Unity cient is not built and uploaded to S3 yet.
  - To resolve this, just wait for a while to CI to build and upload NineChronicles Unity client. 
2. `yarn dev` command exits with 0 (`yarn start exited with code 0`)
  - If you close the launcher on your taskbar not terminal, this could be happen when you run `yarn dev` again.
  - To resolve this:
    1. Press `Ctrl + Alt + Del` and access to `Task manager`.
    2. See details in `Process` tab, you can find the living `Electron` app.
    3. Manually kill those living processes.
    4. The `yarn dev` will work.
      - Please remember, use `Ctrl + C` to finish launcher.
Close your existing launcher instance. You may need to find them in the Task Manager to kill it.

# References
- [README](https://github.com/planetarium/9c-launcher/blob/main/README.md)
  - [Korean](https://github.com/planetarium/9c-launcher/blob/main/README.ko.md)