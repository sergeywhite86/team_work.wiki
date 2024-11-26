# Wiki проекта Recommendation Service

## Краткое описание
Сервис рекомендаций банковских продуктов для клиентов банка.

Работает по переданной БД с клиентами и историей транзакций. При соответствии определённому набору заранее установленных правил, клиенту банка могут быть доступны ни одной, одна или больше рекомендаций.

Поддерживается добавление новых и удаление старых правил для получения рекомендаций.

Также получение персональных рекомендаций доступно через Telegram-бот с помощью команды:
```/recommend <username>```.

## Стек технологий
* Java 21
* Spring Boot 3.3.5
* H2 Database
* PostgreSQL
* Liquibase
* Lombok
* OpenAPI Swagger
* JUnit
* Mockito

## Команда разработки
* [Сергей Белый](https://github.com/sergeywhite86)
* [Мирсаитов Камиль](https://github.com/3dSpace116)
* [Александр Горохов](https://github.com/agorohovcom)

## Другие важные документы
* [User story](https://github.com/sergeywhite86/team_work/wiki/User-story)
* [Диаграмма компонентов](https://github.com/sergeywhite86/team_work/wiki/%D0%94%D0%B8%D0%B0%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0-%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D0%BE%D0%B2)
* [Диаграмма поведения](https://github.com/sergeywhite86/team_work/wiki/%D0%94%D0%B8%D0%B0%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F)
* [REST API](https://github.com/sergeywhite86/team_work/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82-REST-API)
* [Таблица трейсинга требований](https://github.com/sergeywhite86/team_work/wiki/%D0%A2%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D0%B0-%D1%82%D1%80%D0%B5%D0%B9%D1%81%D0%B8%D0%BD%D0%B3%D0%B0-%D1%82%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9)
* [Требования по развертыванию](https://github.com/sergeywhite86/team_work/wiki/%D0%A2%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BF%D0%BE-%D1%80%D0%B0%D0%B7%D0%B2%D1%91%D1%80%D1%82%D1%8B%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E)