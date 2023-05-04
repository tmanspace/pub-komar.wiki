## Модели пользователей - User

Пользователи берутся из стандартной модели `django.models.User` - базовый юзер, дополнять и видоизменять его необходимо из этого класса.

## Резервация столов - BookTable

* time - `models.TimeField`;
* date - `models.DateField`;

## Вакансии - Vacancy

* title - `models.CharField`;
* description - `models.TextField`;
* img - `models.ImageField`.

## Позиция меню - MenuItem

* title - `models.CharField`;
* description - `models.TextField`;
* price - `models.NumberField`;
* category - `models.ForeignKey(MenuCategory)`

## Категория меню - MenuCategory

* title - `models.CharField`;


