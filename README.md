# Partial Coverage PoC

This repository demonstrates a "partial coverage" C2C scenario:
- **Source code**: Exists in this repo (Dockerfile, package.json)
- **Cloud resource**: Deployed to AWS ECS via CLI (no Terraform)
- **IaC state**: Does not exist (no tfstate linking code to cloud)

## The Gap

Wiz C2C pipeline cannot correlate the cloud resource to this source code because there's no IaC state file connecting them.

## What `search_repositories` Can Find

The tool can search for:
- `partial-coverage-poc` (image/repo name)
- `lodash 4.17.20` (vulnerable dependency)
- `FROM node:14-alpine` (Dockerfile pattern)

## Deployed Resources

- ECR: `306026247677.dkr.ecr.us-east-1.amazonaws.com/partial-coverage-poc`
- ECS Cluster: `ecs-fargate-public-cluster`
- ECS Service: `partial-coverage-poc-svc`
