# Findings

Record every issue you spot here — **even if you don't fix it**. This is scored.

For each, a one-liner is enough: where it is, why it's a problem, and (if you didn't fix it)
what you would do. Severity tags (blocker / should-fix / nice-to-have) are welcome.

## Task 1 — Kubernetes

| # | File / area | Issue | Severity | Fixed? | Notes / how you'd fix |
|---|-------------|-------|----------|--------|-----------------------|
| 1 | kubernetes/helm-charts/api-service/templates/deployment.yaml | YAML indentation error caused Helm rendering failure | blocker | Yes | Corrected container ports and env section indentation |
| 2 | kubernetes/gitops/sandbox/api-service/kustomization.yaml | Namespace "apps" referenced but namespace did not exist | blocker | Yes | Created namespace using kubectl create namespace apps |
| 3 | MongoDB deployment | Application expected replica set rs0 but MongoDB was not initialized | blocker | Yes | Initialized replica set using rs.initiate() and verified PRIMARY state |

## Task 2 — Terraform

| # | File / area | Issue | Severity | Fixed? | Notes / how you'd fix |
|---|-------------|-------|----------|--------|-----------------------|
| 1 | terraform/modules/mongodb-instance/main.tf | Typo in variable reference (var.disk_siz_gb) caused terraform validate to fail | blocker | Yes | Updated variable reference to var.disk_size_gb and verified terraform validate passes |


## Task 3 — Chef

| # | File / area | Issue | Severity | Fixed? | Notes / how you'd fix |
|---|-------------|-------|----------|--------|-----------------------|
| 1 | chef/cookbooks/mongodb/recipes/default.rb | Replica set initialization was not idempotent and would run on every Chef execution | blocker | Yes | Added not_if guard to prevent rs.initiate() from running when replica set is already initialized |
| 2 | chef/cookbooks/mongodb/templates/mongod.conf.erb | MongoDB authorization was disabled | blocker | Yes | Enabled MongoDB authorization to require authentication |
| 3 | chef/cookbooks/mongodb/attributes/default.rb | Hardcoded admin password stored in cookbook attributes | should-fix | No | Store credentials in encrypted data bags, Vault, or a secrets management solution |
| 4 | chef/cookbooks/mongodb/templates/mongod.conf.erb | MongoDB bindIp configured as 0.0.0.0 exposes service on all interfaces | should-fix | No | Restrict bindIp to required private network interfaces in production |

## Anything you'd do with more time
- Add automated namespace creation to manifests
- Add readiness validation to deployment pipeline
- Document MongoDB replica set initialization steps
