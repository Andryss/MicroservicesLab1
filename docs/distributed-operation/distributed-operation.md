# Распределённая бизнес-операция

## 0. Общее описание

- Пользователь начинает оформление заказа (HTTP), периодически запрашивает статус (HTTP)
- `Order` управляет Saga оформления

![Оформление заказа](img/order-checkout.svg)

<details>
<summary>Исходник PlantUML и генерация PNG/SVG</summary>

```plantuml
@startuml OrderCheckout
!theme plain
hide footbox
skinparam defaultFontSize 14
skinparam sequenceMessageAlign center

actor "Пользователь\nCheckout" as checkout
participant Order as orders
participant Pharmacy as pharmacy
participant Payment as payment
participant Courier as courier

checkout -> checkout : Выбрать товары, адрес,\nдату и время доставки
checkout -> orders : POST /orders\ncheckoutId, товары, условия доставки
orders -> orders : Сохранить RESERVING\nи задание первого шага
orders --> checkout : orderId, RESERVING

par Оформление заказа
    orders ->> pharmacy : ReserveStock(orderId)
    pharmacy -> pharmacy : Сохранить резерв товара
    pharmacy -->> orders : Резерв подтверждён

    orders ->> payment : ChargePayment(orderId)
    payment -> payment : Провести оплату
    payment -->> orders : Оплата подтверждена

    orders ->> courier : CreateDeliveryTask(orderId)\nадрес, дата и время
    courier -> courier : Проверить актуальные условия\nи сохранить задание
    courier -->> orders : Задание создано,\nусловия подтверждены
    orders -> orders : Сохранить RESERVED
else Получение статуса
    loop status == RESERVING
        checkout -> orders : GET /orders/{orderId}
        orders --> checkout : status, substatus
    end
end

@enduml
```

```bash
# Из корня репозитория; нужна команда plantuml.
format=svg # или png
image="docs/distributed-operation/img/order-checkout.$format"
sed -n '/^@startuml OrderCheckout$/,/^@enduml$/p' docs/distributed-operation/distributed-operation.md \
  > /tmp/microservices-order-checkout.puml
plantuml -t"$format" -pipe < /tmp/microservices-order-checkout.puml > "$image"
```

</details>

| Результат | Для пользователя | Для аптеки |
| --- | --- | --- |
| `RESERVING` | Лоадер, опрос статуса | Заказ ещё недоступен для сборки |
| `RESERVED` | Заказ оформлен | Аптекарь может взять заказ в сборку |
| `RESERVATION_FAILED` | Оформление не удалось | Заказ недоступен для сборки |

<details>
<summary>1. Создание заказа — Order</summary>

- `POST /orders` — сохраняет состав и условия доставки; создаёт заказ в `RESERVING`.
- `checkoutId` — ключ повтора создания. Один ключ — один `orderId`.
- `GET /orders/{orderId}` — возвращает текущие статус и подстатус.
- Через очередь Order запускает резерв товара. После перезапуска продолжает обработку.

</details>

<details>
<summary>2. Резервирование товара — Pharmacy</summary>

- `ReserveStock(orderId)` — проверяет наличие товара и сохраняет резерв в БД
  - Сценарий отказа: нужного количества товара уже нет
- При успехе Order запускает следующий шаг: оплату
- `CancelStockReservation(orderId)` — фиксирует отмену и освобождает существующий резерв

</details>

<details>
<summary>3. Оплата — Payment</summary>

- `ChargePayment(orderId)` — проводит списание и сохраняет результат платежа
  - Сценарий отказа: карта пользователя заблокирована, списание невозможно
- При успехе Order запускает следующий шаг: создание курьерского задания
- `CancelPayment(orderId)` — отменяет незавершённый платёж или возвращает списанное.

</details>

<details>
<summary>4. Создание курьерского задания — Courier</summary>

- `CreateDeliveryTask(orderId)` — проверяет актуальность выбранных адреса, даты и времени
  - Сценарий отказа: заказ уже невозможно выполнить на выбранных условиях доставки
- При успехе Order переводит заказ в `RESERVED`
- `CancelDeliveryTask(orderId)` — фиксирует отмену и отменяет существующее задание

</details>
