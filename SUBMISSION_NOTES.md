# Submission notes — Movie Picture Pipeline

## Repository implementation

This repository contains the Movie Picture Pipeline starter application and the four GitHub Actions workflows:

| Workflow | File | Purpose |
|---|---|---|
| Frontend Continuous Integration | `.github/workflows/frontend-ci.yaml` | Frontend lint, tests, and Docker build |
| Backend Continuous Integration | `.github/workflows/backend-ci.yaml` | Backend lint, tests, and Docker build |
| Frontend Continuous Deployment | `.github/workflows/frontend-cd.yaml` | Build/push frontend image to ECR and apply frontend Kubernetes manifests |
| Backend Continuous Deployment | `.github/workflows/backend-cd.yaml` | Build/push backend image to ECR and apply backend Kubernetes manifests |

The Kubernetes manifests are under `starter/frontend/k8s` and `starter/backend/k8s`. Terraform infrastructure is under `setup/terraform`.

## Validation observed during the Udacity lab

- Frontend lint and test jobs completed successfully in the recorded GitHub Actions run.
- The frontend Docker image build and push to Amazon ECR completed successfully in a recorded run.
- Kubernetes manifests were applied to the EKS cluster, but the frontend rollout did not become ready. The pods remained Pending because the managed worker node did not register with Kubernetes.
- The EC2 worker's cloud-init logs showed `nodeadm-config.service` failing after an explicit AWS Organizations Service Control Policy denial for `ec2:DescribeInstances` on the `udacity-node-group` role.
- The AWS account also returned an explicit service-control-policy denial for ECR authorization in an earlier GitHub Actions attempt.

These are lab-account authorization/environment blockers, not evidence that the application containers or Kubernetes YAML have successfully deployed. The repository therefore does **not** claim that live frontend/backend URLs are currently available.

## What remains for a fully live deployment

An Udacity/AWS lab administrator must review the organization-level SCP restrictions affecting the worker-node role (including the observed `ec2:DescribeInstances` denial) and any ECR authorization denial. Once the lab policy permits the required operations, rerun the two CD workflows and verify that both deployments reach Ready state and both LoadBalancer services receive reachable endpoints.

## Evidence

See the repository's [GitHub Actions runs](https://github.com/Shrutidesuwar/cd12354-Movie-Picture-Pipeline/actions) for the workflow history. Keep this note with the submission if the lab environment prevents the final EKS rollout; do not present an unavailable service endpoint as a working application URL.
