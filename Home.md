**Welcome to Curious Actors!**

"Curious Actors" is a project aimed at exploring strong AI using Python. If you haven't read our presentation detailing the concept and what we are aiming for, [please do so now](http://bit.ly/1CYMJrW).

### What is this all about?

The program consists of a core that loads, parses and initialises objects based on JSON contained in the multiverse/universe/automaton files. It is important to know that there may be multiple universes with different objects and any number of automatons in each one.

* Bot requires universe and automaton files.
* These can be dynamically loaded and initialised at run-time as well.
* Essentially it can start up with an empty multi-verse and just load things when required (think of the loader program in The Matrix)
* You can provide a multi-verse configuration file which specifies which universes will be included, but this is not necessary. Additionally, you can specify the universe files explicitly as a program argument.
* Essentially there are three ways of loading things: JSON files that contain paths or structure; these are provided as arguments. Or you can initialise them while running
* An automaton is a separate python program which consists of a class with several pre-defined methods which may be executed by the core program (to initialise them, etc.) in the spirit of [robotgame](https://robotgame.net/)
* You can reload/re-initialise a universe while running
* You can inject new automatons into a running universe while running
* There are two main types of universes: spacial universes and structured universes.
* Set all program arguments to point to universe/automaton files and set it to auto-initialise
* Run without arguments and use key-based commands to load/initialise the universe(s) and automaton(s)

### List of technologies

* Python
* Virtualenv
* Vagrant / Ansible
* Pattern

### Contributing

* Use Github for everything
** Issues
** Wiki
** Branches and pull requests
* The blog at medium will be used for updates, ideas, research and discussion
* The presentation will contain updates to the requirements specification which will then be translated into issues
* Follow the guidelines (separate wiki entry)

### Project structure

* virtualenv
* src/
* bin/
* run.sh
* install.sh

### Installation

* run ./install.sh in bash

### Execution

* run ./run.sh (type --h or --help for information on arguments)