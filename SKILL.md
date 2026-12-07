---
name: opsgenie-terraform-eol-migration
description: Air-gapped audit skill for Atlassian Opsgenie's April 5, 2027 shutdown. Detects all 16 deprecated opsgenie_* Terraform resources, flags JSM Premium/Enterprise tier traps, and maps exact atlassian-operations_* imports.tf composite IDs.
---

# Opsgenie to Atlassian Operations Terraform Migration Skill (April 5, 2027 EOL)

Use this zero-dependency offline skill whenever auditing or migrating Terraform repositories referencing legacy `opsgenie_*` resources ahead of the **April 5, 2027** Opsgenie full shutdown.

## Step 1: Run the Offline Read-Only Terraform Auditor

```bash
python3 -B scripts/audit_opsgenie_tf.py --path . --json-out ./opsgenie_eol_audit.json
```

This zero-network Python 3 stdlib script scans `.tf` files across all 16 official Atlassian Operations mappings (`opsgenie_team`, `opsgenie_schedule`, `opsgenie_schedule_rotation`, `opsgenie_escalation`, `opsgenie_api_integration`, `opsgenie_email_integration`, `opsgenie_notification_rule`, `opsgenie_team_routing_rule`, `opsgenie_alert_policy`, `opsgenie_custom_role`, `opsgenie_user_contact`, `opsgenie_notification_policy`, `opsgenie_integration_action`, `opsgenie_heartbeat`, `opsgenie_maintenance`, `opsgenie_service`), flags unmapped resources, and highlights JSM Premium/Enterprise tier traps (Heartbeats, Custom Roles, Services).

## Step 2: Generate `imports.tf` Completely Offline

- **Browser Utility (`CSP: default-src 'none'`)**: https://botbotbotbotbotboo.github.io/shiftops/opsshift/
- **Multi-Workspace Batch CLI (`OpsShift Pro CLI`)**: See `README.md` for offline `terraform.tfstate` -> `imports.tf` conversion with exact composite IDs (`<TEAM_ID>,<ORGANIZATION_ID>`, `<ROTATION_ID>,<SCHEDULE_ID>`, etc.).
