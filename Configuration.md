# Configuration
[WARNING]
Never add your config files to git for security reasons. Thoses files contains your personal credentials to access be2bill servers. A `.gitignore` avoid thoughtlessness git command but do not protect from `-f` (force) option !

## Environment files ##

### `sys.config` : Common file ###
- ```env``` [***`both`***, ```production```, ```sandbox```] Start environment production and/or sandbox. Default to both.


### `sandbox.config` : Sandbox file ###

### `production.config` : Production file ###

###  Common parameters for production and sandbox ###

## Tunable parameters ##