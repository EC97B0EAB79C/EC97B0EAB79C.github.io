---
title: GitLab CI/CD Pipeline
---
A pipeline is the set of jobs that GitLab runs for your project. You need a project on a GitLab server and a [[Guide/GitLab/GitLab Runner|runner]] with the `docker` executor. These steps are for GitLab 19.7.

## First Pipeline

Create `.gitlab-ci.yml` in the top folder of the project:

```yaml
stages:
  - build
  - test

default:
  image: python:3.13
  before_script:
    - python --version

build:
  stage: build
  script:
    - mkdir -p dist
    - echo "Built from $CI_COMMIT_SHORT_SHA" > dist/result.txt
  artifacts:
    paths:
      - dist/
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

test:
  stage: test
  script:
    - cat dist/result.txt
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

Push the file. The jobs are in **Build > Pipelines**.

| Key             | Use                                                       |
|:--------------- |:--------------------------------------------------------- |
| `stages`        | The order of the jobs. A stage starts after the one before. |
| `default`       | Values for all jobs.                                      |
| `before_script` | Commands that run before `script`.                        |
| `artifacts`     | Files that GitLab keeps. Jobs of later stages get them.   |
| `rules`         | When the job runs.                                        |

Use `rules` in place of `only`, which is deprecated. The rule above replaces `only: - main`.

## Clone a Different Private Project

In these examples, the pipeline is in `my-group/my-project` and clones `my-group/my-library`.

### With the Job Token

This way needs no key. Each job has a token in `CI_JOB_TOKEN`.

1. Open `my-group/my-library`, the project that you clone.
2. Open **Settings > CI/CD > Job token permissions**.
3. In **CI/CD job token allowlist**, add `my-group/my-project`.
4. Add this job to `.gitlab-ci.yml` of `my-group/my-project`:
   ```yaml
   clone:
     stage: test
     script:
       - git clone "$CI_SERVER_PROTOCOL://gitlab-ci-token:$CI_JOB_TOKEN@$CI_SERVER_FQDN/my-group/my-library.git"
       - ls my-library
   ```

The user who starts the pipeline must have access to `my-group/my-library`.

### With an SSH Key

1. Make a key for this use only:
   ```bash
   ssh-keygen -t ed25519 -f deploy_key -N "" -C "ci-deploy"
   ```
2. In `my-group/my-library`, open **Settings > Repository > Deploy keys**. Add the text of `deploy_key.pub`.
3. Get the host key of your server on your computer:
   ```bash
   ssh-keyscan gitlab.example.com > known_hosts
   ssh-keygen -lf known_hosts
   ```
4. Compare the fingerprints with the ones on `https://gitlab.example.com/help/instance_configuration`.
5. In `my-group/my-project`, open **Settings > CI/CD > Variables**. Add two variables of the type **File**:

   | Key               | Value                                             |
   |:----------------- |:------------------------------------------------- |
   | `SSH_PRIVATE_KEY` | The text of `deploy_key`, with the last line end. |
   | `SSH_KNOWN_HOSTS` | The text of `known_hosts`.                        |

6. Delete `deploy_key` from your computer.
7. Add this job:
   ```yaml
   clone-ssh:
     stage: test
     before_script:
       - eval "$(ssh-agent -s)"
       - chmod 400 "$SSH_PRIVATE_KEY"
       - ssh-add "$SSH_PRIVATE_KEY"
       - mkdir -p ~/.ssh
       - cp "$SSH_KNOWN_HOSTS" ~/.ssh/known_hosts
     script:
       - git clone git@gitlab.example.com:my-group/my-library.git
       - ls my-library
   ```

A host key that `ssh-keyscan` gets inside the job is not checked, so steps 3 to 5 do it one time with a check.

If your server uses a different SSH port, such as 2424, use `ssh-keyscan -p 2424`. Then clone from `ssh://git@gitlab.example.com:2424/my-group/my-library.git`.

## Start a Pipeline from a Different Project

A webhook of one project can start the pipeline of a different project.

1. In the project with the pipeline, open **Settings > CI/CD > Pipeline trigger tokens**. Add a token.
2. In the other project, open **Settings > Webhooks** and add a webhook.
3. Use this URL:
   ```text
   https://gitlab.example.com/api/v4/projects/<project_id>/ref/main/trigger/pipeline?token=<token>
   ```
   `<project_id>` is the number of the project with the pipeline. A job can show it with `echo $CI_PROJECT_ID`.
4. Select the events that start the pipeline, for example **Push events**.

You can test the URL from a terminal:
```bash
curl --request POST "https://gitlab.example.com/api/v4/projects/<project_id>/ref/main/trigger/pipeline?token=<token>"
```

The reply contains the ID of the new pipeline. Keep the token secret: each person who has it can start your pipeline.
