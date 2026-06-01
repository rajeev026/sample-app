# Task 6: Integrate Vulnerability Scanning with Trivy

## Objective
The objective of this task is to integrate vulnerability scanning into a Jenkins CI/CD pipeline using Trivy.

## Pipeline Approach
This task uses Pipeline from SCM. The Jenkinsfile is stored in GitHub, and Jenkins reads the pipeline directly from the repository.

## Jenkinsfile Summary
The pipeline performs the following stages:

1. Checkout code from GitHub
2. Build Docker image
3. Scan Docker image using Trivy
4. Fail the build if HIGH or CRITICAL vulnerabilities are found
5. Run container test if scan passes

## Vulnerability Scan Command

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 <your-dockerhub-username>/sample-app:v1.0
Scan Output Summary

Trivy scans the Docker image and reports vulnerabilities with severity levels such as LOW, MEDIUM, HIGH, and CRITICAL.

If HIGH or CRITICAL vulnerabilities are found, the Jenkins build fails automatically.

Remediation Steps

To fix vulnerabilities:

Update the base Docker image.
Upgrade vulnerable packages.
Remove unnecessary packages.
Rebuild the Docker image.
Run Trivy scan again.
Importance of Automated Security Scanning

Automated vulnerability scanning helps detect security issues early in the CI/CD pipeline. It prevents insecure Docker images from being deployed and improves overall application security.

Interview Questions
Why is integrating vulnerability scanning into a CI/CD pipeline important?

It is important because it detects vulnerabilities before deployment. This reduces production security risks and ensures only secure Docker images are promoted.

How does Trivy help improve the security of your Docker images?

Trivy scans Docker images for known vulnerabilities and shows severity levels. It helps developers identify risky packages, fix them, and block insecure images from deployment.
