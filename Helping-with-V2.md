NOTE: This is somewhat out of date

# Introduction

Version 2 of Wails is a huge forward step for the project and aims to make Wails more of an Electron clone - as well as the usual main window, you have the ability to create Application Menus, Context Menus, Dialogs, Tray Menus (those things in the menu/taskbar), Notifications as well as a wealth of window controls (size restrictions, centre, place, etc). There are also platform specific helpers such as "Start at Login" on Mac. This level of functionality is no small undertaking! [xbar](https://xbarapp.com) has generated a lot of interest in Wails, especially version 2 so this document aims to keep everyone informed of where we are at, what's supported etc.

# Overview

So what is version 2 and how does it differ to version 1? Version 1 of Wails was intended as a scaffolding utility for the [webview](https://github.com/webview/webview), but it grew bigger, implementing a lot of things developers need that wasn't part of the webview project (pre-configured project templates, workarounds for timing issues, runtime API, application building/bundling). At some point, webview failed to work properly on Macs and to try and maintain stability, a fork was created. This fork is still perfectly usable but is getting quite old now and has some deprecated APIs. It became apparent that the goals of webview and the goals of Wails were quite different and we realised a lot of efficiency gains could be made if we had our own windowing library. And lo! version 2 was born.

Version 2 has the following improvements from v1:
  - A purpose built windowing library called [Ffenestri](https://translate.google.com/?sl=auto&tl=en&text=ffenestri%0A&op=translate). 
    - This has a very rich API for the developer and uses modern platform APIs under the hood.
    - Window is hidden until everything is ready, making startup flicker free (a problem for many webview style apps)
  - Project assets are now 'discovered' using only the path to the index.html file
    - JS / CSS locations are discovered through parsing the HTML
    - The assets are embedded into the project via C files, making startup time quick (as they are ready immediately to Ffenestri)
  - The changes in the way we process assets means we now have an experimental "server" target
    - Your app will start a web server that will deliver your app via a browser
  - Huge runtime API
    - Window
    - Dialogs
    - Notifications
    - Application Menus
    - Tray Menus
    - Context Menus
    - Events
    - Logging
  - Hugely simplified API to create your app
    - Only 2 methods: `CreateApp()` and `Run()`
    - Rich application config
  - Experimental typescript generator
    - Generates typescript definitions for structs that are used in bound methods
  - AMD64, ARM64 & Universal binary support for Macs (thanks to the support of [Mat Ryer](https://github.com/matryer))
  - Linux dependency discovery
    - Auto-discovers the package manager and determines the dependencies needed to build Wails apps
  - "Bring your own logger" 
  - Menus have a particularly rich API as seen in [xbar](https://xbarapp.com)

Differences to version 1:
  
  - `project.json` -> `wails.json` 
  - Only structs may now be bound 

We are also aiming (but not promising) to support the following features:

  - [Flatpak](https://www.flatpak.org) support for Linux
  - [NSIS Installer](https://en.wikipedia.org/wiki/Nullsoft_Scriptable_Install_System) builds for Windows

# Useful Links

  - The Windows port progress is being tracked in the [Windows port mega issue](https://github.com/wailsapp/wails/issues/622).
  - The Linux port is being tracked in the [Linux port mega issue](https://github.com/wailsapp/wails/issues/623).
  - General discussion for version 2 should be directed [here](https://github.com/wailsapp/wails/discussions/662).

# Current Progress

  - Mac is 99% complete. There are only a [couple](https://github.com/wailsapp/wails/issues/663) of [things](https://github.com/wailsapp/wails/issues/664) that are getting added (and maybe some other minor things) but this will not stop you from testing and providing feedback. We also need to port the templates to the Wails v2 project format.
  - Windows has started but it is mainly on the CLI at the moment (doctor, dev, etc). We have been waiting patiently for Microsoft to come through with a good means to use & redistribute Webview2 and we're in a pretty good place with that now - although having to distribute 2 DLLs with a binary is not great for us Gophers. The very next thing we will work on is getting a basic window up and making sure we can generate a binary (with DLLs) to ensure building is working. We will then implement the existing APIs.
  - Linux has a lot of code already written but was put on hold to get Mac done. Once we get time, we need to "port" the existing code to the newer APIs and implement what's missing. 

# Helping with v2

There are a number of ways to help:

  - Testing Mac
    - Please open bugs with the "[v2]" prefix in the issue title
  - Porting Templates
    - Currently, only the vanilla JS template is available
    - There is a preference to using [vite](https://vitejs.dev) for development
  - Testing / Developing the typescript functionality
    - This is very much WIP
    - Code is in `v2/pkg/parser`
    - The aim is to generate typescript at build time that contains:
      - Struct definitions
      - Full backend API for the project's bound structs 
  - Windows Port
  - Linux Port
  - Documentation
    - This is one of the biggest ones! We've been toying with the idea of using a different documentation system so this has lagged behind. If you have any suggestions, please let us know!

Coding is being done on the `v2-alpha` branch with some historical linux code in the `v2-linux` branch (VERY out of date). PRs should be made to this branch.
    
## Mac

If you are interested in trying out v2 for Mac, do the following:
  - Clone the Wails repository
  - Change to the `v2-alpha` branch
  - `cd v2/cmd/wails` 
  - `go install`
  - Create a project using `wails init`

There are a number of projects in the `test` directory that are in various states of working. For a better understanding of the runtime API, the 'Kitchen Sink' project is worth a look at but be warned, it is out of date and there may be slight differences. 

The CLI is very similar to v1, however there is no "interactive" commands - everything is passed in using flags.

If you would *really* like to contribute, then please consider helping with the runtime audit tracked in [this ticket](https://github.com/wailsapp/wails/issues/665). There have been many updates to the API, some of which have not been implemented in JS (and perhaps shouldn't be - menus?). 


## MacOS

  - Currently being ported/merged from the xbar branch
  - Anyone familiar with Objective-C should get in touch

## Windows 

  - The Beta of Windows is now out! https://wails.io

## Linux

  - We are looking for people who are familiar with building Flatpaks.


