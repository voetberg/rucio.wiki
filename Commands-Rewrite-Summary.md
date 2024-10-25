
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
9. rule 
* Operations: ['add', 'remove', 'info', 'history', 'set', 'list']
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

## Help Menus

### Root 
```
[root@fc2384f92180 rucio]# rucio -h 
usage: rucio [-h] [--version] [--config CONFIG] [--verbose] [-H ADDRESS] [--auth-host ADDRESS] [-a ISSUER] [-S AUTH_STRATEGY] [-T TIMEOUT] [--user-agent USER_AGENT] [--vo VO] [-u USERNAME] [-pwd PASSWORD]
             [--oidc-user OIDC_USERNAME] [--oidc-password OIDC_PASSWORD] [--oidc-scope OIDC_SCOPE] [--oidc-audience OIDC_AUDIENCE] [--oidc-auto] [--oidc-polling]
             [--oidc-refresh-lifetime OIDC_REFRESH_LIFETIME] [--oidc-issuer OIDC_ISSUER] [--certificate CERTIFICATE] [--ca-certificate CA_CERTIFICATE]
             {account,config,did,replica,rse,rule,scope,subscription,ping,whoami,test-server,lifetime-exception} ...

positional arguments:
  {account,config,did,replica,rse,rule,scope,subscription,ping,whoami,test-server,lifetime-exception}
                        Command to execute, see `{command} -h` for more details and subcommands.

optional arguments:
  -h, --help            show this help message and exit

...
```

### Command 
```
[root@fc2384f92180 rucio]# rucio account -h 
usage: rucio account [-h] [--type {USER,SERVICE,GROUP}] [-a ACCOUNT] [--id IDENTITY] [--filters FILTERS] {ban,attribute,limit,identity,list,add,info,remove,usage,set} ...

Default Operation: list
Methods to add or change accounts for users, groups, and services. Used to assign privileges.
Operations: ['list', 'add', 'info', 'remove', 'usage', 'set']
Subcommands: ['ban', 'attribute', 'limit', 'identity']

Usage Example:
$ rucio account  # List all accounts on the instance$ rucio account add --account user_jdoe --type USER  # Create a new user account
$ rucio account set --account user_jdoe --key email --value jdoe@cern.ch  # Update jdoe's email
$ rucio account usage --account root  # Show all the usage history for the account root

positional arguments:
  {ban,attribute,limit,identity,list,add,info,remove,usage,set}
    ban                 Disable an account. In case of accidental ban, use `$ rucio account ban remove`
    attribute           Add additional key/value pairs associated with an account for organizational purposes.
    limit               Manage storage limits for an account at a given RSE.
    identity            Manage identities (DNs) on an account.
    list                List accounts.
    add                 Add a new account.
    info                Get all stats on an account, including status, account type, and dates of creation and updates.
    remove              Delete an account.
    usage               See historical usage for an account
    set                 Change the basic account settings.

optional arguments:
  -h, --help            show this help message and exit
  --type {USER,SERVICE,GROUP}
                        Account Type
  -a ACCOUNT, --account ACCOUNT
                        Account name
  --id IDENTITY         Identity (e.g. DN)
  --filters FILTERS     Filter arguments in form `key=value,another_key=next_value`
```

### Command + Operation

```
[root@fc2384f92180 rucio]# rucio account add -h 
usage: rucio account add [-h] [--type ACCOUNTTYPE] [-a ACCOUNT] [--email ACCOUNTEMAIL]

optional arguments:
  -h, --help            show this help message and exit
  --type ACCOUNTTYPE    Account Type (USER, GROUP, SERVICE)
  -a ACCOUNT, --account ACCOUNT
                        Account name
  --email ACCOUNTEMAIL  Add an email address associated with the account
```
### Command + Subcommand 

```
[root@fc2384f92180 rucio]# rucio account limit -h 
usage: rucio account limit [-h] {list,add,remove} ...

Manage storage limits for an account at a given RSE.
Operations: ['list', 'add', 'remove']

Usage Example:
$ rucio account  # List all accounts on the instance$ rucio account add --account user_jdoe --type USER  # Create a new user account
$ rucio account set --account user_jdoe --key email --value jdoe@cern.ch  # Update jdoe's email
$ rucio account usage --account root  # Show all the usage history for the account root

positional arguments:
  {list,add,remove}
    list             Show limits for an account at a given RSE.
    add              Add or update limits for an account.
    remove           Remove all limits for given account/rse/locality.

optional arguments:
  -h, --help         show this help message and exit
```
### Command + Subcommand + Operation
```
[root@fc2384f92180 rucio]# rucio account limit list -h 
usage: rucio account limit list [-h] -a ACCOUNT [-r RSE] [--bytes BYTES] [--locality [{local,global}]]

optional arguments:
  -h, --help            show this help message and exit
  -a ACCOUNT, --account ACCOUNT
                        Account name
  -r RSE, --rse RSE     RSE expression
  --bytes BYTES         Value can be specified in bytes ("10000"), with a storage unit ("10GB"), or "infinity"
  --locality [{local,global}]
                        Global or local limit scope.
```

