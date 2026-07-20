# Structure



## System
Contains values/variables that are statically set on shell startup
Contains more "extra special files"
### TODO overall/generic
- seperate out environment variables that affect the behaviour of shells into their own environment.d/ files, to symlink them here
- Get/Create a list of all special files across all shells
- Get/Create a list of all special files for each shell
### TODO globally/cross-shell environment
add a
- sh.rc
- shellinit.rc
- inputrc
### TODO: Per Shell
#### DASH

#### BASH

#### ZSH
- lower priority
## per-user
Contains values/variables that are allowed to be mutated or appended to
