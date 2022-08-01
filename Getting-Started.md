# Goal
This document guides you to build and run NineChronicles launcher(a.k.a. 9c-launcher) with NineChronicles game on your own computer from scratch.  
We hope you to easily start participate and/or contribute to NineChronicles from here.

# Instructions

## 1. Environment
- Windows 10 or 11

## 2. Requirements
- Node.js
  - Latest LTS version recommended
- yarn

## 3. Prepare repository
```shell
git clone -c core.symlinks=true https://github.com/planetarium/9c-launcher --recursive
cd 9c-launcher
git checkout main
git pull
git submodule update --recursive
yarn install
```

## 4. Build 9c-launcher
```shell
yarn build
yarn build-headless
yarn bundle-player
```

## 5. Config and run 9c-launcher
```shell
curl https://download.nine-chronicles.com/9c-launcher-config.json -o dist/config.json
yarn codegen
yarn dev
```

# Troubleshooting
1. `yarn bundle-player` does not work
2. `yarn dev` exits with

# References
- [README](https://github.com/planetarium/9c-launcher/blob/main/README.md)
  - [Korean](https://github.com/planetarium/9c-launcher/blob/main/README.ko.md)