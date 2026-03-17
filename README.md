# Store Compliance Skill for Claude Code

A Claude Code skill that audits mobile app codebases against **Apple App Store Review Guidelines** and **Google Play Developer Program Policies**, producing a structured compliance report with severity-rated findings.

## What It Does

Run `/store-compliance` in Claude Code and get a full audit report with:

- **BLOCK** findings — will likely cause rejection, fix before submitting
- **WARN** findings — may cause issues, reviewer discretion applies
- **INFO** findings — best practices to reduce rejection risk

Each finding includes the platform (Apple/Google/Both), specific policy reference, file path and line number, and an actionable fix.

## Supported App Types

Works on any mobile app codebase:
- React Native / Expo
- Flutter
- Swift / SwiftUI
- Kotlin / Jetpack Compose
- Xamarin / MAUI

With deep-dive checklists for:
- Cryptocurrency / Blockchain / Web3
- Financial Services / Payments
- Subscriptions / IAP
- User-Generated Content / Social
- Kids / Education
- Feature Completeness (always runs)

## Installation

Copy the skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/joaoCarvalho1000/store-compliance-skill.git
cp -r store-compliance-skill ~/.claude/skills/store-compliance
```

Or symlink for easier updates:

```bash
git clone https://github.com/joaoCarvalho1000/store-compliance-skill.git ~/store-compliance-skill
ln -s ~/store-compliance-skill ~/.claude/skills/store-compliance
```

## Usage

Open Claude Code in your mobile app's root directory and run:

```
/store-compliance
```

The audit takes 3-5 minutes depending on codebase size. Output is a markdown report you can paste into a ticket, PR, or doc.

### Update Policy References

Store guidelines change regularly. To refresh the reference files:

```
/store-compliance
> update guidelines
```

## What's Inside

```
store-compliance/
├── SKILL.md                          # Skill instructions (the audit logic)
└── references/
    ├── apple-guidelines.md           # Apple App Store Review Guidelines
    └── google-play-policies.md       # Google Play Developer Program Policies
```

## Key Areas Covered

| Category | Apple | Google |
|----------|-------|--------|
| Privacy Policy | 5.1.1(i) | Required |
| Permissions | Info.plist, entitlements | Manifest, runtime |
| Payments & IAP | 3.1.1 - 3.1.5 | Billing policy |
| Authentication | Sign in with Apple | Account deletion |
| Data Collection | Privacy manifest, ATT | Data Safety section |
| Crypto/Blockchain | 3.1.5 (wallets, mining, exchanges) | Financial Services, Blockchain Content |
| Feature Completeness | 2.1 | Minimum Functionality |
| Subscriptions | 3.1.2 | Subscriptions policy |
| UGC / Social | 1.2 | UGC policy |
| Kids / Education | 1.3, 5.1.4 | Families policy |

## Requirements

- [Claude Code](https://claude.ai/claude-code) installed
- No other dependencies

## License

MIT
