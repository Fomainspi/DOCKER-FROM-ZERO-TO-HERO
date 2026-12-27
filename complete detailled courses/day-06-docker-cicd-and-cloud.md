# Day 6 — Docker in DevOps: GitHub Actions, Jenkins, DevSecOps and AWS

**FOMA | Docker From Zero to Hero** · Instructor: William Foma

![GitHub Actions](https://docs.github.com/assets/cb-20363/images/help/actions/overview-actions-simple.png)

## Learning objectives
Automate reproducible image delivery, protect credentials, add security checks and explain how images move into AWS container services.

## 1. CI/CD with containers
A useful pipeline checks out source, tests, builds an image, scans it, tags it with an immutable identifier and publishes it. Production should deploy the exact digest tested by CI, rather than rebuilding different bytes at release time.

## 2. GitHub Actions build workflow
Create .github/workflows/docker-ci.yml:

```yaml
name: Docker CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Set up Buildx
        uses: docker/setup-buildx-action@v3
      - name: Build for validation
        uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          tags: local/foma-app:${{ github.sha }}
```

This starter validates a build but does not publish. Add tests and scanning. For hardened production, pin third-party Actions to reviewed full commit SHAs; version tags are shown here for readability.

## 3. Publishing to Docker Hub
Store DOCKERHUB_USERNAME and DOCKERHUB_TOKEN as repository secrets. Add login and push steps only for trusted branch events. Do not expose credentials to untrusted pull-request workflows.

```yaml
      - name: Log in to Docker Hub
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - name: Build and push
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: YOUR_USER/YOUR_IMAGE:${{ github.sha }}
```

Replace placeholders. Apply narrowly scoped permissions, review workflow changes and rotate tokens.

## 4. DevSecOps pipeline
Add unit/integration tests, Dockerfile linting, image scanning (for example Trivy), secret scanning and SBOM generation. Define policy for blocking findings, exception ownership, expiry and rebuilding when base image vulnerabilities are fixed. Verify provenance/signatures where supported.

## 5. Jenkins
Jenkins commonly has a controller that schedules jobs and agents that execute them. A Docker-enabled agent needs access to a Docker daemon. Mounting /var/run/docker.sock into Jenkins grants powerful control over the host daemon; it is not harmless. Consider isolated ephemeral builders, authenticated remote builders, BuildKit/rootless options or dedicated tightly controlled agents.

Pipeline stages: checkout, test, build, scan, publish and deploy. Store credentials in Jenkins Credentials and never print them.

## 6. AWS container ecosystem

![AWS container services](https://docs.aws.amazon.com/images/whitepapers/latest/overview-deployment-options/images/container-deployment-options.png)

- **Amazon ECR:** managed image registry.
- **Amazon ECS:** AWS container orchestrator; runs tasks on Fargate or EC2.
- **Amazon EKS:** managed Kubernetes control plane. Kubernetes commonly runs containerd or another CRI runtime on nodes; Docker Engine is not required on every modern Kubernetes node.

## 7. ECR workflow outline
Use least-privilege IAM and prefer short-lived credentials such as GitHub OIDC rather than permanent access keys. After configuring AWS identity, account and region:

```bash
aws sts get-caller-identity
aws ecr create-repository --repository-name foma-demo --region YOUR_REGION
aws ecr get-login-password --region YOUR_REGION | \
 docker login --username AWS --password-stdin YOUR_ACCOUNT.dkr.ecr.YOUR_REGION.amazonaws.com
docker build -t foma-demo:1.0 .
docker tag foma-demo:1.0 YOUR_ACCOUNT.dkr.ecr.YOUR_REGION.amazonaws.com/foma-demo:1.0
docker push YOUR_ACCOUNT.dkr.ecr.YOUR_REGION.amazonaws.com/foma-demo:1.0
```

Replace all placeholders. Apply lifecycle policies, scanning, encryption and IAM restrictions. Cloud resources can incur charges; check budgets and clean up deliberately.

## Practical lab
Create a GitHub Actions workflow that builds a sample image on a push. Add testing and image scanning. Optionally publish to Docker Hub using a narrowly scoped token or use AWS ECR in a separately approved training account.

## Knowledge check
1. What is CI?
2. Why tag with a commit SHA?
3. Where should registry credentials be stored?
4. Why should pull-request jobs not receive publishing secrets by default?
5. What is an SBOM?
6. What is a pipeline security gate?
7. What is the risk of mounting the Docker socket into Jenkins?
8. What is Amazon ECR?
9. How do ECS and EKS differ at a high level?
10. Why prefer short-lived cloud credentials?

## Homework
Submit a workflow YAML, build result, scan report, image reference/digest and a short explanation of permissions and secrets.

## References
- [GitHub Actions](https://docs.github.com/actions)
- [Docker Build and Push Action](https://github.com/docker/build-push-action)
- [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/)
- [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [Amazon ECS](https://docs.aws.amazon.com/ecs/)
- [Amazon EKS](https://docs.aws.amazon.com/eks/)

---
FOMA — Foundation of Mastering Automation · https://www.foma.life
