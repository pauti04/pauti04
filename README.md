## Hi, I'm Parth 👋

I build cloud-cost / FinOps / ML-infra tooling. Currently looking for full-time roles in those areas — feel free to reach out.

### 🧬 [CostDNA](https://github.com/pauti04/CostDNA) — natural-language agent for AWS cost attribution

Live demo: **[cost-dna.vercel.app](https://cost-dna.vercel.app)**

![CostDNA agent answering with real per-team spend](https://raw.githubusercontent.com/pauti04/CostDNA/main/docs/images/live-demo.gif)

Open-source agent that infers AWS resource ownership from behavioral patterns (CloudTrail, IAM, VPC flow, cost time-series) using a GraphSAGE GNN, then exposes the results as a chat interface with 9 callable tools.

The most defensible thing about it: I caught **label leakage in two published cloud datasets** (Microsoft Azure 2.6M VMs, Microsoft Philly 117K jobs) by auditing my own results before claiming them, and published the honest behavioral accuracy alongside the inflated first-cut numbers.

**Stack:** Python · PyTorch + PyG · sentence-transformers · OpenAI/Anthropic SDKs · Next.js · Vercel · Terraform · Docker · GitHub Actions

---

### Reach me

- 📧 parth.auti@gmail.com
