[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/QfJnsFB6AOM/0.jpg)](https://drive.google.com/file/d/0B2nTTfNlliX8d2VMc1RkQWJiTTg/view)

### Организационные моменты
* Главная задача SlackBot:
  * прослойка между Slack и нашими сервисами
  * преобразовать @slackname в uuid
* Используем в работе SlackAPI; юзаем только формат /commands
* При обработке запроса проверяем token и используем только 2 поля: user-name, text
* Пример работы на основе команды /thanks геймификации
* Сущность SlackParsedCommand
* Берем в работу первые 3 таски:
* * реализовать RestUserRepository - Дима Рой
* * реализовать SlackNameHandlerService - Дима Solykk
* * реализовать SlackParsedCommand - Константин
* Взять на заметку!-  есть момент - Slack ожидает ответ от нашего сервиса в течение 3 секунд, после этого обрывает коннект. Пока есть предложенное решение - двойной ответ.
