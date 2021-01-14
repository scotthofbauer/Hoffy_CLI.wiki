_Note: you can view the command palate by running lvl -h_

[**lvl config:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/Config)

Configures an existing project to meet best standards. This includes things like eslint configurations and adding peripherals like prettier or stylelint for front end projects. Currently only React and NodeJS are supported.

[**lvl generate:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/Generate)

Creates a blank component. Currently only React is supported for this command. This command will create a component that has the bare minimum of what a component would need to compile. As an example: in React, you will always need to add `import * as React from 'react';` and stub out a function name. Additionally you'd definitely want a unit test file etc. This command will generate stubs for all of these files.

[**lvl import:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/Import)

Pulls in a pre-made component from our built in React component library. Note that React is the only ecosystem supported thus far. These components are pre-made components that any project might reasonably need (picture: a button or an input box). These components will have just enough code to be universal but nothing client specific (such as styling or custom functionality). That can be added after you import the component; it's a copy so it's yours to do with what you wish.

[**lvl new:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/New)

lvl new: bootstraps a new project from scratch. Currently React is the only ecosystem that is fully supported, but using `react-ts` will give you a starter repo for react that follows current best practices.

[**lvl update:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/Update))

This command is not part of the working palate exactly, but this will check if a new version of the lvl_cli is available. If it is, it will update your current instance.
