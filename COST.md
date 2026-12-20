# Azure Cost Estimate

## Assumptions

- Region: UAE North for AKS and Azure Monitor.
- Currency: USD.
- Monthly usage: 730 hours.
- Workload: Small containerized churn prediction API.
- Estimates are based on the Azure Pricing Calculator and are illustrative, not formal quotations.

## Option 1: Azure Kubernetes Service (AKS)

Assumptions:
- AKS Free management tier.
- Two Linux Standard_B2s worker VMs.
- Pay-as-you-go pricing for 730 hours per month.
- One Standard Load Balancer with five rules.
- 5 GB of load-balancer processed data per month.
- Azure Monitor Container Insights estimate: one cluster, two nodes, two disks per node, and six pods.
- Estimated monitoring ingestion: 0.31 GB/day for 30 days.

| Component | Monthly estimate |
|---|---:|
| Two Standard_B2s Linux VMs | $72.85 |
| Standard Load Balancer (five rules and 5 GB processed data) | $18.28 |
| Azure Monitor log ingestion | $14.15 |
| **Estimated AKS total** | **$105.28/month** |

The AKS estimate uses the values displayed by the Azure Pricing Calculator. The monitoring estimate assumes 0.31 GB/day of Analytics Logs ingestion for 30 days. Actual log volume and cost depend on monitoring configuration and workload.

## Option 2: Azure Container Apps

Assumptions:
- Region: East US 2 (as selected in the Azure Pricing Calculator).
- Consumption plan.
- Minimum replicas set to zero (scale to zero).
- One vCPU and 1 GiB memory configured in the calculator.
- Zero active usage seconds and zero requests entered, representing an idle month.
- The calculator's monthly free grants are available.

| Component | Monthly estimate |
|---|---:|
| Container Apps compute while idle | $0.00 |
| Requests under the entered idle scenario | $0.00 |
| **Estimated Container Apps total while idle** | **$0.00/month** |

This is an idle-state estimate, not an estimate for continuous or production traffic. Charges may apply when the application is active, usage exceeds the free grants, or additional networking and monitoring resources are used. Azure Monitor costs are not included in this Container Apps estimate.

## Comparison and Recommendation

| Platform | Estimated monthly cost |
|---|---:|
| AKS, including estimated monitoring | $105.28 |
| Container Apps, idle scenario only | $0.00 |

AKS is appropriate when Kubernetes-level control, custom orchestration, and advanced deployment configurations are required. Azure Container Apps is more economical for small or variable workloads because it can scale to zero when idle. For this small churn prediction API, Container Apps can reduce idle compute costs, while AKS is preferable when Kubernetes capabilities and control are required.

## Notes

These are planning estimates, not formal Azure quotations. Actual prices depend on region, subscription, usage, data ingestion, retention, and network traffic. The Container Apps estimate represents an idle month and should not be compared with continuously running AKS capacity as if both had identical workloads. Storage, backup, outbound bandwidth, and other optional resources are excluded unless stated.

## Pricing References

- [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [Azure VM pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/)
- [Azure Load Balancer pricing](https://azure.microsoft.com/en-us/pricing/details/load-balancer/)
- [Azure Container Apps pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/)
- [Azure Monitor Logs cost calculations](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs)
- [Azure Kubernetes Service pricing](https://azure.microsoft.com/en-us/pricing/details/kubernetes-service/)
