# Official nix documentation
For anything possibly not described in this wiki. Please refer to the official nix documentation located at https://nixos.org/manual/nix/stable/introduction.html


# Adding this channel
After installing, you have to add this repository as a channel, so that it's packages are available for install

`nix-channel --add https://github.com/TheRealMatek/nix-demo/archive/refs/heads/main.tar.gz demo`

Do note, the actual dependencies of packages are not part of this definition. Those are read from the sources.json file.
But in order to actually install packages available here, this still needs to be added.

# Updating channel
After adding a channel, it should be updated

`nix-channel --update`

# Installing packages from channel
`nix-env -i package_name`

for example `nix-env -i echolib`

# Querying packages
`nix-env -q package_name`

# Local package build

Move to the package directory and run `nix build`. The built packages will be put in a folder called result.

# Upgrading packages
First the channel needs to be updated and then packages can be upgraded. Like `apt get update` and `apt get upgrade` in Ubuntu.

`nix-env --upgrade package_name`

for example `nix-env --upgrade echolib`

# Generations
A new generation is created each time a new version of a package is installed.

To list all the generations:
`nix-env --list-generations`

Rollback to a previous generation of packages: `nix-env --rollback`

Rolling back to a specific generation: `nix-env --switch-generation 43`

# Clean unused packages
Removes all the currently unused packages.
`nix-collect-garbage`

# Nix store
Packages are stored in the nix store. Which is located at /nix/store.

# Useful package manager

https://github.com/nmattia/niv

# Binary cache docs
https://nixos.org/manual/nix/stable/package-management/binary-cache-substituter.html
https://nixos.wiki/wiki/Binary_Cache

