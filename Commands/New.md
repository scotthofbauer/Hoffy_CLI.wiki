**Objective:** Create a new project from available ecosystems from scratch.

<br />

**Usage:**

    lvl new [ECOSYSTEM] [DIRECTORY]

<br />

**Options:**

    lvl new [OPTION]

| Option       | Description                                           |
| :----------- | :---------------------------------------------------- |
| -h, --help   | Displays a help message for this command.             |
| -l, --list   | Shows available ecosystems and associated resouces.   |
| -b, --branch | Specify which branch of the CLI to import a resource. |

<br />

**Available supported Ecosytems:**

- react-native
- react-natvie-web
- react-ts
- spring-boot

<br />

**Short-hand example:**

    lvl new react-ts my-react-app

<br />

**Engage the Inquirer for step by step instructions:**

![New Gif](https://github.com/scotthofbauer/Hoffy_CLI/wiki/example-gifs/lvl-new-final-react.gif)

_See code: [src/commands/new.ts](https://github.com/GetLevvel/lvl_cli/blob/development/packages/lvl_cli/src/commands/new.ts)_
