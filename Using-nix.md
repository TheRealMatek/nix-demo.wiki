# Adding this channel
After installing, you have to add this repository as a channel, so that it's packages are available for install

`nix-channel --add https://github.com/TheRealMatek/nix-demo/archive/refs/heads/main.tar.gz demo`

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

# Clean unused packages

`nix-collect-garbage`

# Useful package manager

https://github.com/nmattia/niv

# Binary cache docs
https://nixos.org/manual/nix/stable/package-management/binary-cache-substituter.html
https://nixos.wiki/wiki/Binary_Cache

