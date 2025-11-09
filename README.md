# Настройка forgejo runner

## Исходные данные

### Установленный forgejo

Как это сделать - подробно в документации.

[Installation ](https://forgejo.org/docs/latest/admin/installation/)

Варианты на любой вкус.

- локально
- из дистрибутива операционки
- докерный вариант

Бэкэнд в виде СУБД тоже неплох на выбор.

### Виртуалка (выделенная машина) для установки forgejo runner

Можно использовать тот же хост, где развернута forgejo, но не рекомендуется.
Требования зависят от количества одновременно работающих раннеров и их загрузки.

Cайзинг не проводился, но рабочая конструкция примерно такая:

- `uname -a Linux alpine-docker 6.14.11-4-pve`
- `memory: 1536`
- `disk 20G`

На хосте должен быть установлен docker и docker-buildx

```bash
apk add --no-cache docker-cli docker-cli-buildx

```

## Варианты установки

- локально и в автозагрузку
- докер и dind

Варианты подробненько описаны в доке
[Forgejo Runner installation guide ](https://forgejo.org/docs/latest/admin/actions/runner-installation/)

Оба рабочие, только вариант в docker требует много настройки в случае, если CI для репозитория использует сервисы.
Сервисы сами по себе в докере и требуют доступа к сокету.

Варианты решения этой проблемы описаны там же, но уровень сложности реализации высокий, поэтому проще выделить виртуальную машину под
раннер и ставить его как сервис.

[Utilizing Docker within Actions ](https://forgejo.org/docs/latest/admin/actions/docker-access/) - здесь с картинками про dind и как еще можно.

## Загрузка forgejo runner и начальная настройка

Для виртуальной машины берем alpine, docker поставить можно, сервисы есть, больше runner ничего не надо.

```bash
# Автоматизация получения последней версии.
# Можно пропустить и просто скачать
apk add jq
export RUNNER_VERSION=$(curl -X 'GET' https://data.forgejo.org/api/v1/repos/forgejo/runner/releases/latest | jq .name -r | cut -c 2-)
wget -O forgejo-runner https://code.forgejo.org/forgejo/runner/releases/download/v${RUNNER_VERSION}/forgejo-runner-${RUNNER_VERSION}-linux-amd64
chmod +x forgejo-runner
cp forgejo-runner /usr/local/bin/forgejo-runner
forgejo-runner -v
forgejo-runner version v11.3.1

```

Дальнейшие шаги по документации, привожу кратко для alpine

```bash
# Пользователь для запуска сервиса
adduser runner
# Добавляем в группу docker
usermod -aG docker runner
su - runner

```

### Регистрация и редактирование файла конфигурации

Регистрация подробно описана в документации

[Standard registration](https://forgejo.org/docs/latest/admin/actions/runner-installation/#standard-registration)

Позволяет создавать раннеры уровня для всего, организации, пользователя, репозитория. Гибко.

Регистрация создает файл в каталоге пользователя runner c именем .runner
В числе прочего он содержит `"labels": ["docker:docker://node:20-bookworm"]`

Это образы, которые можно создавать самостоятельно для использования в action.
Единственное требование к этим образам - они должны содержать необходимые программы для запуска
используемых в шагах действий.

То есть если используется, к примеру

```yml
- name: Checkout code
  uses: actions/checkout@v4
```

то образ должен включать node, требуемую для выполнения этого шага.
Первая часть label до : - это имя для использования в action, например

```bash
# .runner
# -----
"labels": [
	"node-docker:docker://my-forgejo-runner:node-docker",
	"test:docker://as921932/test_image"
]
# Использование в workflow
# .github/workflows/ci.yml
jobs:
  lint:
    runs-on: test
...
  build:
    runs-on: node-docker
    needs:
      - test
      - lint
    steps:

```

Можно указывать внешние образы во внешних регистрах, к примеру github.

Файл .runner можно редактировать, добавляя и изменяя используемые образы.
Редактирование (не рекомендуемое :)) позволяет менять используемые образы без необходимости перерегистрации раннера в forgejo.

## Создаем сервис в alpine

Вариант с systemd и debian-like подробно с примерами кода описан в документации.

Здесь приводится вариант для alpine.

### Создание сервиса и добавление в автозагрузку

```bash
cp etc/init.d/forgejo-runner /etc/init.d/forgejo-runner
chmod +x /etc/init.d/forgejo-runner
# Добавляем в автозагрузку
rc-update add forgejo-runner default
# Проверяем
rc-update show | grep forgejo-runner
# Создаем директории под логи
mkdir -p /var/log/forgejo-runner
# Даем права
chown runner:runner /var/log/forgejo-runner
# Запускаем
rc-service forgejo-runner start
```

### Команды запуска/остановки сервиса в alpine

```bash
rc-service forgejo-runner restart
rc-service forgejo-runner start
rc-service forgejo-runner stop

```

Для стандартных CI, не включающих сервисы - этого вполне хватает.

Раннер позволяет детально настраивать кеширование и свое поведение.
Для этого используется конфигурация раннера.

## Конфигурация раннера

Типовой используемый файл конфигурации можно получить после запуска.

```bash
forgejo-runner generate-config > config.yml

```

Настроек много, описание - подробное.
Количество одновременно работающих раннеров, кеширование, в том числе с использованием внешних серверов и т.д.
Необходимые настройки для того, чтобы сервисы заработали.

```yaml
# Пример использования сервисов
# .github/workflows/ci.yml
test:
  runs-on: test
  services:
    postgres:
      image: postgres:alpine
      env:
        POSTGRES_USER: postgres
        POSTGRES_PASSWORD: postgres
      ports:
        - 5432:5432
      options: >-
        --health-cmd="pg_isready"
        --health-interval=10s
        --health-timeout=5s
        --health-retries=3
```

Настройки раннера. Здесь в разделе `container` необходимо указать `docker_host: "automount"`

```yaml
# /etc/
container:
  network: ""
  enable_ipv6: false
  privileged: false
  workdir_parent:
  valid_volumes: []
  docker_host: "automount"
  force_pull: false
  force_rebuild: false
```

## Пример использования

Пример использования с работающими action приведен в репозитории.

Для реального запуска CI необходимо поменять название директории с `github` на `.github`
