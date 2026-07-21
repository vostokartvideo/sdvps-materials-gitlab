# Домашнее задание к занятию "GitLab. CI/CD"
**Студент:** Антон Сапунов

---

## Задание 1. Развертывание GitLab и регистрация Runner

### Развертывание GitLab в Yandex Cloud
GitLab был успешно развернут на виртуальной машине в Yandex Cloud (Ubuntu 22.04, 4 vCPU, 8 ГБ RAM).

![ВМ создана](screenshots/vm-created.png)

### Создание проекта
В GitLab был создан проект `devops-hw / gitlab-hw`.

![Проект создан](screenshots/project-created.png)

### Регистрация Runner
Был зарегистрирован и запущен GitLab Runner с использованием Docker-executor.

![Регистрация раннера](screenshots/runner-registered.png)

Runner успешно подключен к проекту и готов к выполнению задач.

![Раннер онлайн](screenshots/runner-online.png)

---

## Задание 2. Настройка CI/CD

### Файл `.gitlab-ci.yml`
В корень репозитория был добавлен файл `.gitlab-ci.yml` со следующим содержимым:

```yaml
test:
  stage: test
  image: alpine:latest
  script:
    - echo "Hello, GitLab CI!"
