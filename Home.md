#### Welcome to the ZanLibrary wiki!

### Introduction

ZanLibrary is a framework and library for simple Java game development which enables programmers to work on a game directly, without dealing with setups such as window creation or input handling first. It also includes a wrapper to simplify the use of OpenGL and various other helpful utilities.

ZanLibrary also has an [Android port](https://github.com/rozanxt/zanlib-legacy/tree/main/Android), providing similar interface, thus making it easy to deploy on Android systems.

For the desktop version, ZanLibrary uses [LWJGL](http://www.lwjgl.org/) and [Paul Lamb's Sound System](http://www.paulscode.com/).

### Getting Started

To get started, check out this [wiki guide](https://github.com/rozanxt/zanlib-legacy/wiki/Getting-Started) including an easy-to-follow tutorial. You should at least have a basic understanding of Java programming.

### Main Features

ZanLibrary's features are divided into several modules, each representing a package of the library.

- **Core module** (window management, game loop, panel system)
- **Input module** (keyboard and mouse input event handling)
- **Graphics module** (OpenGL wrapper, texture loader, text rendering, etc.)
- **Sound module** (3D audio playback)
- **Network module** (socket programming)
- **Utility module** (maths library, file reader, data interface, misc. utilities)

Sample codes using ZanLibrary can be found in the [sample](https://github.com/rozanxt/zanlib-legacy/tree/main/LWJGL3/src/zan/lib/sample) package.