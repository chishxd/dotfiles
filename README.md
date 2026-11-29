# Chish's Dotfiles

uses `chezmoi` for dotfiles... use `chezmoi apply` to make it work

## Setup on a new machine

```sh
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply <github-user>
```

## Some Quick commands

```sh
chezmoi diff          # preview what apply would change
chezmoi apply         # write the source state to ~
chezmoi re-add        # pull edits made directly in ~ back into the repo
chezmoi add <file>    # start tracking a new file
chezmoi cd            # jump into the source repo (~/.local/share/chezmoi)
```
