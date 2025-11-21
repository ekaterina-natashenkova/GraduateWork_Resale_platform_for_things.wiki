Установка, запуск, требования

### Предварительные требования
- Java 17+
- PostgreSQL 14+
- Maven 3.6+
- Docker (для фронтенда)

### Запуск проекта
```bash
# Сборка проекта
mvn clean package 
(Maven -> Ads application -> Lifecycle -> clean -> package)

# Запуск приложения
java -jar target/ads-0.0.1-SNAPSHOT.jar
```
### Документация API
После запуска приложения документация доступна по адресам:  
>  Swagger UI: http://localhost:8080/swagger-ui.html  
>  OpenAPI: http://localhost:8080/v3/api-docs

### Доступ к приложению
>  **Frontend:** http://localhost:3000/

>  **Backend API:** http://localhost:8080/

>  **Swagger UI:** http://localhost:8080/swagger-ui.html

>  **Database:** localhost:5432