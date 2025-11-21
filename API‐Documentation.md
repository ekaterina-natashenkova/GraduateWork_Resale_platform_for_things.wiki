Проект подготовлен согласно архитектуре представленной в openapi.yaml-файлу доступном по ссылке  
```https://github.com/dmitry-bizin/front-react-avito/blob/v1.19/openapi.yaml```

**Документация API**  
После запуска приложения документация доступна по адресам:  
```Swagger UI: http://localhost:8080/swagger-ui.html```  
```OpenAPI: http://localhost:8080/v3/api-docs```

## Основные функции API
**Аутентификация:**
> • POST /login - вход  
> • POST /register - регистрация  

**Пользователи:**
> • GET /users/me - получить данные пользователя  
> • PATCH /users/me - обновить данные пользователя  
> • POST /users/set_password - смена пароля  
> • PATCH /users/me/image - обновить аватар

**Объявления:**
> • GET /ads - все объявления  
> • POST /ads - создать объявление  
> • GET /ads/me - все объявления текущего пользователя  
> • GET /ads/{id} - Получение информации об объявлении по ID  
> • PATCH /ads/{id} - обновить объявление по ID  
> • DELETE /ads/{id} - удалить объявление по ID  
> • PATCH /ads/{id}/image - обновить изображение объявления по ID

**Комментарии:**
> • GET /ads/{id}/comments - комментарии к объявлению  
> • POST /ads/{id}/comments - добавить комментарий  
> • PATCH /ads/{adId}/comments/{commentId} - обновить комментарий  
> • DELETE /ads/{adId}/comments/{commentId} - удалить комментарий

**Изображения:**
> • GET /images/ads/{adId}/image - получение изображения объявления  
> • GET /images/users/{userId}/avatar - получение аватара пользователя
