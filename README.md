# qa-pet-dummyjson-api
REST API testing pet-project (DummyJSON): CRUD test suite, JSON contract validation, and automated checks in Postman &amp; Newman with test checklist.
# QA Pet-Project: REST API Testing (DummyJSON)

Учебный pet-проект по функциональному и контрактному тестированию REST API на базе публичного стенда **DummyJSON** (`https://dummyjson.com`) с использованием **Postman** и **Newman**.

## Состав репозитория
* `collection.json` — коллекция запросов Postman с автотестами (`After response` scripts)
* `environment.json` — окружение `DummyJSON QA` с переменными прогона
* `checklist.md` — чек-лист проверок CRUD, контрактов и негативных сценариев
* `README.md` — описание проекта и инструкция по запуску

## Покрытые сценарии
| ID | Метод и эндпоинт | Ожидаемый результат | Проверки в автотестах |
| :--- | :--- | :--- | :--- |
| **TC-01** | `POST /products/add` | `201 Created` | Статус-код `201`, наличие и типы полей `id`, `title`, `price`, `category`, сохранение `productId` |
| **TC-02** | `GET /products/1` | `200 OK` | Статус-код `200`, валидация контракта и типов данных сущности |
| **TC-03** | `PUT /products/1` | `200 OK` | Статус-код `200`, подтверждение обновления поля `title` |
| **TC-04** | `DELETE /products/1` | `200 OK` | Статус-код `200`, наличие флага `isDeleted: true` в теле ответа |

## Локальный запуск через Newman
Убедитесь, что установлены Node.js и Newman:
```bash
npm install -g newman
