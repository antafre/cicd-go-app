# cicd-go-app

Учебный CI pipeline для Go (задание из `rurewa/imfua`, раздел DevOps/CI_CD).

## Навигация
- [Сводный репозиторий со всеми решениями](https://github.com/antafre/imfua-solutions)
- [Сводка CI/CD в общем репозитории](https://github.com/antafre/imfua-solutions/tree/main/DevOps/CI_CD)

## Что реализовано
- Проверка/линт (`golangci-lint`) и тесты с coverage в GitHub Actions
- Загрузка отчёта coverage как artifact
- Сборка Docker-образа после успешных тестов

## Важные файлы
- Workflow: [`.github/workflows/ci.yml`](./.github/workflows/ci.yml)
- Код: [`main.go`](./main.go), [`sum.go`](./sum.go)
- Тесты: [`sum_test.go`](./sum_test.go)
- Dockerfile: [`Dockerfile`](./Dockerfile)

## Реальные запуски Actions
- Успешный run: https://github.com/antafre/cicd-go-app/actions/runs/50578377207
- Все runs: https://github.com/antafre/cicd-go-app/actions
