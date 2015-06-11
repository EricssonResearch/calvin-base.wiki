# Calvin toolchain

## Overview

                                                                         DeployScript ---> \            
                                                                                            > [deployer]  
    CalvinScript -> [parser] -> intermediate -> [checker] -> [analyzer] -> deployable -+-> /
                         |      repr.                |           |         repr.       | 
                         v                           v           v                     +-> [installer] 
                       syntax                      semantic    errors?  
                       errors                      errors
                    \_________________________  _______________________/  
                                              \/
                                          [compiler]    

## Compiler
The Calvin compiler consists of three stages; the parser, the checker, and the analyzer.

### Parser
Takes a CalvinScript and generates an intermediate representation _or_ syntax error(s).

### Checker
Takes an intermediate representation and checks it for semantic(?) errors, e.g. undefined actors, missing connections, etc.
Outputs a list of errors (and possibly warnings) related to the script. Requires access to DocStore.

### Analyzer
Takes an intermediate representation and produces a _app\_info_ file, which can be used to deploy an application, or to install any components defined in the script. Requires access to ActorStore.

## Deployer
The deployer takes an app_info file and an optional _deploy\_info_ file describing deployment constraints, and communicates the information to a runtime (or set of runtimes) to create a running application. Requires access to ActorStore and at least one runtime.

## Installer
The installer takes an _app\_info_ file, scans it for component definitions, and installs those components in the ActorStore.
Requires access to ActorStore.

