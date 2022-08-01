# Goal
This document guides you through building and running the Nine Chronicles launcher (a.k.a. 9c-launcher) with the game on your own computer from scratch.  
We hope you to easily start participating and/or contribute to NineChronicles from here.

# Instructions

## 1. Environment
- Windows 10 or 11 is recommended
- Linux/macOS also works, but the compatibility is not guaranteed.
  - Also, Apple Silicon devices won't be able to launch the game itself.

## 2. Requirements
- Node.js
  - v16 is recommended.
- yarn

## 3. Prepare repository

```bash
git clone -c core.symlinks=true https://github.com/planetarium/9c-launcher --recursive
cd 9c-launcher
git checkout main # In case you're contributing, skip this
git pull
git submodule update --recursive
yarn install
```

## 4. Build 9c-launcher
```bash
yarn build-headless && yarn bundle-player
curl https://download.nine-chronicles.com/9c-launcher-config.json -o dist/config.json
```

The last command downloads the latest configuration of the mainnet, which allows you to use it just like a released launcher.

## 5. Config and run 9c-launcher
```shell
curl https://download.nine-chronicles.com/9c-launcher-config.json -o dist/config.json
yarn codegen
yarn dev
```

# Troubleshooting
## `yarn bundle-player` does not work
## `yarn dev` exits with 0
Close your existing launcher instance. You may need to find them in the Task Manager to kill it.

# References
- [README](https://github.com/planetarium/9c-launcher/blob/main/README.md)
  - [Korean](https://github.com/planetarium/9c-launcher/blob/main/README.ko.md)