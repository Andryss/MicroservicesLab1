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
  - Ключ идемпотентности — `checkoutId`, созданный клиентом до первого запроса
  - Дубль возвращает тот же заказ и его статус; новая Saga не запускается
  - Через очередь запускает резерв товара; после перезапуска продолжает обработку
- `GET /orders/{orderId}` — возвращает текущие статус и подстатус.

</details>

<details>
<summary>2. Резервирование товара — Pharmacy</summary>

- `ReserveStock(orderId)` — проверяет наличие товара и сохраняет резерв в БД
  - Ключ идемпотентности — `orderId`
  - Дубль успешного резервирования — успешный ответ без нового резерва
  - Ранее полученный отказ возвращается повторно
  - После сохранённой отмены резервирование по этому заказу не выполняется
  - Сценарий отказа: нужного количества товара уже нет
  - При успехе Order запускает следующий шаг: оплату
- `CancelStockReservation(orderId)` — фиксирует отмену и освобождает существующий резерв
  - Ключ идемпотентности — `orderId` в рамках этой операции
  - Если резервирования ещё не было — только сохраняет отметку отмены
  - Дубль завершённой отмены — успешный ответ без повторного освобождения

</details>

<details>
<summary>3. Оплата — Payment</summary>

- `ChargePayment(orderId)` — проводит списание и сохраняет результат платежа
  - Ключ идемпотентности — `orderId`
  - Дубль успешного списания — успешный ответ без нового списания
  - Ранее полученный отказ возвращается повторно
  - После сохранённой отмены последующие списания по этому заказу не выполняются
  - Сценарий отказа: карта пользователя заблокирована, списание невозможно
  - При успехе Order запускает следующий шаг: создание курьерского задания
- `CancelPayment(orderId)` — отменяет незавершённый платёж или возвращает списанное.
  - Ключ идемпотентности — `orderId` в рамках этой операции
  - Если списание ещё не запускалось — только сохраняет отметку отмены
  - Если списание выполняется — добивается его отмены либо возврата списанного
  - Дубль завершённой отмены — успешный ответ без повторного возврата

</details>

<details>
<summary>4. Создание курьерского задания — Courier</summary>

- `CreateDeliveryTask(orderId)` — проверяет актуальность выбранных адреса, даты и времени
  - Ключ идемпотентности — `orderId`
  - Дубль успешного создания — успешный ответ без нового задания
  - Ранее полученный отказ возвращается повторно
  - После сохранённой отмены задание по этому заказу не создаётся
  - Сценарий отказа: заказ уже невозможно выполнить на выбранных условиях доставки
  - При успехе Order переводит заказ в `RESERVED`
- `CancelDeliveryTask(orderId)` — фиксирует отмену и отменяет существующее задание
  - Ключ идемпотентности — `orderId` в рамках этой операции
  - Если задания ещё не было — только сохраняет отметку отмены
  - Дубль завершённой отмены — успешный ответ без повторного действия

</details>

## 1. Диаграмма последовательности

«Сервис шага» — Pharmacy, Payment или Courier.
«Выполнить шаг» и «Отменить шаг» обозначают соответствующие операции из раздела 0.

### 1.1. Успешное оформление

![Успешное оформление](img/sequence-success.svg)

<details>
<summary>Пример: резервирование товара</summary>

![Успешное резервирование товара](img/sequence-example-success.svg)

</details>

### 1.2. Ожидаемый отказ

![Ожидаемый отказ шага](img/sequence-business-rejection.svg)

<details>
<summary>Пример: адрес больше недоступен для доставки</summary>

![Отказ создания задания на доставку](img/sequence-example-business-rejection.svg)

</details>

### 1.3. Недоступность сервиса и повтор

![Недоступность сервиса и повтор шага](img/sequence-retry.svg)

<details>
<summary>Пример: повтор оплаты с тем же orderId</summary>

![Повтор оплаты с тем же ключом идемпотентности](img/sequence-example-retry.svg)

</details>

### 1.4. Истекло время ожидания

![Истекло время ожидания шага](img/sequence-timeout.svg)

<details>
<summary>Пример: истекло ожидание оплаты</summary>

![Истечение ожидания и позднее подтверждение оплаты](img/sequence-example-timeout.svg)

</details>

### 1.5. Исполнение компенсации

Обработчик внутренней очереди Order вызывает отмену синхронно по HTTP.
Задача остаётся открытой до подтверждённого исполнения; повторы планируются в той же очереди.

![Исполнение задачи компенсации](img/sequence-compensation.svg)

<details>
<summary>Пример: отмена платежа до списания</summary>

![Отмена платежа до выполнения исходной команды](img/sequence-example-compensation.svg)

</details>

<details>
<summary>Исходник PlantUML и генерация PNG/SVG</summary>

Исходники всех диаграмм: [sequence.puml](sequence.puml).

```bash
# Из корня репозитория; нужна команда plantuml.
format=svg # или png
plantuml -t"$format" -o img docs/distributed-operation/sequence.puml
```

</details>

## 2. Диаграмма состояний

![Диаграмма состояний заказа](img/state-machine.svg)

<details>
<summary>Расширенная диаграмма: статус / подстатус</summary>

![Статусы, подстатусы и переходы заказа](img/state-machine-detailed.svg)

</details>
