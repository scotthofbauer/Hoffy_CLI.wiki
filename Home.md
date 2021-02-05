![lvl_cli_logo](lvl_cli_logo.png "Title")

## Welcome to the lvl_cli documentation!

This page should be viewed as a full user guide to the various **lvl_cli** commands, what they can do for you and how they can be used.

## General principles

The lvl_cli project operates under a series of principles which are helpful to know before you get started.

### Division into ecosystems

An ecosystem, in the parlance of the lvl_cli project just means a language, framework, pattern, etc that is supported by the lvl_cli. Some examples might include React, Angular, NodeJS, Express, etc. An ecosystem is simply a term of art for the lvl_cli and represents a logical division. It should be noted that if a current ecosystem needs to be split, that can absolutely happen. An example might be within React Native. If it is determined that Expo (which helps bootstrap React Native apps more effectively) has a valid reason to exist by itself and clients are asking for it, then the ecosystem can be split. An ecosystem is an intentionally loose term that allows for some organization. Each ecosystem uses the same basic command palate (see below) but how the ecosystem uses that command might be slightly different.

### Opinionated structure

The lvl_cli project uses an opinionated structure, meaning that certain patterns and best practices are enforced. There may be some situations where the opinion is split (such as within React, there are valid times to use server side rendering and client side rendering, so support may be given to both. However, the lvl_cli project will not support every pattern, but instead it will support the patterns that the owner of each ecosystem feels is best for deployment to clients to solve their problems (the ecosystem lead will engage with the community so it is not his/her opinion alone).

<div class="text-purple">
  This text is purple, <a href="#" class="text-inherit">including the link</a>
</div>
