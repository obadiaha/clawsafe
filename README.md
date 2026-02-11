# ClawSafe - OpenClaw Security Score

Free, privacy-first security analyzer for OpenClaw configurations. Paste your `openclaw.json`, get a security score with actionable remediation steps.

**Live:** [godigitalapps.com/tools/clawsafe](https://godigitalapps.com/tools/clawsafe)

## What It Does

- Analyzes your `openclaw.json` against 30+ security checks
- Generates a 0-100 security score with letter grade (A+ to F)
- Shows findings by severity: Critical, High, Medium, Low, Pass
- Provides specific remediation with code snippets for each finding
- Runs 100% in your browser. Nothing leaves the page.
- Auto-redacts tokens and API keys before analysis

## Security Checks

| Category | Checks | Covers |
|----------|--------|--------|
| **Authentication** | 6 | Gateway auth, token strength, DM policy, CVE-2026-25253, API key storage |
| **Tool Policies** | 8 | Exec security, elevated permissions, browser access, subagent limits, plugins |
| **Network** | 5 | Bind address, port exposure, Tailscale/VPN, CDP ports, gateway mode |
| **Data Protection** | 5 | Log redaction, verbosity, memory search, TTS providers, stream mode |
| **Skills** | 3 | Installed skills, package manager, source restrictions |
| **Operations** | 5+ | Heartbeat interval, agent profiles, subagent permissions, context pruning, model fallbacks |

## Why This Exists

February 2026 has been a wake-up call for OpenClaw security:

- **CVE-2026-25253** (CVSS 8.8): One-click RCE via WebSocket hijacking
- **42,000+ instances** found exposed on Shodan
- **341 malicious ClawHub skills** discovered (ClawHavoc campaign)
- **283 skills** leaking API keys through SKILL.md tricks
- **China's MIIT** issued a national alert about misconfigured instances

Hardening guides exist, but they're passive articles. ClawSafe is interactive: paste your config, see exactly what needs fixing.

## Deploy

Zero build step. Just serve the HTML file.

```bash
# Local
python3 -m http.server 8080
# or
npx serve .

# Vercel
vercel --prod

# Netlify
netlify deploy --prod

# GitHub Pages
# Just push index.html to a gh-pages branch
```

## Privacy

- All analysis runs client-side in JavaScript
- No network requests (except Tailwind CSS CDN and Google Fonts)
- No analytics, cookies, or tracking
- Tokens are auto-redacted before analysis begins
- Config never leaves your browser

## Scoring

Score starts at 100 and deducts points per finding:
- Critical: -15 points
- High: -8 points
- Medium: -4 points
- Low: -2 points
- Info/Pass: 0 points

| Grade | Score | Meaning |
|-------|-------|---------|
| A+ | 95-100 | Excellent hardening |
| A | 85-94 | Strong security posture |
| B | 75-84 | Good baseline, minor issues |
| C | 60-74 | Needs attention |
| D | 40-59 | Significant risks |
| F | 0-39 | Critical issues, immediate action needed |

## Related Tools

- [SkillGuard](https://github.com/godigital/skillguard) - Scan ClawHub skills for malware before installing
- [AI Slop Detector](https://godigitalapps.com/tools/slop-detector) - Check if content looks AI-generated

## Built By

[Go Digital](https://godigitalapps.com) - Simple tools that solve one problem well.

## License

MIT
