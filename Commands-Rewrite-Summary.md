
Re-structure CLI command format for a unified approach - such that all commands follow the structure of: 

`rucio command [subcommand] [operation] --kwargs`

* Replace all compound commands (`rucio run-command`) with space deliminated  commands (`rucio command run`)
* Replace all plural commands with the singular (`rucio add-replicas` becomes `rucio replica add`) 
* Wrap rucio and rucio-admin into one command, just rucio. 
* Replace all positional arguments with kwarg arguments to reduce ordering confusion
* Ensure backwards compatibility by allowing old commands to be run, but showing a warning, and mapping all old args to their new kwarg counterparts. 

# Implementation 

### Creates an abstract command class all command groups (top level rucio constructs) must follow

`CommandBase` with abstracts 

* help - string help menu for the group
* operations - mapping of string operator used in cli to function, with docs and namespace
* default operation - which will be run when running `rucio group`
* usage_example - a list of string usage examples shown in the help menu. 

The operation mapping then forwards the new arguments to the function that would have been run from bin/rucio(-admin), ensuring identical functionality. 

### Creates a purely functional bin/rucio(-admin)

Bin is refactored to: 
* use a single exception_handler wrapper 
* use a single get_client function
* accept a pre-defined logger and client 
* initialize with a main() function


### Groups Rucio Concepts into logical command groups

Creates the upper level constructs 

1. Account 
* Operations: ['list', 'add', 'info', 'remove', 'usage', 'set']
* Subcommands: ['ban', 'attribute', 'limit', 'identity']
2. Config
* Operations: ['list', 'set', 'remove']
* Subcommands: None 
3. DID 
* Operations: ['list', 'stat', 'remove', 'touch', 'parent', 'attach', 'detach', 'upload', 'download']
* Subcommands: ['content', 'metadata', 'container', 'dataset']
4. Replica 
* Operations: ['list', 'dataset', 'pfn', 'tombstone']
* Subcommands: ['state']
5. RSE
* Operations: ['list', 'info', 'remove', 'add', 'set']
* Subcommands: ['attribute', 'distance', 'protocol', 'limit', 'qos']
6. Scope: 
* Operations: ['list', 'add']
* Subcommands: None 
7. Subscription: 
* Operations: ['list', 'set', 'add', 'touch']
* Subcommands: None 
8. lifetime-exception 
* Operations: ['add'] 
* Subcommands: None 


# Examples
## Basic Commands: 
* `rucio-admin account list` -> `rucio account` (Note: Default operation for most basic commands is 'list')
* `rucio-admin config set section option value` -> `rucio config add -s section -o option -v value` (No more positional, common kwargs are given both single letter kwargs and full names (e.x. -r and --rse) 
* `rucio list-rules-history` -> `rucio rule history` (Operations that use 'get' or 'list' are often shortened to just the thing they are 'get'ing. E.g. - list-rules-history becomes rule history and list-account-usage becomes account usage)

## Commands with Subcommands: 
* `rucio-admin rse set-attribute` -> `rucio rse attribute add`
* `rucio-admin identity add` -> `rucio account identity add` (identity has been brought under the account umbrella)
* `rucio list-content-history` -> `rucio did content history`

# Release Plan


# Complete mapping
If an old command is run that has a one-to-one equivalent, a print out asking the user to swap to the new command will be shown. 
If a one-to-one mapping cannot be found, it will instead invite the user to look at the new help menu. 

## Rucio 


## Rucio-Admin 


# Compromises 

# Potential Improvements 