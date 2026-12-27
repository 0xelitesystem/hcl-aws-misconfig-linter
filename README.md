# hcl-aws-misconfig-linter

Browser-based linter for Terraform/HCL. Paste a `.tf` file, get findings on common AWS misconfigurations and embedded secrets.

**Live demo:** https://0xelitesystem.github.io/hcl-aws-misconfig-linter/

Single HTML file. No build step, no dependencies, no network calls.

## Use

1. Paste the contents of one or more `.tf` files into the Terraform HCL box, or click a sample button (S3 + SG, RDS + Lambda, IAM + KMS).
2. Click Lint.
3. Read the findings, each tagged with a severity from critical to info. A value a check needs that comes from a variable or a function is marked not checked, never safe, and so is a block this tool has no rules for.
4. Click Clear to start again.

## Why this exists

A public bucket or an open security group usually starts as one line of Terraform, and the full scanners need an install and a CI step before they tell you anything. This gives a quick second look at a pasted file in the browser. It is one HTML file with no dependencies, no tracking and no network calls, released under MIT.

## What it checks

Resource-level rules across common AWS resource types, including:

- **`aws_s3_bucket`**, public ACLs, missing versioning, missing server-side encryption, missing block-public-access
- **`aws_security_group`**, ingress from `0.0.0.0/0` or `::/0` on sensitive ports (such as 22, 3389, 3306, 5432, 6379 and 27017) or on a port range that covers one, egress to `0.0.0.0/0` or `::/0` on all ports. Every CIDR in a list is read, and the same checks run on `aws_security_group_rule` and `aws_vpc_security_group_ingress_rule` / `egress_rule`.
- **`aws_db_instance` / `aws_rds_cluster`**, `publicly_accessible = true`, missing `storage_encrypted`, missing `backup_retention_period`, default master usernames
- **`aws_iam_policy`, `aws_iam_role_policy`, `aws_iam_user_policy`, `aws_iam_group_policy` and the `aws_iam_policy_document` data source**, `Action: "*"`, `Resource: "*"` with no `Condition`
- **`aws_instance`**, IMDSv1 not disabled, public IP on private subnets, missing root-volume encryption
- **`aws_lambda_function`**, environment variables that look like secrets, missing tracing, no reserved concurrency
- **`aws_kms_key`**, key rotation off or unset, no deletion window set, a key policy open to any principal, or through `NotPrincipal` to all but the listed ones, with no `Condition` that limits who can use it. A key policy from `file()`, a variable or a policy document not in the paste is marked not checked.
- **`aws_cloudtrail`**, single-region trails, no log file validation, no KMS encryption

Plus a secret check that flags AWS access key IDs, private key headers and Stripe, GitHub and Slack tokens anywhere in the paste, and secret-named or high-entropy values in `locals`, `variable` defaults, module arguments and provider blocks.

## Severity scale

| Tag | Meaning |
|-----|---------|
| critical | Public exposure of data or credentials, hardcoded secrets |
| high | Encryption disabled, broad network exposure, missing audit logging |
| medium | Missing defense-in-depth control |
| low | Hygiene (missing tracing, no KMS deletion window set, default master usernames) |
| info | Pattern flagged for review without strong recommendation |

## What this is NOT

Not a replacement for `tfsec`, `checkov`, or `terrascan`. It does a single-file static parse, so it cannot follow `module` references, expand variables across files, or evaluate `for_each` expansions. Use it for quick pull-request review or a second pair of eyes; pin the heavy tools in CI.

## Privacy

The HCL you paste stays in the browser. No analytics, no storage, no network requests after page load.

One exception to "no storage": your light or dark theme choice is saved in localStorage under the key `theme`.

## Run locally

```
git clone https://github.com/0xelitesystem/hcl-aws-misconfig-linter
cd hcl-aws-misconfig-linter
```

Open `index.html` in any browser. Or serve the folder and visit http://localhost:8000:

```
python -m http.server 8000
```

## Build

No build step. The whole tool is one `index.html` file with inline CSS and JavaScript.

## Samples

Three sample buttons load: a public S3 bucket with an open security group; an RDS instance and a Lambda function with hardcoded secrets; and a wildcard IAM policy with a KMS key and a CloudTrail trail.

## Related repositories

Part of a 10-repo security audit set.

Browser-based audit tools:
- [iam-policy-risk-flagger](https://github.com/0xelitesystem/iam-policy-risk-flagger)
- [kubernetes-manifest-security-scanner](https://github.com/0xelitesystem/kubernetes-manifest-security-scanner)
- [session-cookie-auditor](https://github.com/0xelitesystem/session-cookie-auditor)
- [redos-evil-input-finder](https://github.com/0xelitesystem/redos-evil-input-finder)

Reference collections:
- [incident-runbook-skeletons](https://github.com/0xelitesystem/incident-runbook-skeletons)
- [ai-llm-security-audit](https://github.com/0xelitesystem/ai-llm-security-audit)
- [api-security-audit-checklist](https://github.com/0xelitesystem/api-security-audit-checklist)
- [secrets-leak-response-runbook](https://github.com/0xelitesystem/secrets-leak-response-runbook)
- [threat-modeling-worksheets](https://github.com/0xelitesystem/threat-modeling-worksheets)

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. See [LICENSE](LICENSE).
