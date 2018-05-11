Отправлять пакеты нужно на функцию **onMessage** с указанием модуля и конечной функции. Пример пакета, который необходим для авторизации: {module: "authorization", act: "login", param: {login: "Test", password: "Test"}} - то есть в модуле **authorization** нужно выполнить функцию **login** и передать в нее параметры **login** и **password**.

***

### Навигация по Wiki

***

[Авторизация](https://github.com/Zombrine/DungeonCard/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)