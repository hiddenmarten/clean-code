# clean-code

A Claude Code plugin with one skill, `clean-code:clean-code`: the rules every code change
follows, and the procedure for removing or replacing code.

Enable it in a repository's `.claude/settings.json`, pinned to a release:

```json
{
  "extraKnownMarketplaces": {
    "clean-code": {
      "source": { "source": "github", "repo": "hiddenmarten/clean-code", "ref": "v1.0.0" },
      "autoUpdate": false
    }
  },
  "enabledPlugins": {
    "clean-code@clean-code": true
  }
}
```

The skill runs the checks a repository's `AGENTS.md` names, so list them there.