# Release Plan
1. Release the new client as default in help menu, keep old command structure functional. Allow users to see the old help menu using `--legacy`
2. Remove automatic running of old commands, require a kwarg argument to use the old structure.
3. Remove option to run old commands, completely transition to new structure. 
4. Change implementation of commands themselves to allow multiple output types (i.e. - each operation returns the same structure, format either as a returned json or rich cli output to end user)

# Complete mapping
If an old command is run that has a one-to-one equivalent, a print out asking the user to swap to the new command will be shown. 
If a one-to-one mapping cannot be found, it will instead invite the user to look at the new help menu. 

## Rucio 
 * "list-file-replicas": "replica list" 
 * "list-dataset-replicas": "replica dataset" 
 * "add-dataset": "replica dataset add" 
 * "add-container": "did container add" 
 * "attach": "replica attach" 
 * "detach": "replica detach" 
 * "ls": "did list" 
 * "list-dids": "did list" 
 * "list-parent-dids": "did parent" 
 * "list-parent-datasets": "did parent dataset" 
 * "list-scopes": "scope list" 
 * "close": "did parent close" 
 * "reopen": "did parent open" 
 * "stat": "did stat" 
 * "erase": "did remove" 
 * "list-files": "did content" 
 * "list-content": "did content" 
 * "list-content-history": "did content history" 
 * "upload": "did upload" 
 * "get": "did download" 
 * "download": "did download" 
 * "get-metadata": "did metadata" 
 * "set-metadata": "did metadata add" 
 * "delete-metadata": "did metadata remove" 
 * "list-rse-usage": "rse usage" 
 * "list-account-usage": "account usage" 
 * "list-account-limits": "account limit" 
 * "add-rule": "rule add" 
 * "delete-rule": "rule remove" 
 * "rule-info": "rule info" 
 * "list-rules": "rule" 
 * "list-rules-history": "rule history" 
 * "update-rule": "rule set" 
 * "move-rule": "rule set" 
 * "list-rses": "rse" 
 * "list-suspicious-replicas": "replica state suspicious"
 * "list-rse-attributes": "rse attribute"
 * "touch": "did touch" 
 * "add-lifetime-exception": "lifetime-exception add"

## Rucio-Admin 

* "import": "did upload"
* "export": " did download"
* "account add": "account add"
* "account delete": "account remove"
* "account info": "account info"
* "account update": "account set"
* "account set-limits": "account limit add"
* "account get-limits": "account limit"
* "account delete-limits": "account limit remove"
* "account account ban": "account ban add"
* "account unban": "account ban remove"
* "account list-attributes": "account attribute list"
* "account add-attribute": "account attribute add"
* "account delete-attribute": "account attribute remove"
* "identity add": "account identity add" 
* "identity delete": "account identity remove"
* "rse add": "rse add"
* "rse list": "rse"
* "rse update": "rse set"
* "rse info": "rse info"
* "rse set-attribute": "rse attribute set"
* "rse delete-attribute": "rse attribute remove"
* "rse delete-distance": "rse distance remove"
* "rse get-distance": "rse distance"
* "rse get-attribute": "rse attribute"
* "rse add-protocol": "rse protocol add"
* "rse delete-protocol": "rse protocol remove"
* "rse delete": "rse remove"
* "rse add-qos-policy": "rse qos add"
* "rse add-distance": "rse distance add"
* "rse delete-qos-policy": "rse qos remove"
* "rse list-qos-policies": "rse qos"
* "rse set-limit": "rse limit"
* "rse delete-limit": "rse limit remove"
* "scope add": "scope add"
* "scope list": "scope list"
* "config get": "config list"
* "config set": "config set"
* "config delete": "config remove"
* "subscription add": "subscription add"
* "subscription list": "subscription"
* "subscription update": "subscription set"
* "subscription reevaluate": "subscription touch"
* "replicas quarantine": "replica state quarantine"
* "replicas declare-bad": "replica state bad"
* "replicas declare-temporary-unavailable": "replica state temp-unavailable"
* "replicas list-pfns": "replica pfn"
* "replicas set-tombstone": "replica tombstone"

# Compromises 
* Subcommands do not have default operations (limitation of argparse) 
* Logger is initialized twice - once for the command itself and once for the exception handler. Global logger initialization does not work when code is broken into multiple files. (But it's worth it for organization purposes) 
* Attempts to use old commands that fail do not show the help menu for the old command, just the new menu. 

# Potential Improvements 