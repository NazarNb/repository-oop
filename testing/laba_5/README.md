# Звіт з лабораторної роботи
## Тема: Налаштування CI/CD процесів за допомогою GitHub Actions

---

### **Мета роботи**
Ознайомитися з основними концепціями та інструментами автоматизації CI/CD у середовищі GitHub Actions. Навчитися створювати автоматичні воркфлоу для перевірки Python-коду, налаштовувати ручний та періодичний запуск процесів (за розкладом), а також реалізовувати багатозадачні конвеєри з умовним виконанням кроків.

---

### **Хід виконання роботи**

#### **1. Створення конвеєра CI для Python-проєкту (`Python Application CI`)**
* У корені репозиторію `repository-oop` було створено директорію `.github/workflows/` та файл `python-app.yml`.
* Конвеєр налаштовано на автоматичний запуск під час виконання `push` або `pull_request` у головну гілку (`main`).
* Налаштовано інсередовище `ubuntu-latest`, розгортання `Python 3.10` та автоматичний запуск скрипта `main.py`.
* **Результат:** Конвеєр успішно виконує тестування коду, набувши статусу **Success** (зелена позначка).

```yaml
name: Python Application CI

on:
  push:
    branches: [ "main", "master" ]
  pull_request:
    branches: [ "main", "master" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v4
      - name: Set up Python 3.10
        uses: actions/setup-python@v4
        with:
          python-version: "3.10"
      - name: Run Python Script
        run: python testing/laba_5/main.py
```

---

#### **2. Налаштування ручного запуску та запуску за розкладом (`Manual and Scheduled Workflow`)**
* Створено воркфлоу `manual-schedule.yml` з можливістю введення параметрів користувачем (`workflow_dispatch`) та автоматичним виконанням щопонеділка о 09:00 UTC (`cron: '0 9 * * 1'`).
* Реалізовано крок із виведенням привітального повідомлення у консоль.

```yaml
name: Manual and Scheduled Workflow

on:
  workflow_dispatch:
    inputs:
      username:
        description: 'Введіть імʼя користувача'
        required: true
        default: 'Student'
  schedule:
    - cron: '0 9 * * 1'

jobs:
  run_manual:
    runs-on: ubuntu-latest
    steps:
      - name: Print Greeting
        run: echo "Hello, World!"
```

---

#### **3. Створення багатозадачного конвеєра з умовами (`Multi-Job with Conditions`)**
* Створено файл `multi-job-conditions.yml` для тестування залежностей між завдяннями (`needs`) та умовного виконання (`if`).
* Проведено серію запусків через панель управління GitHub Actions:
  1. **Запуск із параметром `Admin`**: обидва завдання (`job_one` та `job_two`) успішно виконані зі статусом **Success**.
  2. **Запуск із параметром `Executer`**: друге завдання (`job_two`) було пропущено системою через невиконання умови `if: github.event.inputs.executor != 'Executer'`, отримавши статус **Skipped**.

```yaml
name: Multi-Job with Conditions

on:
  workflow_dispatch:
    inputs:
      executor:
        description: 'Executor name'
        required: true
        default: 'Admin'

jobs:
  job_one:
    name: Run First Job
    runs-on: ubuntu-latest
    steps:
      - name: First Step
        run: echo "First job executed successfully!"

  job_two:
    name: Run Second Job Conditional
    runs-on: ubuntu-latest
    needs: job_one
    if: github.event.inputs.executor != 'Executer'
    steps:
      - name: Second Step
        run: echo "Second job executed successfully!"
```
## Скріншоти:
![Скріншот 1](images/im1.png)
![Скріншот 2](images/im2.png)
![Скріншот 3](images/im3.png)
[![Python Application CI](https://github.com/NazarNb/repository-oop/actions/workflows/python-app.yml/badge.svg)](https://github.com/NazarNb/repository-oop/actions/workflows/python-app.yml)
---

### **Висновки**
У ході виконання лабораторної роботи було успішно засвоєно роботу з хмарним інструментом інтеграції та розгортання **GitHub Actions**. Здійснено практичне налаштування автоматичного тестування коду, вивчено механізми тригерів `push`, `workflow_dispatch` та `schedule`, а також опановано керування залежностями завдань та умовне виконання кроків (`Skipped status`). Усі створені конвеєри перевірено та успішно виконано в репозиторії.