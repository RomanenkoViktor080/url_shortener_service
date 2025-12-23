# Url shortener service

A service for shortening URLs.

Stack:

* Language / platform: `Java` + `Spring Boot 3.5.4`
* Database: `PostgreSQL`, `Hibernate`, `JPA` + `JDBC`, migrations - `Liquibase`
* Caching: `Redis`
* Utilities: `MapStruct`, `Lombok`
* API: `REST`, `OpenAPI/Swagger`

# Detailed flow

* A user sends an HTTP GET request to `/api/v1/url`.
* The controller [UrlController.java](src/main/java/faang/school/urlshortenerservice/controller/url/UrlController.java) calls the method `createShortUrl(dto)` in the service [UrlServiceImpl.java](src/main/java/faang/school/urlshortenerservice/service/UrlServiceImpl.java), which creates the short URL:

    * A pre-generated code (hash) is taken from the local cache and used to associate the user’s URL; it is stored in the database and in Redis.
    * The short URL is returned to the user.
* A user sends an HTTP GET request to `/api/v1/{hash}`. The method `getOriginalUrl(hash)` is called; it obtains the original URL from Redis, and if it is not present there, it looks it up in the database by the indexed `hash` field.
* [CleanerScheduler.java](src/main/java/faang/school/urlshortenerservice/scheduler/CleanerScheduler.java) — cleanup of expired short URLs:

    * Runs on a cron schedule. Deletes expired short URLs (older than X days from creation, configured in properties) from the database and Redis, and then adds their hashes back to the `HashRepository` for later reuse.
* [HashCacheImpl.java](src/main/java/faang/school/urlshortenerservice/cache/HashCacheImpl.java) — local hash cache:

    * On application startup the cache is warmed: it atomically retrieves hashes from the prepared-hashes table (for optimization) and deletes them there. It then stores them in a `BlockingQueue`.
    * `getHash()` — checks whether the number of hashes in the local cache is below a configured threshold; if so, it checks whether a hash-generation process is already running, and if not — starts generation of new hashes in a separate thread.
* [HashRepository.java](src/main/java/faang/school/urlshortenerservice/repository/HashRepository.java):

    * Method `getUniqueNumbers()` — atomically obtains unique numeric values that are later converted to hashes.
    * Method `getHashBatch()` — atomically retrieves a batch of hashes and removes them from the table; these are then used for short URLs.
* [UrlRepository.java](src/main/java/faang/school/urlshortenerservice/repository/UrlRepository.java):

    * `deleteUrlBeforeCreatedAt()` — atomically obtains expired URLs and deletes them. Used to remove records and save their hashes for subsequent reuse.
* [Base62Encoder.java](src/main/java/faang/school/urlshortenerservice/common/encoder/Base62Encoder.java) — used to encode numbers into base-62.
* [UrlCacheImpl.java](src/main/java/faang/school/urlshortenerservice/cache/UrlCacheImpl.java) — caches mappings between original and short URLs. When resolving a short URL it first checks Redis; if not found, it queries the database and then caches the result.
* `src/test/java/faang/school/urlshortenerservice` — tests.
