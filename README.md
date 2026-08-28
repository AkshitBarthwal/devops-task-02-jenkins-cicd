# DevOps Task 02 — Jenkins CI/CD Pipeline

A CI/CD project demonstrating how Jenkins automates testing, Docker image creation, application deployment, and health checks for a Node.js application.

## Objective

The objective of this project is to create a simple Jenkins CI/CD pipeline that:

- Gets source code from GitHub
- Installs project dependencies
- Runs automated tests
- Builds a Docker image
- Deploys the application in a Docker container
- Performs an application health check
- Automatically starts a new build when Jenkins detects a GitHub change

## Technologies Used

| Technology | Purpose |
|---|---|
| Jenkins | CI/CD automation |
| Git & GitHub | Source code management |
| Node.js | Application runtime |
| Express.js | Web application |
| Jest | Automated testing |
| Docker | Containerization |
| Linux / Ubuntu | Development environment |
| Bash | Command-line operations |

## Project Structure

```text
devops-task-02-jenkins-cicd/
│
├── screenshots/
│   ├── 01-project-setup.png
│   ├── 02-application-running.png
│   ├── 03-automated-tests-passed.png
│   ├── 04-docker-build-success.png
│   ├── 05-docker-container-running.png
│   ├── 06-jenkins-pipeline-success.png
│   ├── 07-jenkins-poll-scm-config.png
│   ├── 08-jenkins-automatic-build-stage-view.png
│   ├── 09-jenkins-scm-trigger.png
│   └── 10-jenkins-deployment-health-success.png
│
├── src/
│   └── app.js
├── tests/
│   └── app.test.js
├── Dockerfile
├── Jenkinsfile
├── package.json
├── package-lock.json
└── README.md
```

## Application

The project contains a simple Node.js application running on port `3000`.

### Main endpoint

```text
GET /
```

Example response:

```json
{
  "message": "Jenkins CI/CD Pipeline is working!",
  "status": "success"
}
```

### Health endpoint

```text
GET /health
```

Example response:

```json
{
  "status": "healthy"
}
```

## Automated Testing

Jest is used for automated testing.

Run the tests with:

```bash
npm test
```

The tests verify the main application and health endpoints.

## Docker

### Build the image

```bash
docker build -t devops-task-02-jenkins-cicd:latest .
```

### Run the container

```bash
docker run -d --name devops-task-02-app -p 3000:3000 devops-task-02-jenkins-cicd:latest
```

### Check the container

```bash
docker ps
```

### Check logs

```bash
docker logs devops-task-02-app
```

### Test the application

```bash
curl http://localhost:3000
curl http://localhost:3000/health
```

## Jenkins Pipeline

The CI/CD pipeline is defined in the `Jenkinsfile`.

```text
Checkout SCM
      ↓
Install Dependencies
      ↓
Run Tests
      ↓
Build Docker Image
      ↓
Deploy Container
      ↓
Health Check
      ↓
Post Actions
```

### Checkout SCM

Jenkins checks out the latest source code from the GitHub repository.

### Install Dependencies

Jenkins installs the project dependencies using:

```bash
npm ci
```

### Run Tests

Jenkins runs the automated Jest tests:

```bash
npm test
```

If the tests fail, the pipeline does not continue.

### Build Docker Image

Jenkins builds the application image:

```bash
docker build -t devops-task-02-jenkins-cicd:latest .
```

### Deploy Container

The pipeline removes the previous container if it exists and starts a new one:

```bash
docker rm -f devops-task-02-app || true
docker run -d --name devops-task-02-app -p 3000:3000 devops-task-02-jenkins-cicd:latest
```

### Health Check

Jenkins waits for the application to start and checks:

```bash
sleep 5
curl -f http://localhost:3000/health
```

A successful response confirms that the deployed application is healthy.

## Jenkins Configuration

The Jenkins job uses the `Jenkinsfile` stored in the GitHub repository.

```text
Job Type: Pipeline
Definition: Pipeline script from SCM
SCM: Git
Branch: main
Script Path: Jenkinsfile
Repository: https://github.com/AkshitBarthwal/devops-task-02-jenkins-cicd.git
```

## Automatic Builds with SCM Polling

Jenkins is configured to check the GitHub repository for new changes using SCM polling.

Polling schedule:

```text
H/5 * * * *
```

This checks the repository approximately every five minutes.

When Jenkins detects a new commit, it starts a new pipeline build automatically.

## CI/CD Workflow

```text
Developer
    │
    │ git push
    ▼
GitHub Repository
    │
    │ SCM Polling
    ▼
Jenkins
    │
    ├── Checkout Code
    ├── Install Dependencies
    ├── Run Automated Tests
    ├── Build Docker Image
    ├── Deploy Docker Container
    └── Health Check
             │
             ▼
      Application Running
```

## Project Evidence

The `screenshots/` directory contains evidence of the implementation and successful execution.

The evidence includes:

1. Project setup
2. Application running
3. Automated tests passing
4. Docker image build
5. Docker container running
6. Jenkins pipeline success
7. Jenkins SCM polling configuration
8. Jenkins automatic build and Stage View
9. Jenkins SCM-triggered build
10. Jenkins deployment and health check

## Result

The Jenkins CI/CD pipeline was successfully implemented.

The complete workflow was executed successfully:

```text
Checkout → Install Dependencies → Tests → Docker Build → Deploy → Health Check
```

Final Jenkins result:

```text
Finished: SUCCESS
```

## What I Learned

- Git and GitHub repository management
- Node.js application setup
- Automated testing with Jest
- Docker image creation and container management
- Jenkins Pipeline and Jenkinsfile
- Jenkins integration with GitHub
- Jenkins SCM polling
- Automated Docker deployment
- Application health checks
- Basic CI/CD workflow

## Author

**Akshit Barthwal**

BCA Student | Aspiring DevOps Engineer

