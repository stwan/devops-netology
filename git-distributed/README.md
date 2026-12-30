# Домашнее задание «Работа с удалёнными репозиториями и тегами»

**Субботин Станислав**

## Задача 1. GitHub и GitLab

Подключён дополнительный remote `gitlab`. Ветка `main` отправлена в оба репозитория. Совпадение исходного HEAD проверено: `0f98af887978110343c8fa3f00bc3e4ab69a61b0`.
В качестве upstream для локальной ветки main восстановлен origin/main.

- [GitHub](https://github.com/stwan/devops-netology)
- [GitLab](https://gitlab.com/stwantod/devops-netology)
- [Фактический вывод команд Git](evidence/commands.txt)

Bitbucket — дополнительное задание, не выполнялось.

## Задача 2. Теги

Созданы легковесный `v0.0` и аннотированный `v0.1`, оба указывают на исходный HEAD main. Типы объектов и хеши проверены в двух репозиториях. Легковесный тег — ссылка непосредственно на коммит; аннотированный — отдельный Git-объект с автором, временем и сообщением.

- [GitHub tags](https://github.com/stwan/devops-netology/tags)
- [GitLab tags](https://gitlab.com/stwantod/devops-netology/-/tags)

## Задача 3. Ветка fix

Найден исторический коммит `Prepare to delete and move`: `3f6bf7682f91498ca5234dd46c890b6847fd31fa`.
От него создана ветка fix и отправлена на GitHub. После добавления строки в README создан коммит `4f756918a9e314b54ca70055ca54cb423d24ca21`.

[Граф ветвлений](https://github.com/stwan/devops-netology/network) · [Ветка fix](https://github.com/stwan/devops-netology/tree/fix)

## Задача 4. PyCharm

Пользователь подтвердил выполнение коммитов через интерфейс PyCharm. Проверены два отдельных коммита и изменения только в учебном файле:

- `5410e530b30cfe22f38eaba5cd716355f304b909` — IDE: add practice file
- `fb63efec643c32db5e926aadd2713e833f3b2e29` — IDE: update practice file

[Файл для практики](https://github.com/stwan/devops-netology/blob/fix/ide-practice.txt)

## Скриншоты

![GitHub: tags](evidence/03-github-tags.png)

![GitLab: tags](evidence/04-gitlab-tags.png)
