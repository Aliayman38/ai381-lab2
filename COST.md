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

## Lab 6: the LLM (qwen2.5:3b on Ollama, CPU only)

Measured with `python -m llm.benchmark` (8 requests per level). Price for the cloud size: $0.216 per hour, Azure Container Apps, 2 vCPU / 4 GiB while running. The cloud-size run used the image from GHCR on the laptop with `--cpus 2 --memory 4g` (Option B).

| Where | Concurrency | TTFT median (s) | Tokens/s (all requests) | $ per 1M tokens |
|---|---|---|---|---|
| Laptop, i3-1115G4 CPU | 1 | 0.16 | 7.3 | electricity only |
| Laptop, i3-1115G4 CPU | 4 | 21.60 | 9.4 | electricity only |
| Cloud size, 2 vCPU / 4 GiB | 1 | 0.14 | 7.5 | 8.04 |
| Cloud size, 2 vCPU / 4 GiB | 4 | 21.24 | 9.4 | 6.37 |

Cold start, measured on the laptop with the image already pulled: the server answered after 25 s and the first generated answer arrived after 129 s.

**When a hosted API wins:** almost always at this size. The server costs $0.216 x 720 hours = $155.52 per month if it runs all the time, and at 9.4 tokens/s it can produce at most about 24.4M tokens in that month. So $6.37 per 1M tokens is its best case, only when it is busy every second. At 10% use the same tokens cost about $64 per 1M. Any hosted API that charges less than $6.37 per 1M output tokens is cheaper at every traffic level.

**When our own server still makes sense:** customer data must not leave our infrastructure, or a GPU raises tokens per second enough to lower the price per token. Scale to zero removes the idle cost, but the first user then waits for the cold start (129 s here).
