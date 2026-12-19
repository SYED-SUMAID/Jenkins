# Jenkins GitHub Webhooks

## Introduction

GitHub Webhooks allow Jenkins to automatically detect changes in a GitHub repository and trigger pipeline execution.

Instead of manually starting a Jenkins job every time new code is pushed, GitHub sends an HTTP notification to Jenkins whenever a configured event occurs.

This makes the CI/CD process faster and reduces manual work.

## How It Works

The basic workflow is:

Developer → GitHub → Webhook → Jenkins → Pipeline Execution

1. A developer pushes new code to GitHub.
2. GitHub detects the repository event.
3. GitHub sends an HTTP POST request to the configured Jenkins webhook endpoint.
4. Jenkins receives the notification.
5. Jenkins identifies the associated job and starts the pipeline.
6. The pipeline executes its defined stages.

## Common GitHub Events

Webhooks can be configured to trigger Jenkins for different repository events.

- Push: Triggers a pipeline when new commits are pushed.
- Pull Request: Triggers a pipeline when a pull request is opened or updated.
- Branch Creation: Detects the creation of a new branch.
- Release: Triggers automation when a new release is published.

The selected events depend on the project's CI/CD requirements.

## Configuring GitHub Webhooks

A basic webhook integration requires configuration on both GitHub and Jenkins.

### GitHub Configuration

1. Open the required GitHub repository.
2. Navigate to Settings.
3. Select Webhooks.
4. Click Add Webhook.
5. Enter the Jenkins webhook endpoint.
6. Select the required content type, usually `application/json`.
7. Choose the events that should trigger the webhook.
8. Save the configuration.

### Jenkins Configuration

1. Open the Jenkins dashboard.
2. Select the required pipeline job.
3. Configure the GitHub integration or webhook trigger.
4. Connect the correct GitHub repository.
5. Save the job configuration.

The exact trigger configuration depends on the Jenkins job type and plugins being used.

## Jenkins Pipeline Trigger

A Jenkins pipeline can be configured to start automatically when GitHub sends a webhook notification.

For example, a Declarative Pipeline can use:

```groovy
pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
            }
        }
    }
}
```

The `githubPush()` trigger is commonly used with the GitHub plugin to start a pipeline when a push event is received.

## Human Approval in CI/CD

Not every pipeline stage should execute automatically, especially when deploying to production.

Jenkins provides an `input` step that pauses pipeline execution until an authorized person approves the next operation.

For example:

```groovy
stage('Production Approval') {
    steps {
        input message: 'Approve production deployment?',
              ok: 'Approve'
    }
}
```

After approval, Jenkins continues with the remaining pipeline stages.

This allows development and testing to remain automated while keeping production deployment under human control.

## Webhook Security

Webhook endpoints should be protected against unauthorized requests.

Important practices include:

- Use HTTPS for webhook communication.
- Configure webhook secrets where supported.
- Restrict access to Jenkins.
- Avoid exposing unnecessary Jenkins endpoints.
- Review webhook delivery history.
- Use appropriate authentication and authorization.

## Benefits

- Automatically starts pipelines after code changes.
- Reduces manual job execution.
- Speeds up development workflows.
- Provides faster feedback to developers.
- Supports continuous integration.
- Connects GitHub directly with Jenkins automation.

## Conclusion

GitHub Webhooks provide a simple way to connect source code changes with Jenkins pipeline execution.

By combining automatic triggers with testing and human approval stages, teams can build a controlled CI/CD workflow that automates routine operations without removing human control over important production releases.