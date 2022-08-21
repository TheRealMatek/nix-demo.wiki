# Adding this channel
nix-channel --add https://github.com/TheRealMatek/nix-demo/archive/refs/heads/main.tar.gz demo
# Installing packages from channel
nix-env -i package_name

for example nix-env -i echolib
# Updating channel
nix-channel --update
# Local package build
Move to the package direction and run `nix build`. The built packages will be put in a folder called result.
# Useful package manager
https://github.com/nmattia/niv
# Binary cache docs
https://nixos.org/manual/nix/stable/package-management/binary-cache-substituter.html
https://nixos.wiki/wiki/Binary_Cache

