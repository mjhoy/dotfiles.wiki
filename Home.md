## Upgrading nixpkgs

```sh
cd nixpkgs/
git remote update # should update origin (git@github.com:NixOS/nixpkgs-channels.git)
git checkout nixpkgs-unstable
git merge origin/nixpkgs-unstable
nix build --no-link nixpkgs.devEnv # test building my developer environment
```