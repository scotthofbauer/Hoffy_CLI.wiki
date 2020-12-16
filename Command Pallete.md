# Command Palate
_Note: you can view the command palate by running lvl -h_

### **lvl config:** 
Configures an existing project to meet best standards.  This includes things like eslint configurations and adding peripherals like prettier or stylelint for front end projects.  Currently only React and NodeJS are supported.

### **lvl generate:**

Creates a blank component.  Currently only React is supported for this command.  This command will create a component that has the bare minimum of what a component would need to compile.  As an example: in React, you will always need to add `import * as React from 'react';` and stub out a function name.  Additionally you'd definitely want a unit test file etc.  This command will generate stubs for all of these files.

### **lvl import:**
Pulls in a pre-made component from our built in React component library.  Not that React is the only ecosystem supported thus far.  These components are pre-made components that any project might reasonably need (picture: a button or an input box).  These components will have just enough code to be universal but nothing client specific (such as styling or custom functionality).  That can be added after you import the component; it's a copy so it's yours to do with what you wish.

### **lvl new:** 

Objective: Generate a new project from available ecosystems from scratch.

Usage:

    lvl new [ECOSYSTEM] [DIRECTORY]

Options: 
    
    lvl new [OPTION]

     -l
     --list
     --help

Available supported Ecosytems:

    react-native
    react-natvie-web
    react-ts
    spring-boot

Short-hand example: 

    lvl new react-ts my-react-app
Engage the Inquirer for step by step instructions: 

![](./example-gifs/lvl_new_test2.gif)





### **lvl update:** 
This command is not part of the working palate exactly, but this will check if a new version of the lvl_cli is available.  If it is, it will update your current instance.
