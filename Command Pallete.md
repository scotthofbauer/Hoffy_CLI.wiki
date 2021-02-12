**\_Note:** you can view the command palate by running `lvl -h`

[**lvl config:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/Config)

Configures an existing project to meet best standards. This includes files like eslint configurations and adding peripherals like prettier or stylelint for front end projects. This command will help set strong guidelines for a code base, ensuring only quality code is added.

Supported Ecosystems:

    React
    Node

Example use case:

> Say you are onboarding onto an existing project as the new tech lead. You see the code base is riddled with various code styles and maintains not uniform structure or syntax. By using `lvl config` this will allow you and team to establish a more clear and structured path of development going forward.

<br />

[**lvl generate:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/Generate)

Creates a blank resource. This command will create a resource that has the bare minimum of what a resource would need to compile.

Supported Ecosystems:

    React
    Express

**Use Case:**

> Developers often find themselves having to do tedious and repetive work during development time, such a case for a React devloper having to create a new component to implement a new feature. `lvl generate` allows developers to spin up a new component in seconds, contributing to overall increased development velocity.

<br />

[**lvl import:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/Import)

Pulls in a pre-made component from our supported ecosystems librarys. These components are pre-made components that any project might reasonably require. Each component will have just enough code to be universal but nothing client specific (such as styling or custom functionality). That can be added after you import the component; it's a copy so it's yours to do with what you wish.

Supported Ecosystems:

    React

**Use Case:**

> A web application requires a modal to display various information on the screen. Instead of dedicating a large amount of development time to build said modal, by using `lvl import` one can have a full functioning modal within seconds, available for any customization or styling that one see's fit.

<br />

[**lvl new:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/New)

Create a new project from scratch with all pre-configured best practice configuration files.

Supported Ecosystems:

    React
    Spring-Boot

**Use Case:**

> The company has landed a new client that wants a brand new web application. For greenfield devlopment project as such, `lvl new` will help spin up a project from scratch with very little effort. Within each new project template contains best practice configurations from which can be customized to fit the user's needs.

[**lvl update:**](https://github.com/scotthofbauer/Hoffy_CLI/wiki/Update)

This command is not part of the working palate exactly, but this will check if a new version of the lvl_cli is available. If it is, it will update your current instance.
