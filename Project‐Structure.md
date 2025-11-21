## Обзор архитектуры проекта

**Проект построен с применением следующих принципов:**
- **Чистая архитектура** — это концепция, фокусирующаяся на создании системы, которая легко тестируема, поддерживаема и расширяема. Важным аспектом является независимость компонентов, что достигается путем строгого разделения бизнес-логики от деталей реализации, таких как пользовательский интерфейс и внешние интерфейсы (например, базы данных).  
- **Многослойная архитектура** — это подход к структуре приложений, в котором код разделяется на несколько слоев, каждый из которых отвечает за конкретные задачи (например, слой представления, бизнес-логики, доступа к данным и т. д.), что способствует изоляции слоев и упрощает управление зависимостями.  
- **Принципы SOLID** — это набор руководств для проектирования программных систем, которые помогают сделать код более понятным, гибким и легко модифицируемым. Эти принципы охватывают отдельные аспекты проектирования классов и интерфейсов, что также способствует хорошему разделению ответственности.

***
### Структура проекта 
```mermaid
flowchart TD
    A[GraduateWork_Resale_platform_for_things] --> B[src/]
    A --> C[pom.xml]
    
    B --> D[main/]
    B --> E[test/]
    
    D --> F[java/ru/skypro/homework/]
    D --> G[resources/]
    
    F --> H[controller/]
    F --> I[service/]
    F --> J[model/]
    F --> K[repository/]
    F --> L[mapper/]
    F --> M[security/]
    F --> N[config/]
    
    J --> O[dto/]
    J --> P[entity/]
    J --> Q[enums/]
    
    I --> R[impl/]
```
***
**Дерево папок**
<pre>
📦 <b>GraduateWork_Resale_platform_for_things</b>
├── 📁 <b>src/</b>
│   ├── 📁 <b>main/</b>
│   │   ├── 📁 <b>java/ru/skypro/homework/</b>
│   │   │   ├── 🎯 <b>controller/</b>     <i># REST endpoints</i>
│   │   │   ├── ⚙️ <b>service/</b>        <i># Business logic</i>
│   │   │   ├── 📊 <b>model/</b>          <i># Data models</i>
│   │   │   ├── 🗃️ <b>repository/</b>     <i># Data access</i>
│   │   │   ├── 🔄 <b>mapper/</b>         <i># DTO mapping</i>
│   │   │   ├── 🔐 <b>security/</b>       <i># Authentication</i>
│   │   │   └── ⚙️ <b>config/</b>         <i># Spring config</i>
│   │   └── 📁 <b>resources/</b>
│   └── 📁 <b>test/</b>
├── 📁 <b>docs/</b>
└── 📄 <b>pom.xml</b>
</pre>


***
## Ключевые зависимости

**Spring Boot Starter:**  
```spring-boot-starter-validation``` - валидации данных (Hibernate)  
```spring-boot-starter-web``` - REST API  
```spring-boot-starter-data-jpa``` - работа с БД  
```spring-boot-starter-security``` - безопасность  

**База данных:**  
```postgresql``` - драйвер PostgreSQL  
```liquibase-core``` - миграции  

**Тестирование:**  
```spring-boot-starter-test``` - юнит-/интеграционное тестирование Spring Boot приложений  
```spring-security-test``` - тестирование безопасности приложения  
```h2``` - тестовая БД  

**Вспомогательные:**  
```lombok``` - генерация кода  
```mapstruct``` - маппинг DTO  
```springdoc-openapi-ui``` - документация API  
```spring-dotenv``` - переменные окружения