Citra – 3DS Emulator and Debugger
==============
[![Travis CI Build Status](https://travis-ci.com/citra-emu/citra.svg?branch=master)](https://travis-ci.com/github/citra-emu/citra)
[![AppVeyor CI Build Status](https://ci.appveyor.com/api/projects/status/sdf1o4kh3g1e68m9?svg=true)](https://ci.appveyor.com/project/bunnei/citra)

Citra is an open-source Nintendo 3DS emulator/debugger written in C++.

Citra's features include better visual output, debugging homebrew, and controller support.

The [Citra repositories](https://github.com/citra-emu/citra) are hosted on GitHub.
Citra is licensed under GPLv2 (or any later version). Refer to the license.txt file included.

## Usage
You may download a precompiled binary from [our website](https://citra-emu.org/download/), or you can build it yourself from the source code.
* __[Windows, macOS, and Linux Binary Downloads](https://citra-emu.org/download/)__
* [[Build Instructions for Windows|Building for Windows]]
* [[Build Instructions for macOS|Building for macOS]]
* [[Build Instructions for Linux|Building for Linux]]
  * To Ubuntu users: only 18.04 and up provides sufficient dependencies to build Citra. Please upgrade your system if you are on a lower version (or grab dependencies somewhere else if you know how to)

If you are having trouble building Citra from the source code, see this wiki page:
* [[Common Issues When Building|Common Issues]]

Now, you'll need to dump the games you want to play with your 3DS.
* [[Dumping Game Cartridges]]
* [[Dumping Installed Titles]]

If you have any save files or extra data on your 3DS that you want to import into Citra, you'll have to dump them as well.
* [[Dumping Save Data from a 3DS Console]]
* [[Dumping Extra Data from a 3DS Console]]

If you have updates or DLCs on your 3DS that you want to use with Citra, you'll have to dump them as well.
* [[Dumping Updates and DLCs]]

In order to make some games work, you'll have to dump some system files from your 3DS.
* [[Dumping System Archives and the Shared Fonts from a 3DS Console]]
* [[Dumping Config Savegame from a 3DS Console]]

You can find a reference for Citra's default keyboard bindings here:
* [[Default Keyboard Bindings]]

If you have any questions about Citra, first check these pages:
* [[User Directory]] - Explanation of Citra's file structure
* [[Citra Web Service]] - What are and how to use web services tokens
* [[Compatibility List]] - List(s) of titles known to be compatible or incompatible with Citra
* [[Frequently Asked Questions|FAQ]] - Help with common questions about using Citra
* [[Common Issues]] - Help with issues encountered while building Citra from source

If you don't see your question answered there, feel free to ask at these places:
* [Citra's Forums](https://community.citra-emu.org/)
* [Citra's Discord](https://discord.gg/FAXfZV9) at #citra-support
* The #citra IRC Channel on [freenode](http://webchat.freenode.net/) (chat.freenode.net:6667 / SSL: 6697)
* The #citra-dev IRC Channel on [freenode](http://webchat.freenode.net/) (chat.freenode.net:6667 / SSL: 6697)

## Development

If you are interested in contributing to Citra's code, the first thing you should read is this guide, which will show you what style to code in:
* [[Contributing]]

You can find info about the 3DS on these pages:
* [[Developer Information]]
* [[CPU Information|CPU]]

When you are ready, this page will show you how to use Git to setup your own repository:
* [[Typical Git Workflow]]

Using log filters, you can configure Citra to make development easier.
* [[Log Filters]]

You can find various Homebrew that test the accuracy of Citra here:
* [[Archive of 3DS Tests]]

Now that everything is setup, you can take a look at these places to see what needs to be done:
* [TODO List](https://docs.google.com/document/d/1SWIop0uBI9IW8VGg97TAtoT_CHNoP42FzYmvG1F4QDA)
* The #citra IRC Channel on [freenode](http://webchat.freenode.net/) (chat.freenode.net:6667 / SSL: 6697)
* The #citra-dev IRC Channel on [freenode](http://webchat.freenode.net/) (chat.freenode.net:6667 / SSL: 6697)