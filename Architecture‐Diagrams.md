***
## Архитектурные диаграммы (*High-level структура системы*)
***
### Диаграмма компонентов (Component Diagram)
- показывает архитектуру системы в виде компонентов. Показывает взаимодействие между фронтендом, контроллерами, сервисами, репозиториями и БД.
<img width="1242" height="641" alt="Component Diagram (Диаграмма компонентов)" src="https://github.com/user-attachments/assets/7f227249-c300-49c2-a052-928b18c868a9" />

***
### Диаграмма развертывания (Deployment Diagram)
- показывает физическое развертывание приложения - фронтенд в Docker, бэкенд на сервере с БД и файловым хранилищем.
<img width="434" height="580" alt="Deployment Diagram (Диаграмма развертывания)" src="https://github.com/user-attachments/assets/b3404fa5-0367-4e07-83ff-6bd52e7e1e3a" />

***
### Диаграмма взаимодействия слоев приложения
<img width="838" height="839" alt="Взаимодействие слоев приложения" src="https://github.com/user-attachments/assets/9fe2b1e0-b4b9-42d0-9d81-577f68d91be2" />


***
## Диаграммы базы данных (*Модель данных и хранение*)
***
### Диаграмма структура базы данных (ER Diagram)
<img width="1074" height="547" alt="ER-диаграмма - Диаграмма структура базы данных" src="https://github.com/user-attachments/assets/fd38548c-8a5e-4468-b9a0-dbe0b4fa795b" />

***
### Диаграмма классов (Class Diagram)
- показывает структуру данных в БД: User связан с Ad (один ко многим), Ad связан с Comment (один ко многим), Image может принадлежать User (аватар) или Ad (фото объявления).
<img width="503" height="718" alt="Class Diagram (Диаграмма классов - сущности)" src="https://github.com/user-attachments/assets/f72a07af-4452-41b7-aeb0-615656befd05" />

***
## Диаграммы взаимодействия (*Динамика процессов в системе*)
***
### Диаграмма последовательности - Регистрация пользователя (Sequence Diagram)
- показывает процесс регистрации пользователя на платформе - последовательность вызовов от пользователя до сохранения в БД.
<img width="1933" height="1217" alt="Sequence Diagram – Регистрация пользователя" src="https://github.com/user-attachments/assets/744d0c76-5f11-460f-a6cc-2f56284ec490" />

***
### Диаграмма последовательности - Создание объявления (Sequence Diagram)
- показывает процесс создания объявления на платформе - последовательность вызовов от пользователя до сохранения в БД. 
<img width="1459" height="778" alt="Sequence Diagram - Создание объявления" src="https://github.com/user-attachments/assets/00b6949f-5e59-430d-a4cd-e82d3fff1a3f" />


***
## Диаграммы функциональности (*Поведение и возможности системы*)
***
### Диаграмма вариантов использования (Use Case Diagram)
- показывает всех участников системы и их возможности. Администратор наследует все возможности пользователя плюс дополнительные права модерации.
<img width="449" height="1197" alt="Use Case Diagram (Диаграмма вариантов использования)" src="https://github.com/user-attachments/assets/df8cc3e3-84aa-44ae-ba28-dd3bc78673c9" />

***
### Процесс регистрации (Activity Diagram)
- показывает бизнес-процесс регистрации пользователя с проверками валидации и уникальности email.
<img width="812" height="527" alt="Activity Diagram - Процесс регистрации" src="https://github.com/user-attachments/assets/9bb72e88-4355-4449-9919-c0e6271b0bbe" />

***
### Жизненный цикл объявления (State Machine Diagram)
- показывает состояния объявления от создания до удаления.
<img width="402" height="637" alt="State Machine Diagram - Жизненный цикл объявления" src="https://github.com/user-attachments/assets/2063610c-a947-4481-9be1-cc737b15874a" />