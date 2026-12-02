# devops-ci-app

Учебное Flask-приложение для практической работы № 10.
CI: Pylint → pytest → Docker build → smoke-test → GHCR.

- health endpoint: `/health`;
- образ: `ghcr.io/vladcheck/devops-ci-app`;
- основной workflow: `.github/workflows/ci.yml`.

Публикация образа выполняется только из `main`. В Pull Request выполняются
проверки без push.
