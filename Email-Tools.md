Набор компонентов для работы с сообщениями электронной почты.

* Plug-ins
  * [Send E-mail Pre-Processing](https://github.com/ZooY/Dynamics365.Tools/wiki/Email-Tools#send-e-mail-pre-processing)

# Plug-ins

## Send E-mail Pre-Processing

Предварительная обработка события отправки электронного письма с помощью действий.

Подключаемый модуль позволяет выполнить алгоритмы обработки, описанные в действиях (Action), перед отправкой письма.

Действия (Action) должны иметь выходной параметр типа `Boolean` с именем `IssueSend`. Параметр определяет, будет ли письмо отправлено штатными средствами после обработки или только помечено как отправленное: `true` — письмо отправляется, `false` — письмо только помечается как отправленное. Окончательное значение параметра `IssueSend` определяется последним выполненным действием.

Настройка подключаемого модуля:
```
Step
Message:    	        Send
Primary Entity:         email
Stage:                  Pre-operation
Unsecure Confuguration: [
                            "actionName1",
                            "actionName2",                        
                            ...
                            "actionNameN"
                        ]
```
**actionName1..actionNameN** Системные имена действий (Action).