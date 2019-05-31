## СОЗДАНИЕ АККАУНТА POST /create_acc
### ПАРАМЕТРЫ:
**nickname** - имя аккаунта

**email** - без комментариев

**login** - аналогично

**pwd** - пароль

### ВОЗМОЖНЫЕ ОТВЕТЫ:
**{ status: false, message: "name is taken" }** - такой nickname уже существует в БД 

**{ status: false, message: "login is taken" }** - такой login уже существует в БД 

**{ status: false, message: "email is taken" }** - такой email уже существует в БД 

**{ status: true, message: "acc was created" }** - аккаунт успешно создан

### КОММЕНТАРИИ:
1. Проверки на сервере обеспечивают уникальность nickname, login и email


## ВХОД POST /entrance
### ПАРАМЕТРЫ:
**login_or_email** - может содержать логин или mail в зависимости от входных данных

**pwd** - пароль

### ВОЗМОЖНЫЕ ОТВЕТЫ:
**{ status: true, message: "entrance is confirm" }** - Пара логин-пароль верна

**{ status: false, message: "login or password is incorrect" }** - Пара логин-пароль не верна

### КОММЕНТАРИИ:
1. Система отличает логин от майла по наличию знака "@" в строке

## СОЗДАНИЕ ПЕРСОНАЖА
## POST /create_char_fast
### ПАРАМЕТРЫ:
_См. описание схемы персонажа_

### ВОЗМОЖНЫЕ ОТВЕТЫ:
**{ status: true, message: "char was created" }** - Персонаж создан успешно

### КОММЕНТАРИИ:
1. В данный момент не происходит проверка на полноту и достаточность параметров.
Сохраним всё, что отправят, если запрос подходит под схему.

