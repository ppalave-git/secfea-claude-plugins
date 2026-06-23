# secfea-claude-plugins

AI Expert Suite plugin marketplace for the **Security Features Team (SecFea)** at Salesforce/Tableau.

## What's in this repo

### Plugin: `secfea-onboarding`

An AI Expert Suite plugin containing an intern onboarding guide for the Security Features Team, managed by Wendy Wei. It covers:

- Team members and mission
- Day 1 and Week 1 checklists
- Slack channels to join
- Tools and access to request
- Sprint process, point system, and definition of done
- Coding practices
- Key Confluence and Quip resources

Once installed, the skill is invoked as **`/secfea-intern-onboarding`** inside Claude Code (or by asking Claude onboarding questions — it triggers automatically based on context).

---

## How to install

Add this repo as a marketplace in your AI Expert Suite settings, then enable the plugin.

### Step 1 — Add the marketplace

Open `~/.claude/settings.json` and add the following under `extraKnownMarketplaces`:

```json
"extraKnownMarketplaces": [
  {
    "name": "secfea-claude-plugins",
    "url": "https://github.com/ppalave/secfea-claude-plugins",
    "source": "git"
  }
]
```

### Step 2 — Enable the plugin

In the same `settings.json`, add the plugin to `enabledPlugins`:

```json
"enabledPlugins": {
  "secfea-onboarding@secfea-claude-plugins": true
}
```

### Full example snippet

If you're starting from scratch or want to see everything together:

```json
{
  "extraKnownMarketplaces": [
    {
      "name": "secfea-claude-plugins",
      "url": "https://github.com/ppalave/secfea-claude-plugins",
      "source": "git"
    }
  ],
  "enabledPlugins": {
    "secfea-onboarding@secfea-claude-plugins": true
  }
}
```

### Step 3 — Reload Claude Code

Restart Claude Code (or run `/reload` if supported) for the new marketplace and plugin to take effect.

---

## Using the skill

Once installed, you can invoke the onboarding skill directly:

```
/secfea-intern-onboarding
/secfea-intern-onboarding day1
/secfea-intern-onboarding tools
/secfea-intern-onboarding process
```

Or just ask Claude naturally:
- "What should I do on Day 1?"
- "What Slack channels do I need to join?"
- "How does the sprint process work?"
- "Who is on the SecFea team?"

---

## Maintainer

Maintained by [@ppalave](https://github.com/ppalave). For questions, reach out in `#tab-help-coresvcs-secfeat` on Salesforce Slack.
