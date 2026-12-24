# Лабораторная работа № 4. GitLab CI и Nexus

**Цель работы** — автоматизировать тестирование Python-приложения, сборку Docker-образа и публикацию в собственный реестр Nexus.

**Пайплайн № 2** для ветки `main` прошёл за 2 мин 34 с. Обе задачи завершились успешно. Тег опубликованного образа `nexus.local:5000/python-lab:2e44209c` совпадает с коротким SHA коммита.

## 1. Подготовка окружения GitLab и Nexus

На виртуальной машине Debian 13 в VirtualBox я установил Docker Engine и Docker Compose. В файлы hosts на Windows и Debian добавил имена `gitlab.local` и `nexus.local` с адресом `127.0.0.1`. Для доступа из Windows настроил проброс портов VirtualBox через NAT.

| Назначение | Порт Debian | Порт контейнера |
|---|---:|---:|
| GitLab в браузере | 8081 | 80 |
| Git по SSH из Debian | 2223 | 22 |
| Nexus в браузере | 8082 | 8081 |
| Docker Registry | 5000 | 5000 |

В каталоге `~/lab4` я создал файл Compose и запустил сервисы командой `docker compose up -d`. Именованные тома сохраняют данные при пересоздании контейнеров.

### [docker-compose.yaml](docker-compose.yaml)

~~~yaml
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    hostname: gitlab.local
    restart: unless-stopped
    shm_size: '256m'

    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://gitlab.local:8081'
        nginx['listen_port'] = 80
        gitlab_rails['gitlab_shell_ssh_port'] = 2223
        prometheus_monitoring['enable'] = false
        puma['worker_processes'] = 2

    ports:
      - "8081:80"
      - "2223:22"

    volumes:
      - gitlab_config:/etc/gitlab
      - gitlab_logs:/var/log/gitlab
      - gitlab_data:/var/opt/gitlab

  nexus:
    image: sonatype/nexus3:latest
    restart: unless-stopped

    ports:
      - "8082:8081"
      - "5000:5000"

    volumes:
      - nexus_data:/nexus-data

volumes:
  gitlab_config:
  gitlab_logs:
  gitlab_data:
  nexus_data:
~~~

После запуска я проверил обе страницы входа в браузере Windows.

**Рисунок 1. GitLab Community Edition на порту 8081**

![Вход в GitLab](screenshots/GitLab.png)

**Рисунок 2. Nexus Repository на порту 8082**

![Вход в Nexus](screenshots/Nexus.png)

## 2. Приложение и модульные тесты

В каталоге `~/lab4/app` я создал модуль обработки текста, два теста и список зависимостей. В каждом тесте проверяются обычная и пустая строки. При равной длине слов функция возвращает первое из них.

В GitLab я создал приватный проект `devops/python-lab`, добавил открытый ключ Ed25519 в профиль и отправил первый коммит `57e85e67` по SSH. На следующем этапе в корень проекта добавил Dockerfile и конфигурацию CI.

### Итоговая структура репозитория GitLab

~~~text
python-lab/
├── .gitlab-ci.yml
├── Dockerfile
├── requirements.txt
├── test_text_tool.py
└── text_tool.py
~~~

**Рисунок 3. Первый коммит с приложением и тестами**

![Репозиторий до добавления CI](screenshots/Repository.png)

### [app/text_tool.py](app/text_tool.py)

~~~python
def count_words(text):
    """Подсчитывает количество слов в тексте."""
    return len(text.split())


def longest_word(text):
    """Находит самое длинное слово в тексте."""
    words = text.split()
    return max(words, key=len) if words else None
~~~

### [app/test_text_tool.py](app/test_text_tool.py)

~~~python
import pytest
from text_tool import count_words, longest_word


def test_count_words():
    assert count_words("Hello world") == 2
    assert count_words("") == 0


def test_longest_word():
    assert longest_word("Hello world") == "Hello"
    assert longest_word("") is None
~~~

### [app/requirements.txt](app/requirements.txt)

~~~text
pytest
~~~

## 3. GitLab CI/CD — тестирование, сборка и публикация

В Nexus я создал репозиторий `docker-hosted` типа Docker (hosted), включил HTTP Connector на порту 5000 и активировал Docker Bearer Token Realm. Для локального HTTP-реестра указал в `/etc/docker/daemon.json` следующую настройку и перезапустил Docker.

~~~json
{"insecure-registries": ["nexus.local:5000"]}
~~~

На Debian я установил GitLab Runner, добавил пользователя `gitlab-runner` в группу `docker` и зарегистрировал `lab4-runner` в проекте с исполнителем Shell. Задания выполняются на ВМ и используют установленный там Docker. Учётные данные Nexus передаются через переменные GitLab CI/CD `NEXUS_USER` и `NEXUS_PASSWORD`.

При отправке изменений задание `test` создаёт виртуальное окружение, устанавливает pytest и сохраняет отчёт JUnit в `report.xml`. После успешных тестов в ветках `main` и `master` задание `build_and_push` авторизуется в Nexus, собирает образ и отправляет его с тегом из `CI_COMMIT_SHORT_SHA`.

### [app/Dockerfile](app/Dockerfile)

~~~dockerfile
FROM python:3.10
WORKDIR /app
COPY text_tool.py /app/
CMD ["python"]
~~~

### [app/.gitlab-ci.yml](app/.gitlab-ci.yml)

~~~yaml
stages:
  - test
  - build

variables:
  DOCKER_REGISTRY: "nexus.local:5000"
  DOCKER_IMAGE: "nexus.local:5000/python-lab"

test:
  stage: test
  script:
    - python3 -m venv .venv
    - .venv/bin/pip install -r requirements.txt
    - .venv/bin/python -m pytest --junitxml=report.xml
  artifacts:
    when: always
    paths:
      - report.xml
    reports:
      junit: report.xml

build_and_push:
  stage: build
  needs:
    - test
  script:
    - export DOCKER_CONFIG="$(mktemp -d)"
    - trap 'rm -rf "$DOCKER_CONFIG"' EXIT
    - echo "$NEXUS_PASSWORD" | docker login "$DOCKER_REGISTRY" -u "$NEXUS_USER" --password-stdin
    - docker build -t "$DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main" || $CI_COMMIT_BRANCH == "master"'
~~~

### Проверка результата

 | Проверка | Результат |
 |---|---|
 | Проект и ветка | devops/python-lab · main |
 | Коммит | 2e44209c |
 | test | 2 теста пройдены |
 | build_and_push | Образ опубликован в docker-hosted |

**Рисунок 4. Пайплайн № 2 для коммита 2e44209c**

![Два теста и успешные задания test и build_and_push](screenshots/Pipeline.png)

**Рисунок 5. Образ python-lab в репозитории docker-hosted**

![Тег 2e44209c в Nexus](screenshots/Tag.png)

В карточке Nexus поле Version содержит `2e44209c`. Это значение совпадает с идентификатором коммита на рисунке 4. [Манифест образа](screenshots/python-lab.png) также доступен в разделе manifests.

## Вывод

Отправка кода в GitLab запустила два модульных теста. После их успешного завершения Runner собрал образ и опубликовал его в Nexus. По тегу образа можно найти исходный коммит и результаты его проверки. Цикл завершается публикацией образа, развёртывание приложения в задании не предусмотрено.
