**Objective:** Insert an existing resource from our supported ecosystem libraries.

<br />

**Usage:**

    lvl import [RESOURCE LIBRARY] [RESOURCE]

<br />

| **Option**       | **Description**                                                                |
| :--------------- | :----------------------------------------------------------------------------- |
| -h, --help       | Displays a help message for this command.                                      |
| -l, --list       | Shows available ecosystems and associated resouces.                            |
| -j, --javascript | Imports resource in javascript, will import resource in typescript by default. |
| -a, --all        | Imports all currently available resources                                      |
| -b, --branch     | Specify which branch of the CLI to import a resource.                          |

<br />

> **Note:** Currently the only supported Ecosystem is React, more resources for different ecosystems are in development.

<br/>

**Short-hand example:**

    lvl import component Button

<br/>

**Engage the Inquierer for step by step instructions:**

![Import Gif](https://github.com/scotthofbauer/Hoffy_CLI/wiki/example-gifs/lvl-import.gif)

_See code: [src/commands/import.ts](https://github.com/GetLevvel/lvl_cli/blob/development/packages/lvl_cli/src/commands/import.ts)_
