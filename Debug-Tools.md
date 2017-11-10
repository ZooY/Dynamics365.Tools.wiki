Набор компонентов для отладки Workflow.

* Workflow
  * [Throw Excaption](https://github.com/ZooY/Dynamics365.Tools/wiki/Debug-Tools#throw-excaption)
  * [Get Shared Variable](https://github.com/ZooY/Dynamics365.Tools/wiki/Debug-Tools#get-shared-variable)

# Workflow

## Throw Excaption

Вызов исключения.

**Входные параметры**

| Параметр | Тип | Описание |
|:-|:-:|:-|
| Message | string | Текст сообщения. |

**Выходные параметры**

Нет.

## Get Shared Variable

Получение значения общей переменной.

**Входные параметры**

| Параметр | Тип | Описание |
|:-|:-:|:-|
| Variable Name | string | Имя переменной. |

**Выходные параметры**

| Параметр | Тип | Описание |
|:-|:-:|:-|
| Value Type | string | Тип значения переменной. |
| Has Value | bool | Флаг наличия значения переменной. |
| String Value | string | Значение переменной в виде строки. |
| JSON String Value | string | Значение переменной в виде строки в формате JSON. |
| Boolean Value | bool | Значение переменной в виде булевого значения. |
| Date/Time Value | DateTime | Значение переменной в формате даты/времени. |
| Decimal Value | decimal | Значение переменной типа decimal. |
| Double Value | double | Значение переменной типа double. |
| Integer Value | int | Значение переменной типа int. |
| Money Value | Money | Значение переменной типа Money. |