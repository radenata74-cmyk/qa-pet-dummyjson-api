# qa-pet-dummyjson-api
REST API testing pet-project (DummyJSON): CRUD test suite, JSON contract validation, and automated checks in Postman &amp; Newman with test checklist.
# QA Pet-Project: REST API Testing (DummyJSON)

Standalone pet-project for functional, contract, and negative REST API testing against the public **DummyJSON** mock API (`https://dummyjson.com`) using **Postman** and **Newman**.

## Repository Structure
* `DummyJSON QA.postman_collection.json` — Postman collection (v2.1.0) with `After response` scripts, `Content-Type` checks, and `try/catch` JSON parsing guards
* `environment.json` — `DummyJSON QA` environment variables (including `productId` saved from `TC-01`)
* `checklist.md` — test checklist covering CRUD, contracts, and edge/negative cases
* `README.md` — project overview and run instructions

## Covered Scenarios
| ID | Method & Endpoint | Expected Status | Assertions |
| :--- | :--- | :--- | :--- |
| **TC-01** | `POST /products/add` | `201 Created` | Status `201`, `id`/`title`/`price`/`category` checks, saving `productId` |
| **TC-02** | `GET /products/1` | `200 OK` | Status `200`, product contract and field types |
| **TC-03** | `PUT /products/1` | `200 OK` | Status `200`, `title` update verification, JSON parse guard |
| **TC-04** | `DELETE /products/1` | `200 OK` | Status `200`, `isDeleted: true` flag, JSON parse guard |
| **TC-05** | `GET /products?limit=10&skip=0` | `200 OK` | Status `200`, pagination contract (`products`, `limit`, `skip`, `total`), JSON parse guard |
| **TC-06** | `GET /products/999999` | `404 Not Found` | Status `404` for non-existent ID |
| **TC-07** | `GET /products/abc` | `400` or `404` | Status `400` or `404` for invalid ID format |

## Latest Runner Verification
* **Result:** 12/12 passed, 0 failed, 0 errors (1 iteration, 4s 91ms, avg. response time 219 ms)[cite: 16, 17, 18]

## Local Run via Newman
Install Newman globally (requires Node.js):
```bash
npm install -g newman
