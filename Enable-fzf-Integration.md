This guide will walk you through the steps to enable fzf Integration with cheat for oh-my-zsh. It should be similar for the default zsh setup. 

## Prerequisites:

- cheat version 4.0+
- fzf installed and accessible in PATH
- zsh shell with oh-my-zsh
- copy the 

## Implementation

Install fzf-tab plugin:
```sh
git clone https://github.com/Aloxaf/fzf-tab ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/fzf-tab
```

Update ~/.zshrc to include: 
```sh
# .zshrc
# Load fzf
   source <(fzf --zsh)
   
   # Add fzf-tab to plugins (remove 'fzf' plugin if present)
   plugins=(git zsh-syntax-highlighting history fzf-tab)
   
   # Enable fzf for cheat
   export CHEAT_USE_FZF=true
```

Copy or ensure you have copied cheat completion script 
```sh
curl -o ~/.oh-my-zsh/custom/completions/_cheat https://raw.githubusercontent.com/cheat/cheat/master/scripts/cheat.zsh
```

In the /_cheat file replace _cheat_complete_full_cheatsheets() function with: 

```sh
#_cheat script file 
_cheat_complete_full_cheatsheets()
{
  if [[ -n "$CHEAT_USE_FZF" ]]; then
    # Step 1: Select cheatsheet
    local selected=$(cheat -l | tail -n +2 | cut -d' ' -f1 | fzf --preview 'cheat {1}' --preview-window=right:60% --prompt="Select cheatsheet: ")
    
    if [[ -n "$selected" ]]; then
      # Step 2: Select command from the cheatsheet
      local cmd=$(cheat "$selected" | fzf --prompt="Select command from $selected: " --preview="cheat $selected" --preview-window=up:60%)
      
      if [[ -n "$cmd" ]]; then
        compadd -U -Q -- "$cmd"
        return 0
      fi
    fi
  else
    cheats=("${(f)$(cheat -l | tail -n +2 | cut -d' ' -f1)}")
    _describe -t cheats 'cheats' cheats
  fi
}
```

In the /_cheat file modify the zsh completion script (~/.oh-my-zsh/custom/completions/_cheat):
Add '*: :->full' to the _arguments call in _cheat():

```sh
_cheat() {
     _arguments -C \
       # ... existing arguments ...
       '*: :->full'  # Add this line
```

Reload completions
```sh
rm -f ~/.zcompdump
exec zsh
```


## Usage
Type `cheat ` (with a space at the end) in the command line, hit TAB to trigger the two-step fzf workflow:

- Select a cheatsheet (with live preview)
- Select a command from that sheet
- The command is inserted at your prompt

![fzf autocomplete demostration](assets/cheat-fzf-integration-demo.gif)


If you don't want the second step in selection, replace the `_cheat_complete_full_cheatsheets()` in `_cheat` script with: 

```sh
_cheat_complete_full_cheatsheets()
{
  if [[ -n "$CHEAT_USE_FZF" ]]; then
    local selected=$(cheat -l | tail -n +2 | cut -d' ' -f1 | fzf --preview 'cheat {1}' --preview-window=right:60%)
    [[ -n "$selected" ]] && compadd -U "$selected"
  else
    cheats=("${(f)$(cheat -l | tail -n +2 | cut -d' ' -f1)}")
    _describe -t cheats 'cheats' cheats
  fi
}
```