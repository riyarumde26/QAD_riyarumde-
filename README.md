Key Components of a DevSecOps QA Pipeline on GitHub
A typical DevSecOps pipeline in GitHub Actions includes the following security checks:

1) Static Application Security Testing (SAST): Scans source code for potential vulnerabilities without running the application. Tools like GitHub's CodeQL are often used here. The pipeline runs this check automatically on every push or pull request, and if it finds a vulnerability, it can fail the build or create a security alert.

2) Software Composition Analysis (SCA): Scans the project's dependencies and open-source libraries for known vulnerabilities. Tools like Dependabot (native to GitHub) and Snyk can be integrated into the pipeline to perform these checks. This is crucial because many modern applications use a significant amount of open-source code.

3) Secret Scanning: Scans for hardcoded secrets, such as API keys, passwords, and tokens, that may have been accidentally committed to the repository. GitHub's native secret scanning automatically alerts you to these issues, but you can also use actions with tools like GitLeaks or TruffleHog for more granular control.

4) Dynamic Application Security Testing (DAST): Tests the running application for vulnerabilities, simulating an attack. Tools like OWASP ZAP are often integrated into the pipeline to run these tests after a deployment to a staging or QA environment
