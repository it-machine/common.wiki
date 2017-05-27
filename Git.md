# Контроль версий
=====================

Общие правила для работы с git в компании it-machine 

## Оглавление

1. Общие настройки 
2. Работа с ветками
3. Работа с commit
4. Дополнение 


### Общие настройки

Перед началом работы с системой контроля версий git, установите ваше имя и email, для верного отображения автора commit.

```
git config --global user.name "Your real first name and last name"
git config --global user.email "your_corporate_email@it-machine.ru"
```
Так же вы можете не использовать флаг `--global`, тогда эти настройки применятся к конкретному репозиторию, в которым вы находитесь. 

```
git config user.name "Your real first name and last name"
git config user.email "your_corporate_email@it-machine.ru"
```

### Работа с ветками

В своей работе мы используем Git-Flow

[Official Documentation](https://github.com/nvie/gitflow/wiki/Installation).
[Other](http://danielkummer.github.io/git-flow-cheatsheet/index.ru_RU.html).

Для установки Git-Flow в проекте выполните следующие команды 

```
cd path/to/project
git flow init
```

Для внесения изменений в ветку develop мы используем pull request. Проверку, и слияние pull request в ветку производит Teamlead.

### Работа с commit

* Название тематической ветки должно начинаться с номера задачи из JIRA, и содержать минимально краткое описание, в одно - два слова. (RD-127-Клавиатура)

## Структура комментария в commit: [раздел] Номер задачи: описание.

Раздел - это часть/модуль приложения, в котором вы производили изменения. Если вы вносили изменения в несколько модулей, то опишите тот, в котором было больше изменений. 

Номер задачи: Номер задачи из JIRA

Описание: Описание к commit должно быть сдержанно конструктивным. 
Плохие комментарии:

 1. Исправил баг
 2. Исправил ошибку
 3. fix bug

Хороший комментарий:

 1. Добавил новый дизайн клавиатуры
 2. Реализовал модель авторизации

*Пример:
`[Клавиатура] RD-127: Реализовал новый дизайн клавиатуры.`

### Дополнение 

For Mac and Windows Users it may be convenient to use [Source Tree git GUI-client](https://www.sourcetreeapp.com/). But git-flow's cli commands are fine too.


## Полезные ссылки

* [Git documentation](https://git-scm.com/)
* [Git Express Course](http://gitimmersion.com/lab_01.html)
* [Git-Flow Official Documentation](https://github.com/nvie/gitflow)
* [Atlassian's Git-Flow Manual](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* [Source Tree](https://www.sourcetreeapp.com/)