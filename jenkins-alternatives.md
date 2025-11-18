# Альтернативы Jenkins: Полный обзор CI/CD инструментов

## Содержание

1. [Введение](#введение)
2. [GitLab CI/CD](#gitlab-cicd)
3. [GitHub Actions](#github-actions)
4. [TeamCity](#teamcity)
5. [CircleCI](#circleci)
6. [Travis CI](#travis-ci)
7. [Bamboo](#bamboo)
8. [Azure DevOps](#azure-devops)
9. [Drone CI](#drone-ci)
10. [Bitbucket Pipelines](#bitbucket-pipelines)
11. [Concourse CI](#concourse-ci)
12. [Сравнительная таблица](#сравнительная-таблица)
13. [Как выбрать?](#как-выбрать)
14. [Рекомендации для Битрикс24](#рекомендации-для-битрикс24)

---

## Введение

Jenkins — это популярный инструмент для автоматизации CI/CD процессов, но он не единственный. Существует множество альтернатив, каждая из которых имеет свои преимущества и недостатки. В этом документе мы рассмотрим основные альтернативы Jenkins и поможем вам выбрать наиболее подходящий инструмент.

### Зачем искать альтернативы Jenkins?

- **Сложность настройки** — Jenkins требует времени на установку и конфигурацию
- **Обслуживание** — нужно следить за обновлениями, плагинами, безопасностью
- **Инфраструктура** — требуется собственный сервер
- **Современные возможности** — некоторые альтернативы предлагают более современный подход

---

## GitLab CI/CD

### Описание

GitLab CI/CD — встроенная система автоматизации в GitLab. Не требует дополнительной установки, если вы используете GitLab для хранения кода.

### Преимущества

✅ **Интеграция из коробки** — все в одном месте (Git + CI/CD)
✅ **Простая конфигурация** — один файл `.gitlab-ci.yml`
✅ **Docker-native** — отличная поддержка контейнеров
✅ **Бесплатные Runner'ы** — в облачной версии
✅ **Auto DevOps** — автоматическая настройка CI/CD
✅ **Kubernetes интеграция** — нативная поддержка

### Недостатки

❌ Привязка к GitLab
❌ Меньше плагинов чем у Jenkins
❌ Ограничения в бесплатной версии

### Пример конфигурации

```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - deploy

variables:
  BITRIX_PATH: "/var/www/bitrix24"

# Тестирование
test:
  stage: test
  image: php:8.1
  before_script:
    - apt-get update && apt-get install -y git
    - curl -sS https://getcomposer.org/installer | php
    - php composer.phar install
  script:
    - vendor/bin/phpunit tests/
    - vendor/bin/phpcs --standard=PSR12 src/
  only:
    - merge_requests
    - main

# Сборка
build:
  stage: build
  image: node:18
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 hour
  only:
    - main

# Деплой на staging
deploy_staging:
  stage: deploy
  image: alpine:latest
  before_script:
    - apk add --no-cache rsync openssh
    - mkdir -p ~/.ssh
    - echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
  script:
    - rsync -avz --delete dist/ user@staging.example.com:$BITRIX_PATH/local/modules/mymodule/
    - ssh user@staging.example.com "cd $BITRIX_PATH && php bitrix/modules/main/tools/migrations.php"
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - main

# Деплой на production (только вручную)
deploy_production:
  stage: deploy
  image: alpine:latest
  before_script:
    - apk add --no-cache rsync openssh
    - mkdir -p ~/.ssh
    - echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
  script:
    - rsync -avz --delete dist/ user@prod.example.com:$BITRIX_PATH/local/modules/mymodule/
    - ssh user@prod.example.com "cd $BITRIX_PATH && php bitrix/modules/main/tools/migrations.php"
  environment:
    name: production
    url: https://bitrix24.example.com
  when: manual
  only:
    - main
```

### Когда использовать

- Вы уже используете GitLab
- Нужна простая настройка
- Работаете с Docker/Kubernetes
- Хотите все в одном месте

---

## GitHub Actions

### Описание

GitHub Actions — встроенная CI/CD система от GitHub. Работает прямо в репозитории GitHub.

### Преимущества

✅ **Интеграция с GitHub** — нативная поддержка
✅ **Marketplace** — тысячи готовых actions
✅ **Бесплатно для публичных репозиториев**
✅ **Простой синтаксис YAML**
✅ **Matrix builds** — тестирование на разных версиях
✅ **GitHub Packages** — встроенный Docker registry

### Недостатки

❌ Привязка к GitHub
❌ Ограничения по времени выполнения
❌ Дороже для приватных репозиториев

### Пример конфигурации

```yaml
# .github/workflows/bitrix24-ci.yml
name: Bitrix24 Module CI/CD

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  PHP_VERSION: '8.1'
  NODE_VERSION: '18'

jobs:
  # Тестирование PHP кода
  test-php:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        php-version: ['7.4', '8.0', '8.1']

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php-version }}
          extensions: mbstring, xml, pdo_mysql
          coverage: xdebug

      - name: Install dependencies
        run: composer install --prefer-dist --no-progress

      - name: Run PHPUnit tests
        run: vendor/bin/phpunit --coverage-clover coverage.xml

      - name: Run PHP CodeSniffer
        run: vendor/bin/phpcs --standard=PSR12 src/

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage.xml

  # Тестирование JavaScript
  test-js:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run tests
        run: npm test

  # Сборка
  build:
    runs-on: ubuntu-latest
    needs: [test-php, test-js]

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build assets
        run: npm run build

      - name: Upload build artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-files
          path: dist/
          retention-days: 1

  # Деплой на staging
  deploy-staging:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/develop'

    environment:
      name: staging
      url: https://staging.example.com

    steps:
      - name: Download build artifacts
        uses: actions/download-artifact@v3
        with:
          name: build-files
          path: dist/

      - name: Deploy to staging
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.STAGING_HOST }}
          username: ${{ secrets.STAGING_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "dist/*"
          target: "/var/www/bitrix24/local/modules/mymodule/"

      - name: Run migrations
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.STAGING_HOST }}
          username: ${{ secrets.STAGING_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /var/www/bitrix24
            php bitrix/modules/main/tools/migrations.php

  # Деплой на production
  deploy-production:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'

    environment:
      name: production
      url: https://bitrix24.example.com

    steps:
      - name: Download build artifacts
        uses: actions/download-artifact@v3
        with:
          name: build-files
          path: dist/

      - name: Deploy to production
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "dist/*"
          target: "/var/www/bitrix24/local/modules/mymodule/"

      - name: Create backup
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /var/www/bitrix24
            tar -czf backup-$(date +%Y%m%d-%H%M%S).tar.gz local/modules/mymodule/

      - name: Run migrations
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /var/www/bitrix24
            php bitrix/modules/main/tools/migrations.php

      - name: Notify Slack
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: 'Production deployment completed'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### Когда использовать

- Используете GitHub
- Нужен большой выбор готовых actions
- Разрабатываете open-source проекты
- Нужна простая настройка

---

## TeamCity

### Описание

TeamCity — мощная CI/CD система от JetBrains. Коммерческий продукт с бесплатной версией.

### Преимущества

✅ **Мощный UI** — удобный веб-интерфейс
✅ **Kotlin DSL** — конфигурация как код
✅ **Отличная поддержка** — от JetBrains
✅ **Build chains** — сложные зависимости между сборками
✅ **IDE интеграция** — с продуктами JetBrains
✅ **Бесплатно до 100 конфигураций**

### Недостатки

❌ Платный для больших команд
❌ Требует установки и настройки
❌ Тяжелее чем облачные решения

### Пример конфигурации

```kotlin
// .teamcity/settings.kts
import jetbrains.buildServer.configs.kotlin.v2019_2.*
import jetbrains.buildServer.configs.kotlin.v2019_2.buildSteps.script
import jetbrains.buildServer.configs.kotlin.v2019_2.triggers.vcs

version = "2019.2"

project {
    buildType(Test)
    buildType(Build)
    buildType(DeployStaging)
    buildType(DeployProduction)
}

object Test : BuildType({
    name = "Test"

    vcs {
        root(DslContext.settingsRoot)
    }

    steps {
        script {
            name = "Composer Install"
            scriptContent = "composer install"
        }

        script {
            name = "PHPUnit Tests"
            scriptContent = "vendor/bin/phpunit tests/"
        }

        script {
            name = "Code Style Check"
            scriptContent = "vendor/bin/phpcs --standard=PSR12 src/"
        }
    }

    triggers {
        vcs {
            branchFilter = "+:*"
        }
    }
})

object Build : BuildType({
    name = "Build"

    dependencies {
        snapshot(Test) {}
    }

    steps {
        script {
            name = "NPM Install"
            scriptContent = "npm ci"
        }

        script {
            name = "Build Assets"
            scriptContent = "npm run build"
        }
    }

    artifactRules = "dist/** => dist.zip"
})

object DeployStaging : BuildType({
    name = "Deploy to Staging"

    dependencies {
        artifacts(Build) {
            artifactRules = "dist.zip!** => dist/"
        }
    }

    steps {
        script {
            name = "Deploy Files"
            scriptContent = """
                rsync -avz --delete dist/ user@staging:/var/www/bitrix24/local/modules/mymodule/
            """.trimIndent()
        }

        script {
            name = "Run Migrations"
            scriptContent = """
                ssh user@staging "cd /var/www/bitrix24 && php bitrix/modules/main/tools/migrations.php"
            """.trimIndent()
        }
    }
})
```

### Когда использовать

- Большая команда разработчиков
- Нужен мощный UI
- Используете продукты JetBrains
- Сложные build pipelines

---

## CircleCI

### Описание

CircleCI — облачная CI/CD платформа. Быстрая настройка, мощные возможности.

### Преимущества

✅ **Быстрая настройка** — минуты, а не часы
✅ **Docker-first** — отличная поддержка контейнеров
✅ **Orbs** — переиспользуемые конфигурации
✅ **SSH debugging** — можно подключиться к контейнеру
✅ **Бесплатный план** — достаточно для небольших проектов

### Недостатки

❌ Дорого при масштабировании
❌ Сложный pricing
❌ Меньше интеграций чем у Jenkins

### Пример конфигурации

```yaml
# .circleci/config.yml
version: 2.1

orbs:
  php: circleci/php@1.1.0
  node: circleci/node@5.0.0

workflows:
  test-build-deploy:
    jobs:
      - test-php
      - test-js
      - build:
          requires:
            - test-php
            - test-js
      - deploy-staging:
          requires:
            - build
          filters:
            branches:
              only: develop
      - hold-production:
          type: approval
          requires:
            - build
          filters:
            branches:
              only: main
      - deploy-production:
          requires:
            - hold-production
          filters:
            branches:
              only: main

jobs:
  test-php:
    docker:
      - image: cimg/php:8.1
      - image: cimg/mysql:8.0
        environment:
          MYSQL_ROOT_PASSWORD: rootpass
          MYSQL_DATABASE: bitrix24_test

    steps:
      - checkout

      - restore_cache:
          keys:
            - composer-v1-{{ checksum "composer.lock" }}
            - composer-v1-

      - run:
          name: Install Composer dependencies
          command: composer install --no-interaction --prefer-dist

      - save_cache:
          key: composer-v1-{{ checksum "composer.lock" }}
          paths:
            - vendor

      - run:
          name: Wait for MySQL
          command: dockerize -wait tcp://localhost:3306 -timeout 1m

      - run:
          name: Run PHPUnit
          command: vendor/bin/phpunit --coverage-html coverage

      - run:
          name: Run PHPCS
          command: vendor/bin/phpcs --standard=PSR12 src/

      - store_test_results:
          path: test-results

      - store_artifacts:
          path: coverage

  test-js:
    docker:
      - image: cimg/node:18.0

    steps:
      - checkout

      - restore_cache:
          keys:
            - npm-v1-{{ checksum "package-lock.json" }}
            - npm-v1-

      - run:
          name: Install NPM dependencies
          command: npm ci

      - save_cache:
          key: npm-v1-{{ checksum "package-lock.json" }}
          paths:
            - node_modules

      - run:
          name: Run ESLint
          command: npm run lint

      - run:
          name: Run Jest tests
          command: npm test -- --coverage

      - store_test_results:
          path: test-results

      - store_artifacts:
          path: coverage

  build:
    docker:
      - image: cimg/node:18.0

    steps:
      - checkout

      - restore_cache:
          keys:
            - npm-v1-{{ checksum "package-lock.json" }}

      - run:
          name: Install dependencies
          command: npm ci

      - run:
          name: Build assets
          command: npm run build

      - persist_to_workspace:
          root: .
          paths:
            - dist

  deploy-staging:
    docker:
      - image: cimg/base:stable

    steps:
      - attach_workspace:
          at: .

      - add_ssh_keys:
          fingerprints:
            - "xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx"

      - run:
          name: Deploy to staging
          command: |
            rsync -avz --delete dist/ $STAGING_USER@$STAGING_HOST:/var/www/bitrix24/local/modules/mymodule/

      - run:
          name: Run migrations
          command: |
            ssh $STAGING_USER@$STAGING_HOST "cd /var/www/bitrix24 && php bitrix/modules/main/tools/migrations.php"

  deploy-production:
    docker:
      - image: cimg/base:stable

    steps:
      - attach_workspace:
          at: .

      - add_ssh_keys:
          fingerprints:
            - "yy:yy:yy:yy:yy:yy:yy:yy:yy:yy:yy:yy:yy:yy:yy:yy"

      - run:
          name: Create backup
          command: |
            ssh $PROD_USER@$PROD_HOST "cd /var/www/bitrix24 && tar -czf backup-$(date +%Y%m%d-%H%M%S).tar.gz local/modules/mymodule/"

      - run:
          name: Deploy to production
          command: |
            rsync -avz --delete dist/ $PROD_USER@$PROD_HOST:/var/www/bitrix24/local/modules/mymodule/

      - run:
          name: Run migrations
          command: |
            ssh $PROD_USER@$PROD_HOST "cd /var/www/bitrix24 && php bitrix/modules/main/tools/migrations.php"
```

### Когда использовать

- Нужна быстрая настройка
- Работаете с Docker
- Нужен SSH debugging
- Небольшая или средняя команда

---

## Travis CI

### Описание

Travis CI — один из первых облачных CI сервисов. Бесплатен для open-source проектов.

### Преимущества

✅ **Бесплатно для open-source**
✅ **Простая настройка**
✅ **GitHub интеграция**
✅ **Matrix builds**

### Недостатки

❌ Потерял популярность
❌ Дорого для приватных проектов
❌ Ограниченная поддержка

### Пример конфигурации

```yaml
# .travis.yml
language: php

php:
  - '7.4'
  - '8.0'
  - '8.1'

services:
  - mysql

cache:
  directories:
    - vendor
    - node_modules

before_install:
  - nvm install 18
  - mysql -e 'CREATE DATABASE bitrix24_test;'

install:
  - composer install --no-interaction --prefer-dist
  - npm ci

script:
  - vendor/bin/phpunit --coverage-clover coverage.xml
  - vendor/bin/phpcs --standard=PSR12 src/
  - npm run lint
  - npm test

after_success:
  - bash <(curl -s https://codecov.io/bash)

deploy:
  - provider: script
    script: bash deploy-staging.sh
    on:
      branch: develop

  - provider: script
    script: bash deploy-production.sh
    on:
      branch: main
```

### Когда использовать

- Open-source проект
- Используете GitHub
- Нужна простота

---

## Bamboo

### Описание

Bamboo — CI/CD от Atlassian. Интегрируется с Jira и Bitbucket.

### Преимущества

✅ **Интеграция с Atlassian** — Jira, Bitbucket, Confluence
✅ **Мощные возможности**
✅ **Build plans**
✅ **Deployment projects**

### Недостатки

❌ Дорогой
❌ Сложная настройка
❌ Меньше community плагинов

### Когда использовать

- Используете Atlassian stack (Jira, Bitbucket)
- Большая enterprise команда
- Нужна глубокая интеграция

---

## Azure DevOps

### Описание

Azure DevOps (ранее VSTS) — полноценная DevOps платформа от Microsoft.

### Преимущества

✅ **Полный DevOps цикл** — от планирования до мониторинга
✅ **Azure интеграция**
✅ **Бесплатно для небольших команд**
✅ **Отличная документация**

### Недостатки

❌ Сложный интерфейс
❌ Привязка к Microsoft ecosystem

### Пример конфигурации

```yaml
# azure-pipelines.yml
trigger:
  - main
  - develop

pool:
  vmImage: 'ubuntu-latest'

variables:
  phpVersion: '8.1'
  nodeVersion: '18'

stages:
  - stage: Test
    jobs:
      - job: TestPHP
        steps:
          - task: UsePHP@0
            inputs:
              versionSpec: $(phpVersion)

          - script: composer install
            displayName: 'Install Composer dependencies'

          - script: vendor/bin/phpunit
            displayName: 'Run PHPUnit tests'

          - script: vendor/bin/phpcs --standard=PSR12 src/
            displayName: 'Run PHPCS'

      - job: TestJS
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: $(nodeVersion)

          - script: npm ci
            displayName: 'Install NPM dependencies'

          - script: npm run lint
            displayName: 'Run ESLint'

          - script: npm test
            displayName: 'Run Jest tests'

  - stage: Build
    dependsOn: Test
    jobs:
      - job: Build
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: $(nodeVersion)

          - script: npm ci
            displayName: 'Install dependencies'

          - script: npm run build
            displayName: 'Build assets'

          - publish: $(System.DefaultWorkingDirectory)/dist
            artifact: build-files

  - stage: DeployStaging
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
    jobs:
      - deployment: DeployStaging
        environment: staging
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: build-files

                - task: CopyFilesOverSSH@0
                  inputs:
                    sshEndpoint: 'Staging Server'
                    sourceFolder: '$(Pipeline.Workspace)/build-files'
                    targetFolder: '/var/www/bitrix24/local/modules/mymodule/'
```

### Когда использовать

- Используете Azure
- Нужен полный DevOps цикл
- Работаете с .NET (но не обязательно)

---

## Drone CI

### Описание

Drone CI — легковесная, контейнерная CI/CD система. Open-source.

### Преимущества

✅ **Container-native**
✅ **Open-source**
✅ **Простая настройка**
✅ **Легковесный**

### Недостатки

❌ Меньше community
❌ Меньше плагинов

### Пример конфигурации

```yaml
# .drone.yml
kind: pipeline
type: docker
name: bitrix24-module

steps:
  - name: test-php
    image: php:8.1
    commands:
      - curl -sS https://getcomposer.org/installer | php
      - php composer.phar install
      - vendor/bin/phpunit tests/
      - vendor/bin/phpcs --standard=PSR12 src/

  - name: test-js
    image: node:18
    commands:
      - npm ci
      - npm run lint
      - npm test

  - name: build
    image: node:18
    commands:
      - npm ci
      - npm run build
    when:
      branch:
        - main
        - develop

  - name: deploy-staging
    image: appleboy/drone-scp
    settings:
      host:
        from_secret: staging_host
      username:
        from_secret: staging_user
      key:
        from_secret: ssh_key
      source: dist/*
      target: /var/www/bitrix24/local/modules/mymodule/
    when:
      branch:
        - develop

  - name: deploy-production
    image: appleboy/drone-scp
    settings:
      host:
        from_secret: prod_host
      username:
        from_secret: prod_user
      key:
        from_secret: ssh_key
      source: dist/*
      target: /var/www/bitrix24/local/modules/mymodule/
    when:
      branch:
        - main
      event:
        - promote
```

### Когда использовать

- Нужен простой и легковесный CI
- Работаете с Docker
- Хотите self-hosted решение

---

## Bitbucket Pipelines

### Описание

Bitbucket Pipelines — встроенный CI/CD в Bitbucket.

### Преимущества

✅ **Интеграция с Bitbucket**
✅ **Простая настройка**
✅ **Docker-based**
✅ **Бесплатные минуты**

### Недостатки

❌ Привязка к Bitbucket
❌ Ограничения в бесплатной версии

### Пример конфигурации

```yaml
# bitbucket-pipelines.yml
image: php:8.1

pipelines:
  default:
    - step:
        name: Test PHP
        caches:
          - composer
        script:
          - curl -sS https://getcomposer.org/installer | php
          - php composer.phar install
          - vendor/bin/phpunit tests/
          - vendor/bin/phpcs --standard=PSR12 src/

    - step:
        name: Test JS
        image: node:18
        caches:
          - node
        script:
          - npm ci
          - npm run lint
          - npm test

  branches:
    develop:
      - step:
          name: Build
          image: node:18
          caches:
            - node
          script:
            - npm ci
            - npm run build
          artifacts:
            - dist/**

      - step:
          name: Deploy to Staging
          deployment: staging
          script:
            - pipe: atlassian/rsync-deploy:0.4.4
              variables:
                USER: $STAGING_USER
                SERVER: $STAGING_HOST
                REMOTE_PATH: '/var/www/bitrix24/local/modules/mymodule/'
                LOCAL_PATH: 'dist/'

    main:
      - step:
          name: Build
          image: node:18
          caches:
            - node
          script:
            - npm ci
            - npm run build
          artifacts:
            - dist/**

      - step:
          name: Deploy to Production
          deployment: production
          trigger: manual
          script:
            - pipe: atlassian/rsync-deploy:0.4.4
              variables:
                USER: $PROD_USER
                SERVER: $PROD_HOST
                REMOTE_PATH: '/var/www/bitrix24/local/modules/mymodule/'
                LOCAL_PATH: 'dist/'
```

### Когда использовать

- Используете Bitbucket
- Нужна простая настройка
- Небольшой проект

---

## Concourse CI

### Описание

Concourse CI — современная CI/CD система с уникальным подходом.

### Преимущества

✅ **Декларативные pipeline**
✅ **Reproducible builds**
✅ **Resource-based**
✅ **Open-source**

### Недостатки

❌ Крутая кривая обучения
❌ Меньше community

### Когда использовать

- Нужны reproducible builds
- Сложные pipeline
- Опытная команда

---

## Сравнительная таблица

| Инструмент | Цена | Облако | Self-hosted | Простота | Docker | Плагины |
|------------|------|--------|-------------|----------|--------|---------|
| **Jenkins** | Бесплатно | ❌ | ✅ | ⭐⭐ | ✅ | ⭐⭐⭐⭐⭐ |
| **GitLab CI/CD** | Freemium | ✅ | ✅ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **GitHub Actions** | Freemium | ✅ | ❌ | ⭐⭐⭐⭐⭐ | ✅ | ⭐⭐⭐⭐ |
| **TeamCity** | Платно | ✅ | ✅ | ⭐⭐⭐ | ✅ | ⭐⭐⭐ |
| **CircleCI** | Freemium | ✅ | ❌ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Travis CI** | Freemium | ✅ | ❌ | ⭐⭐⭐⭐ | ✅ | ⭐⭐ |
| **Bamboo** | Платно | ❌ | ✅ | ⭐⭐ | ✅ | ⭐⭐ |
| **Azure DevOps** | Freemium | ✅ | ✅ | ⭐⭐⭐ | ✅ | ⭐⭐⭐ |
| **Drone CI** | Freemium | ✅ | ✅ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| **Bitbucket Pipelines** | Freemium | ✅ | ❌ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Concourse CI** | Бесплатно | ❌ | ✅ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ |

---

## Как выбрать?

### По размеру команды

**Малая команда (1-5 человек)**
- GitHub Actions
- GitLab CI/CD
- Bitbucket Pipelines

**Средняя команда (5-20 человек)**
- CircleCI
- GitLab CI/CD
- Azure DevOps

**Большая команда (20+ человек)**
- Jenkins
- TeamCity
- Bamboo
- Azure DevOps

### По типу проекта

**Open-source проект**
- GitHub Actions (бесплатно)
- Travis CI (бесплатно)
- GitLab CI/CD (бесплатно)

**Стартап**
- GitHub Actions
- GitLab CI/CD
- CircleCI

**Enterprise**
- TeamCity
- Bamboo
- Azure DevOps
- Jenkins

### По инфраструктуре

**Облако**
- GitHub Actions
- CircleCI
- GitLab CI/CD (SaaS)

**Self-hosted**
- Jenkins
- GitLab CI/CD
- Drone CI
- TeamCity

**Гибрид**
- GitLab CI/CD
- Azure DevOps
- TeamCity

---

## Рекомендации для Битрикс24

### Для небольших проектов

**Рекомендация:** GitHub Actions или GitLab CI/CD

**Почему:**
- Простая настройка
- Не нужно поддерживать инфраструктуру
- Бесплатно для небольших проектов
- Все в одном месте с кодом

**Пример workflow:**
```
1. Push в GitHub/GitLab
2. Автоматические тесты (PHPUnit, PHPCS)
3. Сборка assets (npm run build)
4. Деплой на staging (develop ветка)
5. Ручной деплой на production (main ветка)
```

### Для средних проектов

**Рекомендация:** GitLab CI/CD или CircleCI

**Почему:**
- Больше возможностей для кастомизации
- Лучше для Docker-based workflow
- Хорошая производительность
- Разумная цена

**Пример workflow:**
```
1. Push в репозиторий
2. Параллельные тесты (PHP + JS)
3. Сборка Docker образа
4. Деплой в Kubernetes staging
5. Интеграционные тесты
6. Ручной approve
7. Деплой в production
```

### Для больших проектов

**Рекомендация:** Jenkins или TeamCity

**Почему:**
- Полный контроль
- Сложные pipeline
- Интеграция с корпоративными системами
- Можно разместить на своих серверах

**Пример workflow:**
```
1. Webhook от Git
2. Статический анализ (SonarQube)
3. Unit тесты на нескольких версиях PHP
4. Integration тесты
5. Security сканирование
6. Сборка артефактов
7. Деплой на staging
8. Автоматические E2E тесты
9. Performance тесты
10. Ручной approve от QA
11. Деплой на production с blue-green strategy
12. Smoke тесты
13. Уведомления в Slack/Email
```

### Специфичные рекомендации для Битрикс24

1. **Модули для Битрикс24**
   - GitHub Actions или GitLab CI/CD
   - Фокус на тестирование и сборку assets
   - Простой деплой

2. **Интеграции через REST API**
   - CircleCI или GitHub Actions
   - Акцент на API тестах
   - Docker для изоляции

3. **Коробочные решения**
   - Jenkins или GitLab CI/CD (self-hosted)
   - Полный цикл тестирования
   - Сложный деплой с миграциями

4. **SaaS приложения для Битрикс24**
   - GitHub Actions или CircleCI
   - CD в облако (AWS, GCP, Azure)
   - Kubernetes деплой

---

## Заключение

### Топ-3 для быстрого старта

1. **GitHub Actions** — если используете GitHub
2. **GitLab CI/CD** — если нужен полный контроль
3. **CircleCI** — если нужна производительность

### Топ-3 для enterprise

1. **Jenkins** — максимальная гибкость
2. **TeamCity** — лучший UI
3. **Azure DevOps** — полный DevOps цикл

### Миграция с Jenkins

Если вы уже используете Jenkins и думаете о миграции:

1. **На GitLab CI/CD** — если нужен self-hosted и GitLab
2. **На GitHub Actions** — если используете GitHub
3. **На TeamCity** — если нужен лучший UI
4. **Оставайтесь на Jenkins** — если все работает и нет причин менять

---

**Автор:** Claude
**Версия:** 1.0
**Дата:** 2024
