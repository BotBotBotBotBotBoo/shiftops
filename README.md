# ShiftOps — Air-Gapped Opsgenie Terraform Migrator & Sentry +208% Escape Suite

Zero-backend, zero-telemetry DevOps migration utilities built for SRE and platform engineering teams facing forced vendor shutdowns and extreme SaaS price increases.

- **Live Air-Gapped Web Toolkit**: https://botbotbotbotbotboo.github.io/shiftops/
- **OpsShift (Opsgenie EOL April 5, 2027 -> `atlassian-operations_*` `imports.tf`)**: https://botbotbotbotbotboo.github.io/shiftops/opsshift/
- **SentryShift (Sentry 2026 +208% Escape Calculator, GlitchTip/Bugsink Compose & SDK Audit)**: https://botbotbotbotbotboo.github.io/shiftops/sentryshift/
- **ModelShift (OpenAI GPT-4o / 4.1 Jan 14, 2027 & Claude 4.5 API Deprecation Guard + Auto-Codemod)**: https://botbotbotbotbotboo.github.io/llm-deprecation-guard/ ([GitHub Action](https://github.com/BotBotBotBotBotBoo/llm-deprecation-guard))
- **ShopifyShift (Shopify Jan 1 / Mar 1, 2027 ScriptTag & Expiring Token Migrator)**: https://botbotbotbotbotboo.github.io/shopify-scripttag-migrator/ ([GitHub Action](https://github.com/BotBotBotBotBotBoo/shopify-scripttag-migrator))
- **AI Coding Agent Skill**: [`SKILL.md`](./SKILL.md) (Claude Code / Cursor / Codex CLI compatible)
- **Machine Index (`llms.txt`)**: https://botbotbotbotbotboo.github.io/shiftops/llms.txt

---

## 1. Opsgenie Shutdown (April 5, 2027) — Free GitHub Action Auditor

Run a read-only, zero-network audit directly inside your Terraform repository to detect all 16 deprecated `opsgenie_*` resources, flag Jira Service Management (JSM) Premium/Enterprise tier traps, and list exact `imports.tf` composite ID formats:

```yaml
name: Opsgenie EOL Terraform Audit
on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: BotBotBotBotBotBoo/shiftops@v1
        with:
          path: "."
          fail-on-found: "false"
```

### Official 16-Resource Mapping Coverage

| Legacy `opsgenie_*` | Target `atlassian-operations_*` | Required `imports.tf` ID Format |
| --- | --- | --- |
| `opsgenie_team` | `atlassian-operations_team` | `<TEAM_ID>,<ORGANIZATION_ID>` |
| `opsgenie_schedule` | `atlassian-operations_schedule` | `<SCHEDULE_ID>` |
| `opsgenie_schedule_rotation` | `atlassian-operations_schedule_rotation` | `<ROTATION_ID>,<SCHEDULE_ID>` |
| `opsgenie_escalation` | `atlassian-operations_escalation` | `<ESCALATION_ID>,<TEAM_ID>` |
| `opsgenie_api_integration` | `atlassian-operations_api_integration` | `<INTEGRATION_ID>` |
| `opsgenie_email_integration` | `atlassian-operations_email_integration` | `<INTEGRATION_ID>` |
| `opsgenie_notification_rule` | `atlassian-operations_notification_rule` | `<NOTIFICATION_RULE_ID>` |
| `opsgenie_team_routing_rule` | `atlassian-operations_routing_rule` | `<ROUTING_RULE_ID>,<TEAM_ID>` |
| `opsgenie_alert_policy` | `atlassian-operations_alert_policy` | `<ALERT_POLICY_ID>,<TEAM_ID>` or `<ALERT_POLICY_ID>` |
| `opsgenie_custom_role` | `atlassian-operations_custom_role` | `<CUSTOM_ROLE_ID>` |
| `opsgenie_user_contact` | `atlassian-operations_user_contact` | `<USER_CONTACT_ID>` |
| `opsgenie_notification_policy` | `atlassian-operations_notification_policy` | `<NOTIFICATION_POLICY_ID>,<TEAM_ID>` |
| `opsgenie_integration_action` | `atlassian-operations_integration_action` | `<INTEGRATION_ACTION_ID>,<INTEGRATION_ID>` |
| `opsgenie_heartbeat` | `atlassian-operations_heartbeat` | `<HEARTBEAT_NAME>,<TEAM_ID>` |
| `opsgenie_maintenance` | `atlassian-operations_maintenance` | `<MAINTENANCE_ID>,<TEAM_ID>` or `<MAINTENANCE_ID>` |
| `opsgenie_service` | `atlassian-operations_service` | `<SERVICE_ID>` |

---

## 2. Commercial CLI & Atlassian Solution Partner Licensing

All browser utilities and the GitHub Action auditor are free and 100% air-gapped (`Content-Security-Policy: default-src 'none'`). For CI/CD batch conversion across multi-workspace Terraform states or white-label partner delivery:

- **Team Pro CLI License ($99 one-time, MoR invoice)**: [Get Instant Access](https://buy.polar.sh/polar_cl_SMbyHncgKGWiURLVIoobpbPATSAS8Es1hKLxp0F8YSS)
- **Solution Partner White-Label License ($499 one-time)**: [Get Partner License](https://buy.polar.sh/polar_cl_ZW6dT8Sxs3vYwkcBTfeE8bGkHb66HvhXa53m219CA5w)
- **Full Exclusive Source Buyout ($1,999 one-time)**: [Acquire Full Bundle](https://buy.polar.sh/polar_cl_hrAoVtukwVewkB7zZGxLyU45cWvOUUZtz0p2D2ql024)

---

## 3. Security & Privacy Posture

- **Zero Server Uploads**: All `.tfstate` and `Sentry.init()` parsing executes purely inside local browser memory or offline Python 3 stdlib.
- **Zero External Dependencies**: No npm packages, no CDN scripts, no cookies, no third-party analytics.
- **Independent Utility**: Not affiliated with Atlassian, Sentry, or HashiCorp.
