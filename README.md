# vibe-spinner

Replace Claude Code's default spinner verbs (`Thinking...`, `Analyzing...`, `Pondering...`) with 104 dev meme phrases.

Instead you get **"Works on my machine"**, **"It's DNS"**, **"Nuking derived data"**, **"Hallucinating confidently"** and 100+ more.

## Install via Claude Code

```bash
git clone https://github.com/artemnovichkov/vibe-spinner.git
cd vibe-spinner
```

Then run inside Claude Code:

```
/install-spinner
```

## Manual install

Copy the `spinnerVerbs` block from `spinners.json` into `~/.claude/settings.json`:

```json
{
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": ["Works on my machine", "It's DNS", "Deploying on Friday", "..."]
  }
}
```

## Phrases

| Category | Count | Examples |
|---|---|---|
| Stack Overflow culture | 20 | Rubber duck debugging, Googling how to exit vim, Upvoting the answer from 2011 |
| DevOps pain | 12 | It's DNS, Force pushing to main, On call suffering |
| Process theater | 20 | Two weeks, LGTM, Pivoting to blockchain |
| Classic dev wisdoms | 25 | Works on my machine, Deploying on Friday, This is fine |
| AI era | 15 | Vibe coding, Hallucinating confidently, Computing the P(doom) |
| Mobile | 22 | Nuking derived data, Certificate dancing, Waiting for App Store review |

## Credits

Inspired by [i1kazantsev/claude-code-spinner](https://github.com/i1kazantsev/claude-code-spinner) — the original Russian vibe-coder edition.
