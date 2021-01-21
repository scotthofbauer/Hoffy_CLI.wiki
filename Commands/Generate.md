**Objective:** Construct a blank resource based on determined templates.

**Usage:**

    lvl generate [ECOSYSTEM] [TYPE] [NAME]

| **Options**      | **Description**                                                                |
| :--------------- | :----------------------------------------------------------------------------- |
| -h, --help       | Displays a help message for this command.                                      |
| -l, --list       | Shows available ecosystems and associated resouces.                            |
| -j, --javascript | Creates resource in javascript, will create resource in typescript by default. |

<br />

**Available supported Ecosystems:**

- React
- Express

<br />

**Avaliable Resoources based on Ecosystem**

- **React**
  - Component
  - Slice
- **Express**
  - Controller

<br />

**Short-hand examples:**

    lvl generate react component example-component

<br />

**Engage the Inquierer for step by step instructions:**

![Generate Gif](https://github.com/scotthofbauer/Hoffy_CLI/wiki/example-gifs/lvl-generate.gif)
