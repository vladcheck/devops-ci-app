# devops-ci-app

Учебное Flask-приложение для практической работы № 10.
CI: Pylint → pytest → Docker build → smoke-test → GHCR.

- health endpoint: `/health`;
- образ: `ghcr.io/vladcheck/devops-ci-app`;
- основной workflow: `.github/workflows/ci.yml`.

Публикация образа выполняется только из `main`. В Pull Request выполняются
проверки без push.

Автоматический деплой: после публикации образа задание `deploy` на
self-hosted runner с меткой `devops-vm` разворачивает образ с тегом текущего
коммита через Ansible (`ansible-playbook site.yml -e app_tag=$GITHUB_SHA`)
и проверяет `/health` через Nginx. Одновременные деплои выстраиваются в
очередь группой concurrency `deploy-devops-vm`. Откат версии выполняется
только через `git revert` и конвейер.
