# Azure Cost Estimate

## Assumptions

- Region: UAE North
- Currency: USD
- Monthly usage: 730 hours
- Workload: Small containerized churn prediction API
- Estimates are illustrative and may vary by subscription, region, and actual usage.

## Option 1: Azure Kubernetes Service (AKS)

Assumptions:
- AKS Free management tier (no control-plane SLA charge).
- Two Linux Standard_B2s worker nodes.
- One Standard Load Balancer with up to five rules.
- Estimated 5 GB of load-balancer processed data per month.
- $10/month monitoring and logging budget allowance.

| Component | Monthly estimate |
|---|---:|
| 2 x Standard_B2s VMs ($36.43 each) | $72.86 |
| Standard Load Balancer (5 rules, $0.025/hour) | $18.25 |
| Load-balancer data processing (5 GB x $0.005) | $0.03 |
| Monitoring and logging allowance | $10.00 |
| **Estimated AKS total** | **$101.14/month** |

The VM estimate uses a Linux pay-as-you-go rate of approximately $0.0499/hour per B2s VM in UAE North.

## Option 2: Azure Container Apps

Assumptions:
- Consumption plan.
- Minimum replicas set to zero (scale to zero enabled).
- Monthly compute and request usage stays within the subscription's free grants.
- $10/month monitoring and logging budget allowance.
- Managed ingress is used; no separate AKS-style load balancer is included.

| Component | Monthly estimate |
|---|---:|
| Container Apps compute (within free grants, scaled to zero when idle) | $0.00 |
| Monitoring and logging allowance | $10.00 |
| **Estimated Container Apps total** | **$10.00/month** |

Actual Container Apps charges increase when usage exceeds the monthly free grants. Active compute is billed according to allocated vCPU-seconds and GiB-seconds.

## Comparison and Recommendation

| Platform | Estimated monthly cost |
|---|---:|
| AKS | $101.14 |
| Azure Container Apps | $10.00 |

AKS is more suitable when the application needs Kubernetes-level control, custom orchestration, and advanced deployment configurations. Azure Container Apps is more cost-effective for a small API with variable traffic because it can scale to zero and avoid compute charges while idle. For this small churn prediction API, Container Apps is the economical choice, while AKS is preferable when Kubernetes features and control are required.

## Notes

These are planning estimates, not a formal Azure quotation. The $10 monitoring allowance is an assumption, not a quoted Azure Monitor price. Actual monitoring costs depend on data ingestion and retention. Storage, backup, outbound bandwidth, public IP, and other optional resources are excluded.

## Pricing References

- [Azure VM pricing in UAE North](https://www.azurespeed.com/AzureVmPricing/Regions/uaenorth)
- [Azure Load Balancer pricing](https://azure.microsoft.com/en-us/pricing/details/load-balancer/)
- [Azure Container Apps pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/)
- [Azure Monitor Logs cost calculations](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs)
- [Azure Kubernetes Service pricing](https://azure.microsoft.com/en-us/pricing/details/kubernetes-service/)
