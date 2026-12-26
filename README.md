# Сквозной CI/CD-пайплайн

**Фадеева Дарья · НИУ ВШЭ · Семинар наставника**

[![ci](https://github.com/Daryfd/pipeline-lab/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Daryfd/pipeline-lab/actions/workflows/ci.yml)

[Единый отчет PDF](reports/Fadeeva_pipeline_lab.pdf) · [Занятие 1 PDF](reports/Fadeeva_lab1.pdf) · [Занятие 2 PDF](reports/Fadeeva_lab2.pdf) · [GitHub Actions](https://github.com/Daryfd/pipeline-lab/actions) · [Образы GHCR](https://github.com/Daryfd/pipeline-lab/pkgs/container/pipeline-lab/versions) · [Задание преподавателя](docs/assignment.md)

В двух лабораторных занятиях приложение Flask прошло путь от локальных тестов до запуска из release-репозитория Artifactory. Для проверки выпуска использованы два признака — ответ `/health` и версия из `/`. В ходе работы один из образов успешно запустился, но вернул другую версию. Этот случай разобран в Task 8.

**Содержание** · [Цель](#goal) · [Окружение](#tools) · [Схема](#flow) · [Занятие 1](#lesson1) · [Занятие 2](#lesson2) · [Итоги](#results)

[1. Кэш](#task1) · [2. Версия](#task2) · [3. Trivy](#task3) · [4. Отладка](#task4) · [5. Smoke](#task5) · [6. Promotion](#task6) · [7. Откат](#task7) · [8. Полный цикл](#task8)

<a id="goal"></a>
## 1. Цель работы

Настроить сборку, остановить публикацию при ошибках тестов или сканирования, проверить опубликованный контейнер и развернуть выбранную версию без повторной сборки. Отдельная задача — проверить возврат к предыдущему выпуску.

<a id="tools"></a>
## 2. Технологии и окружение

| Уровень | Реализация |
|---|---|
| Приложение | [Flask](app/app.py), [три теста pytest](app/tests/test_app.py), Ruff |
| CI | [ci.yml](.github/workflows/ci.yml), Ubuntu, Python 3.12, Buildx, Trivy |
| Образ | [Dockerfile](app/Dockerfile), `python:3.12-slim`, версия из `APP_VERSION` |
| Реестры | GHCR, JFrog Container Registry, JFrog CLI |
| Стенд | macOS, Docker Compose, `linux/amd64`, порт хоста 8080, порт приложения 8000 |

Ссылки на запуски фиксируют конкретные проверки. Значок в начале страницы показывает состояние `main`. В публичных копиях снимков скрыты локальные идентификаторы пользователя и компьютера.

<a id="flow"></a>
## 3. Схема пайплайна

```mermaid
flowchart TD
  A["Push в main или тег v*"] --> B["Ruff и pytest"]
  B --> C["Buildx и APP_VERSION"]
  C --> D["Trivy"]
  D -->|Успех| E["Публикация в GHCR"]
  E --> F["Smoke по SHA в Actions"]
  F -->|После проверки вручную| G["Выбор готового образа"]
  G --> H["Виртуальный docker и кэш docker-ghcr"]
  G --> I["Загрузка версии из GHCR"]
  H --> J["Локальный запуск занятия 1"]
  H --> K["docker-staging-local"]
  I --> K
  K -->|JFrog CLI| L["docker-release-local"]
  L --> M["Compose, проверка health и версии"]
```

В финальном workflow автоматизация заканчивается заданием `smoke`. JFrog CLI и локальный Compose запускаются отдельно. Образ к моменту smoke уже опубликован, поэтому до продвижения важно проверить результат конкретного запуска.

<a id="lesson1"></a>
## 4. Занятие 1

[Методические материалы](lesson1/README.md) · [Все снимки занятия](screenshots/lesson1)

### Шаг 0. Окружение и GitHub

Docker проверен через `docker run --rm hello-world`. В личный репозиторий загружен [начальный коммит](https://github.com/Daryfd/pipeline-lab/commit/8692935c818d575e3f082b60917ac85a540701cc). Первый снимок GitHub сделан после загрузки исходного кода, шаблонов и инструкций.

![Структура pipeline-lab в учетной записи Daryfd после первого push](screenshots/lesson1/first-push.png)

*Структура pipeline-lab в учетной записи Daryfd после первого push.*

<details>
<summary>Проверка Docker и локальных тестов</summary>

![Docker скачал и выполнил hello-world](screenshots/lesson1/docker-hello.png)

*Docker скачал и выполнил hello-world.*

![Ruff завершился без замечаний](screenshots/lesson1/ruff-pytest.png)

*Ruff завершился без замечаний. Все три теста прошли за 0,75 с.*

</details>

### Шаг 1. Локальный запуск

После установки зависимостей в каталоге `app` выполнены `ruff check .` и `pytest tests -v`. Проверены HTTP 200, наличие версии и состояние сервиса. Локальный запуск позволяет увидеть ошибку до отправки изменений в CI.

```bash
python -m flask --app app run --port 8000 &
curl localhost:8000
curl localhost:8000/health
```

![Flask на порту 8000 ответил на оба запроса](screenshots/lesson1/local-http.png)

*Flask на порту 8000 ответил на оба запроса. Версия без параметра сборки — dev, состояние — ok.*

### Шаг 2. Первый workflow

В `lint-test` после загрузки исходного кода устанавливаются Python и зависимости. [Первый запуск](https://github.com/Daryfd/pipeline-lab/actions/runs/49982089798) прошел успешно.

![Завершенные шаги установки зависимостей, Ruff и pytest в Actions](screenshots/lesson1/lint-test.png)

*Завершенные шаги установки зависимостей, Ruff и pytest в Actions.*

### Шаг 3. Сборка Docker-образа

Задание `docker` зависит от `lint-test` через `needs`. При ошибке тестов сборка пропускается. SHA позволяет связать образ с коммитом. [Запуск со сборкой](https://github.com/Daryfd/pipeline-lab/actions/runs/49983032078) завершился успешно.

<details>
<summary>Последовательность заданий</summary>

![Сборка началась после успешного lint-test](screenshots/lesson1/build.png)

*Сборка началась после успешного lint-test.*

</details>

### Шаг 4. Сканирование Trivy

В [первом сканировании](https://github.com/Daryfd/pipeline-lab/actions/runs/49983717865) образ на `python:3.8-slim` дал **9 CRITICAL**. Параметр `exit-code: "1"` остановил выполнение. После перехода на `python:3.12-slim` [повторный запуск](https://github.com/Daryfd/pipeline-lab/actions/runs/49984674111) прошел. На этом этапе проверялся только критический уровень.

![Отчет Trivy по пакетам исходного образа в неуспешном запуске](screenshots/lesson1/initial-scan.png)

*Отчет Trivy по пакетам исходного образа в неуспешном запуске.*

<details>
<summary>Остановка задания и проверка после смены образа</summary>

![Задание docker завершилось с ошибкой сканирования](screenshots/lesson1/trivy-failure.png)

*Задание docker завершилось с ошибкой сканирования.*

![После обновления базового образа обе джобы завершились успешно](screenshots/lesson1/updated-build.png)

*После обновления базового образа обе джобы завершились успешно.*

![В повторной проверке нет критических находок по примененному фильтру](screenshots/lesson1/clean-scan.png)

*В повторной проверке нет критических находок по примененному фильтру.*

</details>

### Шаг 5. Публикация в GHCR

Для публикации предусмотрены `contents: read` и `packages: write`. После сканирования выполняется вход в GHCR и отправка тегов. [Первый push образа](https://github.com/Daryfd/pipeline-lab/actions/runs/49985858004) связан с коммитом `eb842f8`.

![В GHCR появился публичный пакет pipeline-lab с latest и тегом по идентификатору сборки](screenshots/lesson1/package.png)

*В GHCR появился публичный пакет pipeline-lab с latest и тегом по идентификатору сборки.*

### Шаг 6. Artifactory перед деплоем

Удаленный репозиторий `docker-ghcr` настроен на `https://ghcr.io` и включен в виртуальный `docker`. При первом обращении Artifactory загружает слои из GHCR и сохраняет копию.

```bash
docker pull --platform linux/amd64 localhost:8081/docker/daryfd/pipeline-lab:latest
```

![Слои получены через localhost:8081/docker](screenshots/lesson1/pull.png)

*Слои получены через localhost:8081/docker. Клиент завершил загрузку образа.*

<details>
<summary>Настройка маршрута и проверка кэша</summary>

![В настройках удаленного репозитория указан адрес GHCR](screenshots/lesson1/remote.png)

*В настройках удаленного репозитория указан адрес GHCR.*

![В виртуальный репозиторий включен docker-ghcr](screenshots/lesson1/virtual-member.png)

*В виртуальный репозиторий включен docker-ghcr.*

![После загрузки видны latest и объекты с digest](screenshots/lesson1/cache.png)

*После загрузки видны latest и объекты с digest.*

</details>

### Шаг 7. Локальное развертывание

Состояние контейнера проверено через `docker compose -f docker-compose.yml ps`. Запросы `curl localhost:8080` и `curl localhost:8080/health` дали версию с началом `eb842f8` и статус `ok`. Далее для приложения используется отдельный файл `deploy/docker-compose.yml`.

![Контейнер demo-app запущен, опубликован порт 8080, под списком контейнеров видны оба ответа](screenshots/lesson1/compose.png)

*Контейнер demo-app запущен, опубликован порт 8080, под списком контейнеров видны оба ответа.*

<a id="lesson2"></a>
## 5. Занятие 2

<a id="task1"></a>
### Task 1. Кэшируем зависимости и слои

[Условие](lesson2/task01-cache/README.md) · [Прогон № 6](https://github.com/Daryfd/pipeline-lab/actions/runs/50017980793) · [Настройка кэшей](https://github.com/Daryfd/pipeline-lab/commit/4f822342a18d76c1c34d8f377fbf4bd6e00b7d86)

Ключ кэша pip зависит от файла зависимостей. Для слоев Docker используется кэш GitHub Actions. Ниже приведены фрагменты разных шагов текущего workflow. В первой реализации использовались Buildx v3 и build-push-action v6, затем [версии actions обновлены](https://github.com/Daryfd/pipeline-lab/commit/5b9ea094dd7005dcbb5ab440d2ea868284abca68).

```yaml
- uses: actions/setup-python@v7
  with:
    python-version: "3.12"
    cache: "pip"
    cache-dependency-path: app/requirements-dev.txt

# Из задания docker
- uses: docker/setup-buildx-action@v4
- name: Build image
  uses: docker/build-push-action@v7
  with:
    context: app
    load: true
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

| Запуск № 6 | Время docker | Cached в Build summary |
|---|---:|---:|
| Первая | 56 с | 0 % |
| Повторная | 36 с | 33 % |

Повторная попытка заняла на 20 с меньше. BuildKit повторно использовал часть слоев. Обе попытки относятся к одному запуску, поэтому отдельно измерить вклад каждого кэша нельзя. Отправка тегов оставлена отдельным шагом после Trivy, чтобы проверить локальный образ до публикации.

<details>
<summary>Обе попытки и следующий коммит</summary>

![Первая попытка](screenshots/lesson2/task01/cache-first.png)

*Первая попытка. У docker указано 56 с, вся цепочка заняла 1 мин 37 с.*

![Повторная попытка](screenshots/lesson2/task01/cache-repeat.png)

*Повторная попытка. У docker указано 36 с, вся цепочка заняла 51 с.*

![После обновления actions задание docker заняло 47 с](screenshots/lesson2/task01/actions-update.png)

*После обновления actions задание docker заняло 47 с.*

</details>

<a id="task2"></a>
### Task 2. Версия из git-тега

[Условие](lesson2/task02-tag-version/README.md) · [Запуск v0.1.0](https://github.com/Daryfd/pipeline-lab/actions/runs/50032731206)

Для `push` настроены ветка `main` и теги `v*`. После `git tag v0.1.0` и `git push origin v0.1.0` действие metadata-action сформировало теги образа.

```yaml
- name: Docker meta
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/daryfd/pipeline-lab
    tags: |
      type=sha,format=long,prefix=sha-
      type=semver,pattern={{version}}
      type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

Тег реестра и переменная приложения задаются независимо. При запуске по тегу из имени удаляется начальная `v`, для ветки используется SHA. Значение передается в Dockerfile через `APP_VERSION`. Сначала работающий контейнер возвращал прежний SHA. После выбора `0.1.0` в пути виртуального репозитория, загрузки и пересоздания контейнера ответ изменился.

![Compose запустил образ через docker/daryfd/pipeline-lab:0](screenshots/lesson2/task02/version-response.png)

*Compose запустил образ через docker/daryfd/pipeline-lab:0.1.0. В ответе корневого маршрута видна версия 0.1.0.*

<details>
<summary>Теги и проверка прежнего контейнера</summary>

![История версий пакета с тегами релиза и сборки](screenshots/lesson2/task02/versions.png)

*История версий пакета с тегами релиза и сборки.*

![До переключения сервис возвращал SHA с началом eb842f8](screenshots/lesson2/task02/initial-response.png)

*До переключения сервис возвращал SHA с началом eb842f8.*

</details>

<a id="task3"></a>
### Task 3. HIGH-находки и осознанный .trivyignore

[Условие](lesson2/task03-trivyignore/README.md) · [Dockerfile](app/Dockerfile) · [Правила исключений](.trivyignore)

| Проверка системных пакетов | HIGH | CRITICAL |
|---|---:|---:|
| [Расширение фильтра](https://github.com/Daryfd/pipeline-lab/actions/runs/50041092220) | 60 | 0 |
| [После ignore-unfixed](https://github.com/Daryfd/pipeline-lab/actions/runs/50043600432) | 11 | 0 |

Многие записи относятся к системным пакетам Debian со статусом `affected`. Для части находок еще нет исправленной версии в репозитории дистрибутива. Параметр `ignore-unfixed: true` исключает их из блокирующей проверки, но сами уязвимости при этом остаются.

Среди оставшихся записей для `libc-bin` обнаружена `CVE-2026-136270`. Установленная версия `2.41-12+deb13u5`, исправленная `2.41-12+deb13u6`. Для доступных исправлений в Dockerfile добавлено выборочное обновление системных пакетов.

```dockerfile
RUN apt-get update && apt-get install -y --only-upgrade \
    libc-bin \
    libc6 \
    libssl3t64 \
    openssl \
    openssl-provider-legacy \
    libzstd1 \
    passwd \
    && rm -rf /var/lib/apt/lists/*
```

Обновление увеличивает время сборки и требует повторных тестов. [Прогон после исправления](https://github.com/Daryfd/pipeline-lab/actions/runs/50045308340) прошел с `CRITICAL,HIGH`. В `.trivyignore` описана необходимость обосновывать исключения. Идентификаторы CVE для подавления не добавлялись.

![После обновления системных пакетов lint-test и docker завершились успешно](screenshots/lesson2/task03/fixed-scan.png)

*После обновления системных пакетов lint-test и docker завершились успешно.*

<details>
<summary>Смена фильтра и исправление</summary>

![После включения HIGH запуск завершился ошибкой](screenshots/lesson2/task03/high-scan.png)

*После включения HIGH запуск завершился ошибкой.*

![В настройках Trivy видны оба уровня, ignore-unfixed и код выхода 1](screenshots/lesson2/task03/trivy-policy.png)

*В настройках Trivy видны оба уровня, ignore-unfixed и код выхода 1.*

![Список обновляемых пакетов в Dockerfile](screenshots/lesson2/task03/package-upgrade.png)

*Список обновляемых пакетов в Dockerfile.*

</details>

<a id="task4"></a>
### Task 4. Почините сломанный пайплайн

[Условие](lesson2/task04-broken-pipeline/README.md) · [Исправленный broken.yml](https://github.com/Daryfd/pipeline-lab/blob/02441f2cc77a8ba1d006bdd84b2a78d3351b3891/.github/workflows/broken.yml)

| Ошибка | Исправление |
|---|---|
| Неверные отступы YAML в шаге Ruff | [Выровнены шаги lint-test](https://github.com/Daryfd/pipeline-lab/commit/b057e4cf0c6a8071d01277f1066316db630177ed) |
| [Build image](https://github.com/Daryfd/pipeline-lab/actions/runs/50049469263) отклонил имя образа с заглавными буквами | Исправлено имя demo-app, затем [владелец приведен к нижнему регистру](https://github.com/Daryfd/pipeline-lab/commit/ec69ed10b607fa90101e9b71448205c111c9d729) |
| [Push image](https://github.com/Daryfd/pipeline-lab/actions/runs/50050706011) выполнялся без авторизации | [Перед push добавлен вход в GHCR](https://github.com/Daryfd/pipeline-lab/commit/02441f2cc77a8ba1d006bdd84b2a78d3351b3891) |

У двух workflow было одно отображаемое имя `ci`. Поэтому для [успешного запуска](https://github.com/Daryfd/pipeline-lab/actions/runs/50051602424) дополнительно проверены путь файла и результаты обоих заданий. Затем [broken.yml удален](https://github.com/Daryfd/pipeline-lab/commit/de88c968b95f5280a5dc84bed79a1e9249b27895).

![Контроль по сохраненному ответу GitHub API](screenshots/lesson2/task04/repaired.png)

*Контроль по сохраненному ответу GitHub API. Запуск № 4 относится к broken.yml, оба задания имеют статус success.*

<details>
<summary>Ошибки и проверка основного workflow</summary>

![Исправленное положение шага Ruff в списке steps](screenshots/lesson2/task04/yaml-indent.png)

*Исправленное положение шага Ruff в списке steps.*

![После успешного lint-test ошибка возникла в docker](screenshots/lesson2/task04/broken-docker.png)

*После успешного lint-test ошибка возникла в docker.*

![Следующий успешный запуск основного workflow после удаления broken](screenshots/lesson2/task04/removed-workflow.png)

*Следующий успешный запуск основного workflow после удаления broken.yml.*

</details>

<a id="task5"></a>
### Task 5. Smoke-тест в пайплайне

[Условие](lesson2/task05-smoke-test/README.md) · [Полный код smoke](.github/workflows/ci.yml#L97)

На отдельном runner после входа в GHCR загружается образ с полным SHA коммита. Задание ожидает готовность приложения, затем сверяет версию с выходным параметром `docker`. Сокращенный фрагмент с сохранением порядка команд приведен ниже.

```yaml
smoke:
  needs: docker
  runs-on: ubuntu-latest
  steps:
    # После входа в GHCR
    - run: docker pull ghcr.io/daryfd/pipeline-lab:sha-${{ github.sha }}
    - run: docker run -d --name smoke-test -p 8000:8000 ghcr.io/daryfd/pipeline-lab:sha-${{ github.sha }}
    - name: Check health endpoint
      run: |
        healthy=false
        for i in {1..15}; do
          if curl -fsS http://localhost:8000/health; then
            healthy=true
            break
          fi
          sleep 2
        done
        if [ "$healthy" != true ]; then
          docker logs smoke-test
          exit 1
        fi
    - name: Check application version
      env:
        EXPECTED_VERSION: ${{ needs.docker.outputs.app_version }}
      run: |
        response=$(curl -fsS http://localhost:8000/)
        echo "$response" | grep -Fq "$EXPECTED_VERSION"
```

При намеренном нарушении `/health` первые попытки остановились на [Ruff](https://github.com/Daryfd/pipeline-lab/actions/runs/50065174538) и [pytest](https://github.com/Daryfd/pipeline-lab/actions/runs/50065745758). Для изоляции smoke временно изменено ожидаемое значение в тесте. В [контрольном запуске](https://github.com/Daryfd/pipeline-lab/actions/runs/50066634431) lint-test и docker прошли, а запрос к `/health` получил HTTP 500. После возврата обработчика [pytest еще ожидал ошибку](https://github.com/Daryfd/pipeline-lab/actions/runs/50067523539). Возврат исходного утверждения восстановил [все три задания](https://github.com/Daryfd/pipeline-lab/actions/runs/50068122093).

![При исправной сборке завершилось ошибкой именно задание smoke](screenshots/lesson2/task05/smoke-failure.png)

*При исправной сборке завершилось ошибкой именно задание smoke.*

![После восстановления обработчика и теста успешно завершились lint-test, docker и smoke](screenshots/lesson2/task05/smoke-success.png)

*После восстановления обработчика и теста успешно завершились lint-test, docker и smoke.*

<details>
<summary>Условие эксперимента и локальная проверка</summary>

![Тестовый вариант обработчика возвращает error и код 500](screenshots/lesson2/task05/health-broken.png)

*Тестовый вариант обработчика возвращает error и код 500.*

![После исправления локально прошли три теста](screenshots/lesson2/task05/restored-tests.png)

*После исправления локально прошли три теста.*

</details>

<a id="task6"></a>
### Task 6. Promotion: staging → release

[Условие](lesson2/task06-promotion/README.md) · [Файл развертывания](deploy/docker-compose.yml)

В Artifactory созданы два локальных Docker-репозитория. Образ получен через виртуальный `docker` с тегом `latest`, помечен как `0.1.0` и отправлен в staging. Затем выполнено копирование в release.

```bash
docker pull localhost:8081/docker/daryfd/pipeline-lab:latest
docker tag localhost:8081/docker/daryfd/pipeline-lab:latest localhost:8081/docker-staging-local/pipeline-lab:0.1.0
docker push localhost:8081/docker-staging-local/pipeline-lab:0.1.0
jf rt docker-promote pipeline-lab docker-staging-local docker-release-local \
  --source-tag=0.1.0 --target-tag=0.1.0 --copy --server-id=local-artifactory
jf rt s "docker-release-local/" --server-id=local-artifactory
```

Три аргумента задают имя образа, исходный и целевой репозитории. `--source-tag` выбирает исходную версию, `--target-tag` задает метку копии, `--copy` оставляет оригинал в staging. При прямом push в release нет отдельного перехода после проверки. Promotion переносит уже загруженный артефакт без новой сборки. Само копирование не проверяет соответствие тега содержимому.

![JFrog CLI подтвердил продвижение pipeline-lab в docker-release-local](screenshots/lesson2/task06/promotion.png)

*JFrog CLI подтвердил продвижение pipeline-lab в docker-release-local.*

<details>
<summary>Репозитории, файлы release и запуск</summary>

![Локальные репозитории staging и release в Artifactory](screenshots/lesson2/task06/local-repos.png)

*Локальные репозитории staging и release в Artifactory.*

![Получение latest и отправка в staging под тегом 0](screenshots/lesson2/task06/staging-push.png)

*Получение latest и отправка в staging под тегом 0.1.0.*

![Результат поиска файлов release-репозитория, включая пути и контрольные суммы](screenshots/lesson2/task06/release-files.png)

*Результат поиска файлов release-репозитория, включая пути и контрольные суммы.*

![Состояние Compose на этапе Task 6](screenshots/lesson2/task06/release-compose.png)

*Состояние Compose на этапе Task 6. Образ берется из docker-release-local.*

![Контейнер запущен, health вернул ok](screenshots/lesson2/task06/release-http.png)

*Контейнер запущен, health вернул ok. В корневом ответе остался SHA.*

</details>

Вместо имени шаблона `docker-compose.deploy.yml` в проекте используется `deploy/docker-compose.yml`. В Task 6 значение `image` было `localhost:8081/docker-release-local/pipeline-lab:0.1.0`. Этот тег назначен образу из `latest`. Поэтому версия внутри приложения отличается от результата Task 2.

<a id="task7"></a>
### Task 7. Откат на предыдущую версию

[Условие](lesson2/task07-rollback/README.md) · [Изменение ответа](https://github.com/Daryfd/pipeline-lab/commit/d659844d4421d9dfbe0e71b51bd617099338dd26) · [Запуск v0.2.0](https://github.com/Daryfd/pipeline-lab/actions/runs/50086744419)

В `/` добавлено поле `message` со значением `New version for Task 7`. Версия `0.2.0` собрана в CI, загружена в staging и скопирована в release. На снимке возврата в Compose выбрана предыдущая метка `0.1.0`. Последовательность команд для переключения после выбора тега в файле

```bash
docker compose -f deploy/docker-compose.yml down
docker compose -f deploy/docker-compose.yml pull
docker compose -f deploy/docker-compose.yml up -d
docker compose -f deploy/docker-compose.yml ps
curl localhost:8080
```

![После возврата в ps указан release-образ 0](screenshots/lesson2/task07/rollback.png)

*После возврата в ps указан release-образ 0.1.0. Корневой маршрут вернул SHA с началом a6e03ac, поле message отсутствует.*

<details>
<summary>Подготовка нового выпуска</summary>

![В ответ добавлено отличительное поле новой версии](screenshots/lesson2/task07/change-response.png)

*В ответ добавлено отличительное поле новой версии.*

![Локальные тесты и отправка изменений с тегом v0](screenshots/lesson2/task07/tag-push.png)

*Локальные тесты и отправка изменений с тегом v0.2.0.*

![Получение 0](screenshots/lesson2/task07/staging-second.png)

*Получение 0.2.0 из GHCR и отправка в staging.*

![Подтверждение promotion версии 0](screenshots/lesson2/task07/promote-second.png)

*Подтверждение promotion версии 0.2.0.*

![Поиск файлов в release после продвижения](screenshots/lesson2/task07/release-search.png)

*Поиск файлов в release после продвижения.*

</details>

**Что подтверждено.** На снимке после переключения работает прежний вариант приложения. Отдельного ответа `curl` с развернутой `0.2.0` до возврата в PDF нет. Поэтому по материалам нельзя подтвердить всю пару HTTP-ответов до и после.

**Сколько занял откат?** Виден хронометраж отдельных операций Compose. Полное время от решения до проверки сервиса не записано. Сборка и повторный CI при возврате не требовались, но численного сравнения времени двух процедур нет.

**Что изменилось бы при сборке на сервере?** Потребовались бы исходники, инструменты и доступ к зависимостям. При изменившихся зависимостях результат повторной сборки мог бы отличаться от проверенного образа.

**Почему не latest?** Его назначение меняется при следующих push. Версию или SHA проще сопоставить с выпуском, но любой изменяемый тег можно переназначить. Для точного возврата нужно сохранить digest и сверить фактический ответ приложения.

<a id="task8"></a>
### Task 8. Полный цикл с нуля (зачетное)

[Условие](lesson2/task08-full-cycle/README.md) · [main перед выпуском](https://github.com/Daryfd/pipeline-lab/actions/runs/50106907127) · [v1.0.0](https://github.com/Daryfd/pipeline-lab/actions/runs/50107759791) · [Исправленный main](https://github.com/Daryfd/pipeline-lab/actions/runs/50115078374) · [v1.0.1](https://github.com/Daryfd/pipeline-lab/actions/runs/50115897973)

**Выпуск 1.0.0.** После успешного CI образ получен из GHCR по версии, отправлен в staging и скопирован в release. При запуске из release контейнер имел состояние Up, `/health` вернул `{"status":"ok"}`, а `/` — версию `1.0.0`.

<details>
<summary>Загрузка, promotion и проверка 1.0.0</summary>

![Отправка изменений и создание тега v1](screenshots/lesson2/task08/release-tag.png)

*Отправка изменений и создание тега v1.0.0.*

![Образ 1](screenshots/lesson2/task08/staging-release.png)

*Образ 1.0.0 получен из GHCR и отправлен в staging.*

![Копирование 1](screenshots/lesson2/task08/promote-release.png)

*Копирование 1.0.0 в release подтверждено JFrog CLI.*

![После pull и up в списке контейнеров указан образ release с тегом 1](screenshots/lesson2/task08/release-ps.png)

*После pull и up в списке контейнеров указан образ release с тегом 1.0.0.*

![Проверка маршрута health через порт 8080](screenshots/lesson2/task08/health-release.png)

*Проверка маршрута health через порт 8080.*

![Ответ корневого маршрута содержит 1](screenshots/lesson2/task08/version-release.png)

*Ответ корневого маршрута содержит 1.0.0 и поле message.*

</details>

**Выпуск 1.0.1.** В [первом запуске по тегу](https://github.com/Daryfd/pipeline-lab/actions/runs/50111384844) сборка прошла, но на шаге Check application version получен SHA `88e57f3…`. Для ветки и тега одного коммита используется одинаковая ссылка `sha-<полный SHA>`. Это допускает перезапись тега между запусками. По журналу нельзя однозначно установить причину расхождения версий.

В [следующем изменении](https://github.com/Daryfd/pipeline-lab/commit/6e3a24efc8de7a48cb50ea62bf1bd40788563c96) тип и имя ссылки переданы в shell через `REF_TYPE` и `REF_NAME`. При этом в условии осталось `the` вместо `then`. [Исправлены условие и отступы](https://github.com/Daryfd/pipeline-lab/commit/c5ac6cfaa47502fd24eddb14cb6903b94e8b74cd), тег `v1.0.1` создан повторно. В [запуске № 35](https://github.com/Daryfd/pipeline-lab/actions/runs/50115897973) проверка версии прошла. Готовый образ перенесен через staging в release и запущен локально без ручной сборки.

![Итоговая проверка](screenshots/lesson2/task08/patch-http.png)

*Итоговая проверка. В Compose запущен образ 1.0.1, health вернул ok, корневой маршрут показал 1.0.1.*

**Проверка по чек-листу**

| Пункт | Подтверждение |
|---|---|
| Удаление broken.yml | [Состав workflows](screenshots/lesson2/task08/checklist.png) |
| Комментарий в .trivyignore | [Политика исключений](screenshots/lesson2/task08/checklist.png), список CVE пуст |
| Успешные ветка и тег | [№ 34](screenshots/lesson2/task08/corrected-main.png) и [№ 35](screenshots/lesson2/task08/corrected-tag.png) |
| Деплой из release | [Файл Compose](screenshots/lesson2/task08/compose-config.png) и итоговый запуск выше |
| Возврат на 1.0.0 менее чем за минуту | Скриншота с замером нет. Первичный запуск 1.0.0 не подтверждает откат с 1.0.1 |

<details>
<summary>Проверка файлов, повторного тега и двух запусков CI</summary>

![Контроль по Git на коммите c5ac6cf](screenshots/lesson2/task08/checklist.png)

*Контроль по Git на коммите c5ac6cf. Единственный workflow, комментарий в .trivyignore и адрес release.*

![В файле развертывания для выпуска 1](screenshots/lesson2/task08/compose-config.png)

*В файле развертывания для выпуска 1.0.0 указаны release-репозиторий и платформа linux/amd64.*

![Успешная проверка main после исправления условия](screenshots/lesson2/task08/corrected-main.png)

*Успешная проверка main после исправления условия.*

![Исторический снимок повторного создания тега v1](screenshots/lesson2/task08/retag.png)

*Исторический снимок повторного создания тега v1.0.1.*

![Успешный запуск по тегу v1](screenshots/lesson2/task08/corrected-tag.png)

*Успешный запуск по тегу v1.0.1.*

![Загрузка версии 1](screenshots/lesson2/task08/promote-patch.png)

*Загрузка версии 1.0.1 и продвижение в release.*

</details>

<a id="results"></a>
## 6. Итоги работы

Автоматические проверки выявили три разных класса ошибок. Trivy остановил публикацию из-за системных пакетов, smoke обнаружил неработающий маршрут, а проверка версии выявила расхождение при исправном `/health`.

В [зафиксированном Compose](deploy/docker-compose.yml) указана версия `1.0.0`. Последний снимок лабораторной работы относится к локальному запуску `1.0.1`. Изменение тега в локальном файле не вошло в коммит с отчетом. Для воспроизведения конкретного выпуска важно учитывать и тег в Compose, и версию внутри образа.

В PDF сохранены также промежуточные состояния проекта. По ним не установлены полное время отката, ответ работающей версии `0.2.0` перед возвратом и наличие в кэше remote именно версии `1.0.0`. Для последней подтверждены прямое получение из GHCR и продвижение через локальные репозитории.
