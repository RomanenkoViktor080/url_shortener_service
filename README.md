# Url shortener service

Сервис для сокращения ссылок

Стек:

- Язык / платформа: `Java` + `Spring Boot 3.5.4`
- БД: `PostgreSQL`, `hibernate`, `JPA` + `JDBC`, миграции - `Liquibase`;
- Кеширование: Redis
- Утилиты: `MapStruct`, `Lombok`
- API: `REST`, `OpenAPI/Swagger`

# Подробнее о поиске:

* Пользователь делает запрос на HTTP GET `/api/v1/url`
* Контролер [UrlController.java](src/main/java/faang/school/urlshortenerservice/controller/url/UrlController.java), там
  вызывается метод `createShortUrl(dto)` в
  сервисе [UrlServiceImpl.java](src/main/java/faang/school/urlshortenerservice/service/UrlServiceImpl.java)
  где создается короткая ссылка:
    - Из локального кеша берется заготовленный код (hash), который используется для ассоциации ссылки пользователя и
      сохраняется в бд и redis
    - Пользователю возвращается короткая ссылка
* Пользователь делает запрос на HTTP GET `/api/v1/{hash}`, вызывается метод `getOriginalUrl(hash)` в котором из redis
  получаем оригинальную ссылку, если ее нет, то ищем в бд по проиндексированному полю hash
* [CleanerScheduler.java](src/main/java/faang/school/urlshortenerservice/scheduler/CleanerScheduler.java) - очистка
  устаревших коротких ссылок.
    - Запускается по cron расписанию. Удаляет устаревшие (x дней с создания, задается в property) короткие ссылки из бд
      и redis, после чего добавляет их hash в HashRepository, для дальнейшего переиспользования
* [HashCacheImpl.java](src/main/java/faang/school/urlshortenerservice/cache/HashCacheImpl.java) - локальный кеш хеша.
    - При старте приложение прогревает кеш - атомарно получает хеши из таблицы заготовленных хешей (для оптимизации) и
      удаляет их. После сохраняет их в BlockingQueue очереди
    - `getHash()` - проверяет ниже ли количество локального кеша хешей установленного лимита, если да, то проверяет не
      запущен ли процесс генерации новых хешей, если нет - запускает генерацию новых в отдельном потоке
* [HashRepository.java](src/main/java/faang/school/urlshortenerservice/repository/HashRepository.java):
    - Метод `getUniqueNumbers()` - для атомарного получения уникальных значений, которые потом преобразуются в хеши
    - Метод `getHashBatch()` - для атомарного получения хешейй и их удаления из таблицы, которые потом используются в
      коротких ссылках
* [UrlRepository.java](src/main/java/faang/school/urlshortenerservice/repository/UrlRepository.java):
    - `deleteUrlBeforeCreatedAt()` - Атомарное получение устаревших ссылок и их удаление. Используется для удаления
      записей и сохранение хешей для их последующего переиспользования
* [Base62Encoder.java](src/main/java/faang/school/urlshortenerservice/common/encoder/Base62Encoder.java) - используется
  для кодирования числа в 62 систему исчесления
* [UrlCacheImpl.java](src/main/java/faang/school/urlshortenerservice/cache/UrlCacheImpl.java) - для кеширования записи
  об оригинальной и короткой ссылки. При поиске короткой ссылке ищет в redis, если записи нет, то в бд и кеширует
* `src/test/java/faang/school/urlshortenerservice` - тесты