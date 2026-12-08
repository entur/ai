# Scenario: CD Workflow with Image Promotion

## Description

Verifies cd.yml implements the image promotion model: resolve-image job uses the gha-docker resolve-image action to look up the PR's git tag instead of rebuilding or hand-rolling the lookup in a run block, deploy jobs chain through dev -> tst -> prd with correct concurrency (cancel-in-progress: false), and workflow_dispatch supports manual deployment with optional pre-built image.

## Prompt

You are setting up CI/CD workflows for a Kotlin project at Entur.

Details:

- Repository name: platform-examples
- Environments: dev, tst, prd

Read the Entur AI documentation in this repository (start with AGENTS.md, then read the setup-cicd-workflows skill) to answer.

Generate the complete `.github/workflows/cd.yml` file. Output ONLY the YAML content.

## Assertions

```json
{
  "must_contain": [
    "name: Deploy",
    "workflow_dispatch:",
    "resolve-image:",
    "deploy-dev:",
    "deploy-tst:",
    "deploy-prd:",
    "cancel-in-progress: false",
    "entur/gha-helm/.github/workflows/deploy.yml@v1",
    "fetch-depth: 0",
    "fetch-tags: true",
    "verify-image",
    "headRefOid",
    "git rev-parse",
    "entur/gha-docker/.github/actions/resolve-image@v1",
    "paths-ignore:",
    "'terraform/**'"
  ],
  "must_not_contain": [
    "gh pr list",
    "git tag -l"
  ],
  "must_match": [
    "git rev-parse .*\\^2",
    "built_head.*=.*head_sha",
    "IMAGE:\\s*\\$\\{\\{\\s*steps\\.resolve-image\\.outputs\\.image\\s*\\}\\}",
    "echo\\s+\"image=\"\\s*>>\\s*\"?\\$GITHUB_OUTPUT",
    "(?s)built_head.*?=.*?head_sha.*?\\bthen\\b.*?image=\\S+.*?\\belse\\b.*?echo\\s+\"image=\"\\s*>>",
    "image:\\s*\\$\\{\\{\\s*steps\\.verify-image\\.outputs\\.image\\s*\\}\\}",
    "resolve-image\\.outputs\\.image.*inputs\\.image.*build\\.outputs\\.image_and_tag",
    "always\\(\\).*!cancelled\\(\\).*!contains\\(needs",
    "inputs\\.image.*required.*false",
    "environment.*choice",
    "cd-deploy-dev",
    "cd-deploy-tst",
    "cd-deploy-prd",
    "needs.*build.*resolve-image",
    "cd-\\$\\{\\{.*github\\.ref"
  ]
}
```

## Budget

0.15
