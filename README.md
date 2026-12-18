# Medical LLM pipeline on AWS

**A public medical Q&A dataset becomes a small fine-tuned chatbot served from AWS: S3 → EMR/PySpark → QLoRA fine-tune of Llama 3.2 1B → Ollama + OpenWebUI on EC2, with the infrastructure in Terraform.**

Team project for CISC 886 Cloud Computing, Queen's University (Apr – May 2026), team of 3. **I led the team** and built the Terraform infrastructure, the PySpark preprocessing on EMR, the EDA scripts and the QLoRA fine-tuning notebook.

**Stack:** AWS (S3, EMR, EC2, IAM, VPC) · Terraform · PySpark · Python · Unsloth / QLoRA · Llama 3.2 1B · GGUF · Ollama · OpenWebUI · Docker

```
HuggingFace dataset → S3 (raw) → EMR / Spark → S3 (processed) → local GPU (Unsloth QLoRA, 50k sample)
                   → S3 (model artifacts) → EC2 / Ollama → browser / OpenWebUI
```

> **Academic demonstration, not a medical tool.** No clinical accuracy is claimed.

---

## What it does

- **Data:** about 21.2 million source records ([ruslanmv/ai-medical-dataset](https://huggingface.co/datasets/ruslanmv/ai-medical-dataset)) stored in S3 and preprocessed with PySpark on an EMR cluster: length filters, prompt template, seeded 80/10/10 split, Parquet partitioned by split.
- **Training:** QLoRA fine-tuning of `unsloth/Llama-3.2-1B-Instruct` on a local GPU workstation (RTX 5000 Ada, 16 GB VRAM) with 50,000 training and 2,500 validation examples (rank-16 LoRA adapters, 1 epoch).
- **Serving:** the model is exported to GGUF (Q4_K_M), served by Ollama on an EC2 m5.xlarge instance, and used through an OpenWebUI chat interface.
- **Infrastructure as code:** Terraform defines the VPC, two public subnets, internet gateway, security groups, S3 bucket, IAM roles, the EMR cluster and the EC2 instance.

## Decisions

- **Sample 50k examples, not the full corpus.** The cap fits the 16 GB of VRAM on the training workstation while still adapting the model to the domain.
- **Quantize to GGUF Q4_K_M and serve on CPU.** The model runs with Ollama on a standard m5.xlarge instance, with no GPU instance needed for inference.
- **Spot instances for EMR.** The preprocessing cluster (1 master and 2 core m5.xlarge nodes) runs on spot capacity and is torn down after the job.
- **Terraform for what exists, scripts for what runs.** Terraform creates the network, storage, IAM, EMR and EC2 resources; operational commands (`spark-submit`, install scripts, `docker run`) use them.

## Results

| | |
|---|---|
| Source corpus | about 21.2M records (source size, not training size) |
| Training data | 50,000 training and 2,500 validation examples |
| EMR use | about 45 minutes |
| Training loss | about 2.52 → 1.18 at step 1,250 |
| Estimated cost | about $2–3 for the project with proper teardown |

Training loss is not an answer-quality benchmark. A falling loss does not by itself prove better answers.

## Honest limits

- No clinical evaluation was done, and no clinical accuracy is claimed.
- The demo security groups open SSH (22), Ollama (11434) and OpenWebUI (8080) to `0.0.0.0/0`. Restrict them before any real use.
- Model artifacts (LoRA adapter, GGUF file, Modelfile, training log, loss curve) are produced by the notebook and are not stored in this repository.

## Run it

You need an AWS account, Terraform, the AWS CLI and an EC2 key pair. Training needs a GPU with about 16 GB of VRAM.

```bash
cd terraform
terraform init
terraform apply -var="net_id=<your-id>" -var="key_name=<your-key-pair>"
```

Then follow the [implementation tutorial](docs/TUTORIAL.md) for the EMR preprocessing, fine-tuning, EC2 deployment and web interface steps. Tear the resources down when you finish (`terraform destroy`) to stop charges.

## Repo map

```
terraform/   VPC, subnets, security groups, S3, IAM, EMR cluster, EC2 instance
spark/       PySpark preprocessing, EDA scripts, EMR bootstrap actions, smoke tests
colab/       QLoRA fine-tuning notebook (Unsloth)
ec2/         Ollama and OpenWebUI setup scripts and systemd services
docs/        step-by-step implementation tutorial
Cloud_Project.pdf   course report
```

## Team

Mohamed Mahmoud, **Marwan Aly** (team lead), Manar Elabsi · CISC 886 Cloud Computing, Queen's University, 2026.

[Marwan on LinkedIn](https://www.linkedin.com/in/marwanahmedaly/) · [GitHub](https://github.com/marwanahmedaly)

## Licenses and attribution

- Dataset: ruslanmv/ai-medical-dataset (CC-BY 4.0).
- Model: Meta Llama 3.2 1B Instruct, via Unsloth, under the Llama 3.2 Community License.
- No license has been declared for the code in this repository.
