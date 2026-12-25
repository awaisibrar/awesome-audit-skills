# Audit skills for Claude

Three [Agent Skills](https://agentskills.io) that look for bugs ordinary tests tend to miss.

| Skill | Finds | Try asking |
| --- | --- | --- |
| [`money-math-audit`](skills/money-math-audit) | Floating-point amounts, `* 100` on currencies with 0 or 3 decimals, splits that do not add up | "Why is this invoice total off by a cent?" |
| [`rtl-audit`](skills/rtl-audit) | Layouts, icons and mixed text that break in Arabic, Hebrew, Persian or Urdu | "Get this app ready for Arabic" |
| [`ota-update-check`](skills/ota-update-check) | React Native or Expo changes that need a store build, and runtime version mistakes | "Can I ship this over the air?" |

## Install

In Claude Code:

```
/plugin marketplace add awaisibrar/awesome-audit-skills
/plugin install audit-skills@awesome-audit-skills
```

Or copy the folders:

```bash
git clone https://github.com/awaisibrar/awesome-audit-skills.git
mkdir -p ~/.claude/skills
cp -r awesome-audit-skills/skills/* ~/.claude/skills/
```

## Use the scripts on their own

They need only Python 3. They make no network calls and do not modify your files.

```bash
python3 skills/money-math-audit/scripts/scan_money.py path/to/src
python3 skills/rtl-audit/scripts/scan_rtl.py path/to/src
python3 skills/ota-update-check/scripts/check_ota.py <commit of the installed build> --project path/to/app
```

For example:

```
checkout.ts:12: REVIEW const cents = Math.round(price * 100);
    assumes 2 decimals; wrong for JPY (0) and KWD (3)
```

## Limits

The scanners match lines of code. They miss some problems and report some false ones, and their accuracy has not been measured. A clean result does not prove the code is correct. Each `SKILL.md` lists what its script cannot see.

## Tests

```bash
for d in skills/*/scripts; do (cd "$d" && python3 -m unittest discover); done
```

## License

[Apache 2.0](LICENSE)
