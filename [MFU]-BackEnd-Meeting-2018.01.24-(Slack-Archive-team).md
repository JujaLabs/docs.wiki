
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/ZoYba_ZOqhg/0.jpg)](https://youtu.be/u27d7fIj1HE)


1. Рассмотрели задачи импорта необработанных данных (channels и messages) из slack.
Пришли к выводу, что на данный момент храним только последнее необработанное состояние списка каналов.
Согласовали шаблоны документов в mongoDB. 
2. Обсудили парсинг необработанных данных (channels и messages). 
Согласовали шаблоны документов в mongoDB.
3. Сформировали (пересмотрели) следующие tasks:
- Получение от slack последней необработанной копии списка каналов (https://github.com/JujaLabs/juja-platform/issues/78)
- Парсинг channels (https://github.com/JujaLabs/juja-platform/issues/34)
- Получение от slack необработанных messages(https://github.com/JujaLabs/juja-platform/issues/32)
- Парсинг messages (https://github.com/JujaLabs/juja-platform/issues/33)
- Задача (https://github.com/JujaLabs/juja-platform/issues/72) - описывает то же, что и задачи получения raw messages из slack и их парсинга. Проанализировать, возможно внести изменения в вышеуказанные задачи и удалить текущую задачу. Она дубль.
