# Source code
The SconeServer source code is maintained in git, hosted on github at: https://github.com/sconemad/sconeserver

# System Structure
SconeServer consists of an executable daemon sconed, a shared library libsconex, and a set of dynamically loaded modules:

![image](https://user-images.githubusercontent.com/2833067/220212329-613fdde4-6bc9-4b57-a544-739b8317002a.png)

## [sconed]
The executable daemon sconed is responsible for starting the SconeServer framework and creating the root module sconeserver.

## [libsconex]
The shared library libsconex defines and implements the many features that comprise the SconeServer framework, allowing the daemon and modules to take advantage of these, and also allowing all the components to communicate with each other.

## [Modules]
The modules are the most important part of SconeServer, in that they are used to communicate with the clients, and implement any required protocols. SconeServer can be easily extended to handle new protocols or features by writing new modules.