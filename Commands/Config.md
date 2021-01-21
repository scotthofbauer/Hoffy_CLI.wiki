**Objective:** Configure an existing project with opinionated styling tools best practice files.

<br />

**Usage:**

    lvl config [ECOSYSTEM]

<br />

| **Option** | **Description**                                              |
| :--------: | :----------------------------------------------------------- |
| -h, --help | Displays a help message for this command.                    |
| -p, --path | Path to indicate the location to insert configuration files. |

<br />

> **Note:** By default this command will add configurations to current working directory. The --path option will instruct the CLI where the configuration files will be inserted. Furthermore, an existing project must exist for this command to be run.

<br />

**Available supported Ecosystems:**

- Typescript
- Javascript

<br />

**Short-hand example:**

    lvl config typescript -p  ./examples/react-project

<br />

**Engage the Inquierer for step by step instructions:**

![Config Gif](https://github.com/scotthofbauer/Hoffy_CLI/wiki/example-gifs/lvl-config.gif)

_See code: [src/commands/config.ts](https://github.com/GetLevvel/lvl_cli/blob/development/packages/lvl_cli/src/commands/config.ts)_
