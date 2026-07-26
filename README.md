# aws-cfn-pipeline

This repository provides sample CloudFormation templates and scripts for building a CodePipeline-based CI/CD pipeline as Infrastructure as Code (IaC) on AWS.

- Single-account configuration
- Cross-account configuration (deploy to a separate AWS account)
- Basic setup for CodeCommit / CodeBuild / CodePipeline / EventBridge / IAM
- Build and deploy scripts (buildspec) for automated deployment
- Sample application IaC for deployment targets (sample-iac)

---

## Table of Contents

1. [Overview](#overview)
2. [Structure](#structure)
3. [Usage](#usage)
4. [Resources](#resources)
5. [Notes](#notes)

---

## Overview

- This project provides a baseline for implementing a continuous deployment pipeline on AWS using CloudFormation templates.
- It builds a CodePipeline with CloudFormation and enables automatic deployment triggered by source code changes.
- Before deploying to production, review the templates and align IAM policies, permissions, and conditions with your organization's rules.

---

## Structure

```
aws-pipeline/
├── README.md
├── pipelines/
│   ├── single-account/
│   │   ├── pipeline.yml
│   │   ├── iam.yml
│   │   └── eventbridge.yml
│   └── cross-account/
│       ├── pipeline.yml
│       ├── source.yml
│       ├── iam.yml
│       └── eventbridge.yml
├── buildspec/
│   ├── buildspec-build.yml
│   └── buildspec-deploy.yml
└── sample-iac/
    ├── parameters/
    │   ├── dev/
    │   │   ├── common.json
    │   │   └── sns.json
    │   └── prd/
    │       ├── common.json
    │       └── sns.json
    └── stacks/
        ├── iam.yml
        └── sns.yml
```

### pipelines

CloudFormation templates for creating CodePipeline.

* `single-account`
  Sample pipeline that operates within the same AWS account.

* `cross-account`
  Sample cross-account pipeline that deploys to a separate AWS account.

### buildspec

Build and deploy scripts used by CodeBuild. Includes configuration to enable automated deployment.

* `buildspec-build.yml`
  Script for the build phase.

* `buildspec-deploy.yml`
  Script for the deploy phase.

### sample-iac

IaC for sample applications to be deployed. Contains CloudFormation templates and parameter files used in actual deployments.

* `parameters/`
  Environment-specific parameter files (dev, prd).

* `stacks/`
  CloudFormation stack templates (IAM, SNS, etc.).

---

## Usage

### 1. Single-Account Pipeline

```sh
aws cloudformation deploy \
  --template-file ./pipelines/single-account/pipeline.yml \
  --stack-name pipeline-stack \
  --parameter-overrides EnvironmentName=prd SystemName=example \
  --capabilities CAPABILITY_NAMED_IAM
```

### 2. Cross-Account Pipeline

#### a. Source Account

```sh
aws cloudformation deploy \
  --template-file ./pipelines/cross-account/source.yml \
  --stack-name source-stack \
  --parameter-overrides EnvironmentName=prd SystemName=source PipelineAccountId=<PIPELINE_ACCOUNT_ID> PipelineAccountSystemName=example \
  --capabilities CAPABILITY_NAMED_IAM
```

#### b. Pipeline Account

```sh
aws cloudformation deploy \
  --template-file ./pipelines/cross-account/pipeline.yml \
  --stack-name pipeline-stack \
  --parameter-overrides EnvironmentName=prd SystemName=example SourceAccountId=<SOURCE_ACCOUNT_ID> SourceAccountSystemName=source \
  --capabilities CAPABILITY_NAMED_IAM
```

---

## Resources

- CodeCommit repository
- CodeBuild project
- CodePipeline stages (Source → Build → Deploy)
- EventBridge rule
- IAM roles and policies

---

## Notes

- Do not deploy the sample as-is to a production environment.
- Always review the templates and parameters to avoid name conflicts with existing resources and over-provisioned permissions.
- Adjust permissions for `eventbridge`, `iam`, `s3`, `kms`, etc. to follow the principle of least privilege.

---
