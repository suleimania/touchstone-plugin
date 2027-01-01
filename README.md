# TouchStone Plugin

TouchStone measures a public website across eight layers and returns one score out of 100 with a fix list. This plugin connects Claude to TouchStone and teaches it the loop: measure, fix, deploy, measure again.

It contains one remote connector (`https://traverta.dev/api/mcp`, no account needed) and one skill. It runs no code on your computer.

## Install

In Claude Code:

```
/plugin install touchstone --marketplace suleimania/touchstone-plugin
```

## Use

Ask in plain words:

- "Measure example.com and fix what fails in this repository."
- "Find the broken links on example.com."
- "Which AI bots can read example.com?"
- "Measure example.com every Monday and tell me if the score drops."

## What Is Sent

TouchStone receives the public address you ask about and reads that site the way a visitor does. For some checks the address also goes to independent measurement services, and some of them keep a public history. Your code and files are not sent. A completed measurement is saved as an unlisted record that opens only with its number.

Privacy notice: https://traverta.dev/en/privacy

Setup guide and limits: https://traverta.dev/en/touchstone-mcp
