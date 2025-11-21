# Resale platform for things

**Добро пожаловать в Wiki проекта Resale_platform_for_things (GraduateWork)**   
Перед вами дипломный проект, представляющий собой полнофункциональный бэкенд для сервиса объявлений о продаже вещей. Проект реализует backend-часть сайта на Java с использованием современных Spring технологий, обеспечивающую работу frontend-приложения.  
Целью данного проекта является создание масштабируемого и безопасного backend-решения для платформы по продаже различных товаров, с полным циклом управления объявлениями и комментариями пользователей.

### Возможности, предоставляемые сервисом:  

**1. Безопасность и авторизация**
>  - Регистрация и аутентификация пользователей  

**2. Управление профилем**
>  - Редактирование личных данных  
>  - Смена аватара пользователя  
>  - Управление своими объявлениями и комментариями  

**3. Административные функции**  
>  - Полный контроль над всеми объявлениями и комментариями (создание, редактирование, удаление)  
>  - Модерация пользовательского контента  
>  - Система ролей и прав доступа: пользователь (`USER`) и администратор (`ADMIN`)  

**4. Управление объявлениями**  
>  - Создание, редактирование, удаление собственных объявлений  
>  - Загрузка изображений к объявлениям  
>  - Просмотр каталога объявлений  
>  - Поиск по названию и описанию товаров  

**5. Система комментариев**  
>  - Добавление комментариев к объявлениям  
>  - Редактирование и удаление собственных комментариев  

### Архитектура проекта
Проект следует принципам **чистой архитектуры** и **SOLID**:
- **Слоистая архитектура** (Controller → Service → Repository)
- **Разделение ответственности** между компонентами
- **DTO-паттерн** для передачи данных между слоями
- **JPA/Hibernate** для работы с базой данных

### Этапы разработки backend
1. **Этап I**: Написание DTO и контроллеров на основе OpenAPI спецификации
2. **Этап II**: Написание сущностей, репозиториев и мапперов
3. **Этап III**: Написание сервисов, реализация бизнес-логики и интеграция безопасности
4. **Этап IV**: Работа с изображениями и финальное тестирование

### Технологии используемые в разработке проекта
|       Компонент       |     Технология    |
|-----------------------|-------------------|
| **Backend Framework** | Spring Boot 3.5.7 |
| **Security**          | Spring Security 6 |
| **Database**          | PostgreSQL        |
| **Build Tool**        | Maven             |
| **Java Version**      | JDK 17            |
| **Testing**           | JUnit 5, Mockito  |
| **API Documentation** | Swagger/OpenAPI 3 |
| **Containerization**  | Docker            |
| **API Testing**       | Postman           |

***
## Быстрые ссылки
- [README.md](https://github.com/ekaterina-natashenkova/GraduateWork_Resale_platform_for_things#) - основная документация
- [Project Board](https://github.com/users/ekaterina-natashenkova/projects/4/views/1) - доска задач и бэклог
- [User Stories](https://github.com/ekaterina-natashenkova/GraduateWork_Resale_platform_for_things/issues?q=is%3Aissue%20state%3Aclosed) - все пользовательские истории

## Документация
- [Project Structure](https://github.com/ekaterina-natashenkova/GraduateWork_Resale_platform_for_things/wiki/Project%E2%80%90Structure) - структура проекта
- [Getting Started](https://github.com/ekaterina-natashenkova/GraduateWork_Resale_platform_for_things/wiki/Getting%E2%80%90Started) - установка и запуск
- [Architecture Diagrams](https://github.com/ekaterina-natashenkova/GraduateWork_Resale_platform_for_things/wiki/Architecture%E2%80%90Diagrams) - диаграммы системы
- [API Documentation](https://github.com/ekaterina-natashenkova/GraduateWork_Resale_platform_for_things/wiki/API%E2%80%90Documentation) - документация API

***
**Автор**
Наташенкова Екатерина (ekaterina-natashenkova)

***
**Последнее обновление:** ноябрь 2025