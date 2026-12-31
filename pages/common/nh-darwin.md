# nh darwin

> Reconfigure or debug a nix-darwin machine.
> More information: <https://github.com/nix-community/nh#usage>.

- Build and switch to a specified nix-darwin flake configuration:

`nh darwin switch {{path/to/flake}}`

- Build and switch to a specified nix-darwin flake configuration for a specific host:

`nh darwin switch {{path/to/flake}} {{[-H|--hostname]}} {{host}}`

- Update all the flake inputs of the specified nix-darwin flake configuration, build it, and switch to it:

`nh darwin switch {{path/to/flake}} {{[-u|--update]}}`

- Build a specified nix-darwin flake configuration without activating it:

`nh darwin build {{path/to/flake}}`

- Preview the actions of switching to a specified nix-darwin flake configuration without performing them:

`nh darwin switch {{path/to/flake}} {{[-n|--dry-run]}}`

- Load a specified nix-darwin flake configuration in Nix REPL (Nix evaluation environment):

`nh darwin repl {{path/to/flake}}`
