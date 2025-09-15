# QAD_riyarumde-
Here's how this pipeline might look in a CI/CD system like Jenkins or GitLab CI:
stages:
  - build
  - test
  - security-scan
  - deploy-staging
  - security-test
  - deploy-production

build_job:
  stage: build
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - dist/

sast_scan:
  stage: security-scan
  script:
    - sonar-scanner -Dsonar.projectKey=myproject
  artifacts:
    reports:
      sast: sonar-report.json

dependency_scan:
  stage: security-scan
  script:
    - snyk test --json > snyk-report.json
  artifacts:
    reports:
      dependency-scanning: snyk-report.json

dast_scan:
  stage: security-test
  script:
    - zap-baseline.py -t $STAGING_URL -J zap-report.json
  artifacts:
    reports:
      dast: zap-report.json

compliance_check:
  stage: security-test
  script:
    - checkov -d . -o junitxml --output-file-path compliance/
  artifacts:
    reports:
      junit: compliance/results.xml

deploy_production:
  stage: deploy-production
  script:
    - deploy-to-production.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
  environment: production
