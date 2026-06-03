# oh-my-posh-profiles

While performing AI-assisted development, it is a best practice to stay in the “smart zone” (i.e. 100k tokens or less per session/context window).

In order to do that, it can be helpful to see your live token usage at the bottom of your Claude Code terminal. 

Clone this repo (https://github.com/SamuelEarl/oh-my-posh-profiles) to your computer's Home directory (or anywhere you want to keep it) and reference it in your `~/.claude/settings.json` file. 

This is an example of a `~/.claude/settings.json` file that references an Oh My Posh profile:

```json
{
  "statusLine": {
    "type": "command",
    "command": "oh-my-posh claude --config ~/oh-my-posh-profiles/claude.omp.json",
    "padding": 0
  }
}
```

Once the token usage for a session gets close to 100k, then clear the context window (e.g. using the `/clear` command).

These are some helpful resources for implementing and customizing Oh My Posh for Claude Code:

* [Oh My Posh Meets Claude Code: AI-Powered Terminal Prompts](https://ohmyposh.dev/blog/oh-my-posh-claude-code-integration)
* [Oh My Posh docs for Claude Code](https://ohmyposh.dev/docs/segments/cli/claude)
