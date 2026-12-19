# Monthly cost estimate: churn-api on Azure

Estimates for a small, always-on deployment (about 1 request per second on average), based on Azure Pricing Calculator style list prices, pay-as-you-go, one region. Real prices vary by region and change over time.

| Item | AKS (2 small nodes) | Azure Container Apps (scale to zero) |
|---|---|---|
| Compute | 2 x Standard_B2s nodes: ~$60 | 0.5 vCPU / 1 GiB, about 20% active time: ~$8 |
| Control plane | Free tier: $0 | included |
| Load balancer + public IP | ~$20 | included |
| Container registry (Basic) | ~$5 | ~$5 |
| Monitoring (Log Analytics + managed Prometheus) | ~$15 | ~$5 |
| **Total / month** | **~$100** | **~$18** |

**When AKS wins:** steady or high traffic, when the team already uses Kubernetes, GitOps with Argo CD, custom autoscaling and full control over networking and security, as in this lab.

**When Container Apps wins:** spiky or low traffic and a small team without cluster operations, because it scales to zero and costs almost nothing when idle.

**Trade-off:** AKS costs more even when idle and needs someone to operate it, but gives full control; Container Apps is cheaper and simpler, but less flexible and has cold starts after scaling to zero.
