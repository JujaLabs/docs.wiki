[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/F0v_eryWgPo/0.jpg)](https://www.youtube.com/watch?v=F0v_eryWgPo)

### Организационные моменты
* Главная задача SlackBot:
  * прослойка между Slack и нашими сервисами
  * преобразовать @slackname в uuid
* Используем в работе SlackAPI; юзаем только формат /commands
* При обработке запроса проверяем token и используем только 2 поля: user-name, text
* Пример работы на основе команды /thanks геймификации
* Сущность SlackParsedCommand
* Берем в работу первые 3 таски:
  * реализовать RestUserRepository - Дима Рой
  * реализовать SlackNameHandlerService - Дима Solykk
  * реализовать SlackParsedCommand - Константин
* Взять на заметку!-  есть момент - Slack ожидает ответ от нашего сервиса в течение 3 секунд, после этого обрывает коннект. Пока есть предложенное решение - двойной ответ.
