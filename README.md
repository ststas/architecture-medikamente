# Проектная работа 10 спринта: кейс «Медикаменте»

Защита конфиденциальных данных частной клиники при переходе от Excel и общего диска к единой платформе. Исходная архитектура — [project10-landscape.drawio](project10-landscape.drawio).

Этапы во всех заданиях одинаковые:
- **MVP** — через 2–3 месяца;
- **финал** — через год;
- **по условию** — когда наступит указанное условие.

## Оглавление

### [Задание 1. Анализ безопасности системы](Task1/)

| Документ | Содержание |
|---|---|
| [01-data-inventory.md](Task1/01-data-inventory.md) | конфиденциальные данные и хранилища As-Is |
| [02-problems.md](Task1/02-problems.md) | 13 проблемных зон с оценкой риска |
| [03-data-protection.md](Task1/03-data-protection.md) | данные для защиты, способы и меры защиты, DFD To-Be |
| [04-tagging.md](Task1/04-tagging.md) | классы C1–C4 и механизм тегирования данных |
| [dfd-as-is/](Task1/dfd-as-is/) | DFD текущего состояния: контекст и 9 процессов |
| [dfd-to-be/](Task1/dfd-to-be/) | DFD целевого состояния по тем же процессам |

### [Задание 2. Проектирование решения по Privacy by Design](Task2/)

| Документ | Содержание |
|---|---|
| [privacy-by-design-architecture.md](Task2/privacy-by-design-architecture.md) | блоки Privacy by Design, аналитический слой, домены данных и роли доступа |
| [c4-context-to-be.drawio](Task2/c4-context-to-be.drawio) | диаграмма контекста C4 целевого состояния |
| [c4-container-to-be.drawio](Task2/c4-container-to-be.drawio) | диаграмма контейнеров C4 |

### [Задание 3. Data Encryption at Rest and In Transit](Task3/)

| Документ | Содержание |
|---|---|
| [data-encryption-estimation.md](Task3/data-encryption-estimation.md) | классификация данных, необходимость и инструменты защиты, автоматизированный контроль, реестр средств защиты |

### [Задание 4. Узкие места при миграции](Task4/)

| Документ | Содержание |
|---|---|
| [ishikawa.md](Task4/ishikawa.md) | отчёт: анализ, проблемы по категориям, рекомендации с приоритетами, план миграции |
| [ishikawa.drawio](Task4/ishikawa.drawio) | диаграмма Исикавы |

PNG-копии всех диаграмм лежат в папках `png/` рядом с исходниками.
