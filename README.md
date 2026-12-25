# Лабораторная работа №4. GitLab CI/CD и Nexus

## Цель

Настроить взаимодействие GitLab и Nexus и выполнить DevOps-цикл для Python-приложения: тесты в GitLab CI, сборку Docker-образа и его публикацию в Docker-репозиторий Nexus.

**Окружение:** Windows, Ubuntu (WSL), Docker Desktop, Docker Compose.

## Задача 1. Подготовка окружения

1. В каталоге `~/lab4` создан `docker-compose.yaml` с сервисами GitLab, Nexus 3 и GitLab Runner в общей сети `lab4-net`.
2. В файлы hosts (Ubuntu и Windows) добавлены имена `gitlab.local` и `nexus.local`.
3. Сервисы запущены командой `docker compose up -d`.
4. Исправлены права на каталог данных Nexus: `sudo chown -R 200:200 ./nexus/data`.
5. Выполнен первый вход: GitLab доступен по адресу `http://gitlab.local:8081`, Nexus - `http://nexus.local:8082`.

### docker-compose.yaml

```yaml
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    hostname: gitlab.local
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://gitlab.local:8081'
        puma['worker_processes'] = 0
        sidekiq['concurrency'] = 10
        prometheus_monitoring['enable'] = false
    ports:
      - "8081:8081"
    volumes:
      - ./gitlab/config:/etc/gitlab
      - ./gitlab/logs:/var/log/gitlab
      - ./gitlab/data:/var/opt/gitlab
    shm_size: "256m"
    networks:
      lab4:
        aliases:
          - gitlab.local

  nexus:
    image: sonatype/nexus3:latest
    container_name: nexus
    ports:
      - "8082:8081"
      - "5000:5000"
    volumes:
      - ./nexus/data:/nexus-data
    networks:
      lab4:
        aliases:
          - nexus.local

  runner:
    image: gitlab/gitlab-runner:latest
    container_name: gitlab-runner
    restart: unless-stopped
    volumes:
      - ./runner/config:/etc/gitlab-runner
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - lab4

networks:
  lab4:
    name: lab4-net
    driver: bridge
```

### Интерфейс GitLab

![Интерфейс GitLab](screenshots/01-gitlab.png)

### Интерфейс Nexus

![Интерфейс Nexus](screenshots/02-nexus.png)

## Задача 2. Python-приложение

В GitLab создан проект `lab4/python-lab`. Утилита `text_tool.py` подсчитывает количество слов в тексте и находит самое длинное слово. Для обеих функций написаны модульные тесты на `pytest`.

### Структура репозитория

```text
python-lab/
├── .gitlab-ci.yml
├── Dockerfile
├── requirements.txt
├── test_text_tool.py
└── text_tool.py
```

![Файлы проекта в GitLab](screenshots/03-repository.png)

*Снимок сделан после первого коммита, `.gitlab-ci.yml` добавлен позже (задача 3).*

### text_tool.py

```python
def count_words(text):
    """Подсчитывает количество слов в тексте."""
    return len(text.split())


def longest_word(text):
    """Находит самое длинное слово в тексте."""
    words = text.split()
    return max(words, key=len) if words else None
```

### test_text_tool.py

```python
import pytest
from text_tool import count_words, longest_word


def test_count_words():
    assert count_words("Hello world") == 2
    assert count_words("") == 0


def test_longest_word():
    assert longest_word("Hello world") == "Hello"
    assert longest_word("") is None
```

### requirements.txt

```text
pytest
```

## Задача 3. CI/CD: тесты, сборка и публикация образа

### Настройка

1. В Nexus включён **Docker Bearer Token Realm**.
2. Создан репозиторий `docker-hosted` типа Docker (hosted) с HTTP-портом `5000`.
3. В Docker Desktop (Settings → Docker Engine) добавлены `insecure-registries`: `nexus.local:5000`, `127.0.0.1:5000`.
4. Зарегистрирован GitLab Runner с executor `docker`. В `config.toml` заданы `privileged = true` и `network_mode = "lab4-net"`.
5. В проекте созданы CI/CD Variables `NEXUS_USER` и `NEXUS_PASSWORD`.
6. Отключён Auto DevOps.
7. Добавлены `.gitlab-ci.yml` и `Dockerfile`.

### .gitlab-ci.yml

```yaml
stages:
  - test
  - build

variables:
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"

test:
  stage: test
  image: python:3.10
  script:
    - pip install -r requirements.txt
    - pytest --junitxml=report.xml
  artifacts:
    paths:
      - report.xml

build_and_push:
  stage: build
  image: docker:24.0
  services:
    - name: docker:24.0-dind
      alias: docker
      command: ["--insecure-registry=nexus.local:5000", "--tls=false"]
  variables:
    DOCKER_HOST: "tcp://docker:2375"
    DOCKER_TLS_CERTDIR: ""
    DOCKER_REGISTRY: "nexus.local:5000"
    DOCKER_IMAGE: "$DOCKER_REGISTRY/python-lab"
  script:
    - docker info
    - echo "$NEXUS_PASSWORD" | docker login "$DOCKER_REGISTRY" -u "$NEXUS_USER" --password-stdin
    - docker build -t "$DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA"
  needs:
    - test
  only:
    - main
    - master
```

### Dockerfile

```dockerfile
FROM python:3.10
WORKDIR /app
COPY text_tool.py /app/
CMD ["python"]
```

### Отличия от примера из задания

- Демон `docker:dind` не использует настройки Docker Desktop, поэтому адрес небезопасного реестра передан ему через `command`.
- Сервису `dind` задан псевдоним `docker`, чтобы он был доступен по `tcp://docker:2375`.
- Пароль передаётся в `docker login` через `--password-stdin`, а не аргументом `-p`.

### Успешный пайплайн

Оба задания, `test` и `build_and_push`, выполнены успешно (Pipeline #3, коммит `cfa0f3d3`).

![Успешный пайплайн](screenshots/04-pipeline.png)

### Образ в Nexus

Образ опубликован по адресу `nexus.local:5000/python-lab:cfa0f3d3`.

![Образ python-lab в Nexus](screenshots/05-nexus-image.png)

## Вывод

Настроено взаимодействие GitLab, GitLab Runner и Nexus. При коммите в ветку `main` автоматически запускаются тесты, а после их успешного прохождения собирается Docker-образ и публикуется в Nexus с тегом, равным короткому SHA коммита.
