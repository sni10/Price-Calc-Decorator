# Price Calc Decorator

[![Release](https://img.shields.io/github/v/release/sni10/Price-Calc-Decorator?logo=github)](https://github.com/sni10/Price-Calc-Decorator/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/sni10/Price-Calc-Decorator/tests.yml?logo=githubactions&logoColor=white&label=tests)](https://github.com/sni10/Price-Calc-Decorator/actions/workflows/tests.yml)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

REST API на Laravel для динамічного розрахунку ціни замовлення: знижки накладаються ланцюжком декораторів (Strategy + Decorator), тож нове правило — це новий клас без змін у наявному коді. Підходить для будь-якого товару з комплектаціями: вікна, авто, меблі, ПК.

![schema](schema.png)

## Розрахунок ціни

```
BasePriceStrategy                 order.base_price
  → CategoryPricingDecorator      знижка категорії
  → LocationPricingDecorator      знижка регіону
  → SellerDiscountDecorator       персональна знижка продавця
  → VolumeDiscountDecorator       знижка за обсяг (правило з умовою)
```

`RuleEngine` спершу застосовує вбудовані знижки (категорія, регіон, продавець), потім — активні правила з БД, для яких виконується умова. Опис кожного кроку зберігається в правилі.

Новий модифікатор: клас від `PriceDecorator` з `calculatePrice()` і `getDescription()`, підключений у `RuleEngine`.

## API (`/api/v1`)

| Метод | Шлях | |
|---|---|---|
| POST | `/register`, `/login`, `/refresh` | токени Sanctum (access + refresh) |
| POST | `/logout` | 🔒 |
| GET / POST | `/orders` | 🔒 список / створення |
| GET / POST / DELETE | `/orders/{order}` | 🔒 перегляд / оновлення / видалення |
| POST | `/calculate-price` | 🔒 розрахунок ціни |

```http
POST /api/v1/calculate-price
Authorization: Bearer <token>

{"order_id": 7, "category_id": 1, "location_id": 1, "quantity": 30, "base_price": 1000.0, "apply_seller_discount": 1}
```

Відповідь: `final_price` і список застосованих правил.

## Запуск

```bash
cp .env.example .env.test
make init          # build + up + створення БД + міграції
make db-seed       # тестові категорії, регіони, продавці, правила
make test          # PHPUnit
make help          # усі команди
```

Сервіси: nginx (`:8000`), php-fpm, MySQL 8, Redis. Стиль коду — Laravel Pint (`composer run lint`).

Тести на PR у `dev`, реліз `vX.Y.Z` — автоматично при мержі `stage` → `main`.
