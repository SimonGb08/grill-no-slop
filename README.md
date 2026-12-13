# grill-no-slop

A Claude skill that questions you before it writes, then keeps the text free of AI clichés. It merges three skills into one, with their duplicates removed and their contradictions settled.

| Mode | What it does | Try |
|---|---|---|
| Grill | Interviews you about a plan, one decision at a time | "Grill me on this plan" |
| Write | Asks for missing facts, then drafts | "Write a launch post for my game" |
| Edit | Fixes a draft with the fewest changes and keeps your voice | "Make this sound less AI" |
| Detect | Lists slop patterns with quotes, without rewriting | "Is this slop?" |

It never invents facts to sound human. It also makes no promise about AI detectors.

## Install

```bash
git clone https://github.com/SimonGb08/grill-no-slop
mkdir -p ~/.claude/skills
cp -r grill-no-slop/skills/grill-no-slop ~/.claude/skills/
```

Turn off the three original skills if you have them, since they trigger on the same requests.

## Credits

- [no-ai-slop](https://github.com/petergyang/no-ai-slop) by Peter Yang (MIT): editing principles, pattern list, checklist.
- [anti-ai-slop-writing](https://github.com/jalaalrd/anti-ai-slop-writing) by Jalaaldeen (MIT): writing rules, banned words.
- [grilling](https://github.com/mattpocock/skills) by Matt Pocock (MIT): the interview method. The one-question-at-a-time format was inspired by [RobMitt/grill-me-skill](https://github.com/RobMitt/grill-me-skill).

## License

[MIT](LICENSE)
