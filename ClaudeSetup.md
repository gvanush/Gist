# Claude Setup

## Status Line

This guide shows how to set up a custom status line in Claude that
displays:

-   Model name
-   Current folder
-   Git branch

------------------------------------------------------------------------

### 1. Install the script

Copy the status line script into your Claude scripts directory:

``` bash
mkdir -p ~/.claude/scripts
cp context-bar.sh ~/.claude/scripts/
chmod +x ~/.claude/scripts/context-bar.sh
```

------------------------------------------------------------------------

### 2. Configure Claude

Edit your Claude settings file:

``` bash
~/.claude/settings.json
```

Add the following configuration:

``` json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/scripts/context-bar.sh"
  }
}
```

------------------------------------------------------------------------

### 3. Script contents

Create the file `~/.claude/scripts/context-bar.sh` with the following
content:

``` bash
#!/bin/bash

# Colors
C_RESET='\033[0m'
C_GRAY='\033[38;5;245m'
C_ACCENT='\033[38;5;74m'  # blue

input=$(cat)

# Extract model and directory
model=$(echo "$input" | jq -r '.model.display_name // .model.id // "?"')
cwd=$(echo "$input" | jq -r '.cwd // empty')
dir=$(basename "$cwd" 2>/dev/null || echo "?")

# Get git branch
branch=""
if [[ -n "$cwd" && -d "$cwd" ]]; then
    branch=$(git -C "$cwd" branch --show-current 2>/dev/null)
fi

# Build output: Model | Dir | Branch
output="${C_ACCENT}${model}${C_GRAY} | 📁${dir}"
[[ -n "$branch" ]] && output+=" | 🔀${branch}"
output+="${C_RESET}"

printf '%b\n' "$output"
```

------------------------------------------------------------------------

### 4. Result

After setup, your Claude status line will look like:

    Claude 3 Opus | 📁my-project | 🔀main

------------------------------------------------------------------------

### Notes

-   Requires `jq` and `git` to be installed
-   The branch is only shown inside a Git repository
-   You can customize colors or formatting inside the script

------------------------------------------------------------------------

That's it---restart Claude (or reload config) and your custom status
line should appear.

## Disable commit/PR attribution

By default, Claude Code adds a Co-Authored-By trailer to commits and an attribution footer to PRs. You can disable both by adding this to `~/.claude/settings.json`:

``` json
{
  "attribution": {
    "commit": "",
    "pr": ""
  }
}
```

Setting both to empty strings removes the attribution entirely. This replaces the older includeCoAuthoredBy setting, which is now deprecated.
