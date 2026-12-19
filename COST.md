# Monthly cost estimate: churn-api on Azure

Estimates only. Replace each number with the value from the Azure Pricing Calculator for your region before submitting.

| Item | AKS (2 small nodes) | Container Apps (scale to zero) |
|---|---|---|
| Compute | 2 x B2s nodes: ~$60 | ~$0-10 (pay per use) |
| Load balancer | ~$18 | included |
| Monitoring (Log Analytics / Managed Prometheus) | ~$15 | ~$5 |
| **Total / month** | **~$93** | **~$5-15** |

**When AKS wins:** steady traffic, need for Argo CD/GitOps, custom autoscaling and full control, as in this lab.
**When Container Apps wins:** spiky or low traffic, a small team, no cluster operations, since it scales to zero and costs almost nothing when idle.
**Trade-off:** AKS costs more even when idle and needs operating, but gives control; Container Apps is cheap and simple but less flexible, with cold starts.
