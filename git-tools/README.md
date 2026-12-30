# Домашнее задание «Инструменты Git»

**Субботин Станислав**

[Условие задания](https://github.com/netology-code/sysadm-homeworks/blob/devsys10/02-git-04-tools/README.md) · [Исходный репозиторий Terraform](https://github.com/hashicorp/terraform)

Для выполнения использована полная история Git официального репозитория Terraform (не shallow clone):
`git clone --no-checkout https://github.com/hashicorp/terraform.git`. Команды выполнялись над историей Git; рабочие файлы исходного проекта не изменялись. Проверенная вершина основной ветки: `ff79b3b490ca06ec4acc0003212f46a0e89c9008`.

## 1. Полные хеш и комментарий коммита aefea

**Ответ:** [`aefead2207ef7e2aa5dc81a34aedf0cad4c32545`](https://github.com/hashicorp/terraform/commit/aefead2207ef7e2aa5dc81a34aedf0cad4c32545).

Комментарий:

```text
Update CHANGELOG.md
```

Команда `git rev-parse --disambiguate=aefea` находит объекты по префиксу; через `git cat-file -t` проверен тип commit, затем `git show -s` выведены полный хеш и сообщение.

```bash
git rev-parse --disambiguate=aefea
git show -s --format="%H%n%B" aefead2207ef7e2aa5dc81a34aedf0cad4c32545
```


## 2. Тег для коммита 85024d3

**Ответ:** `v0.12.23`.

Полный хеш: [`85024d3100126de36331c6982bfaac02cdab9e76`](https://github.com/hashicorp/terraform/commit/85024d3100126de36331c6982bfaac02cdab9e76). Команда `git tag --points-at` ищет теги, которые указывают непосредственно на коммит, а не любой ближайший тег.

```bash
git tag --points-at 85024d3100126de36331c6982bfaac02cdab9e76
```


## 3. Родители коммита b8d720

У коммита [`b8d720f8340221f2146e4e4870bf2ee0bc48f2d5`](https://github.com/hashicorp/terraform/commit/b8d720f8340221f2146e4e4870bf2ee0bc48f2d5) **два родителя**:

1. [`56cd7859e05c36c06b56d013b55a252d0bb7e158`](https://github.com/hashicorp/terraform/commit/56cd7859e05c36c06b56d013b55a252d0bb7e158)
2. [`9ea88f22fc6269854151c571162c5bcf958bee2b`](https://github.com/hashicorp/terraform/commit/9ea88f22fc6269854151c571162c5bcf958bee2b)

`git rev-list --parents -n 1` выводит сначала хеш самого коммита, затем хеши его родителей; `%P` в `git show` независимо подтверждает список. Это merge-коммит.

```bash
git rev-list --parents -n 1 b8d720f8340221f2146e4e4870bf2ee0bc48f2d5
git show -s --format="%P" b8d720f8340221f2146e4e4870bf2ee0bc48f2d5
```


## 4. Коммиты между тегами v0.12.23 и v0.12.24

Найдено **10 коммитов**.

Диапазон `A..B` включает коммиты, достижимые из B, но не достижимые из A: тег v0.12.23 исключается, v0.12.24 включается. Использованы полный хеш `%H` и заголовок сообщения `%s`. Количество проверено отдельной командой.

```bash
git log --format="%H%x09%s" v0.12.23..v0.12.24
git rev-list --count v0.12.23..v0.12.24
```


| Полный хеш | Комментарий |
|---|---|
| [`33ff1c03bb960b332be3af2e333462dde88b279e`](https://github.com/hashicorp/terraform/commit/33ff1c03bb960b332be3af2e333462dde88b279e) | v0.12.24 |
| [`b14b74c4939dcab573326f4e3ee2a62e23e12f89`](https://github.com/hashicorp/terraform/commit/b14b74c4939dcab573326f4e3ee2a62e23e12f89) | [Website] vmc provider links |
| [`3f235065b9347a758efadc92295b540ee0a5e26e`](https://github.com/hashicorp/terraform/commit/3f235065b9347a758efadc92295b540ee0a5e26e) | Update CHANGELOG.md |
| [`6ae64e247b332925b872447e9ce869657281c2bf`](https://github.com/hashicorp/terraform/commit/6ae64e247b332925b872447e9ce869657281c2bf) | registry: Fix panic when server is unreachable |
| [`5c619ca1baf2e21a155fcdb4c264cc9e24a2a353`](https://github.com/hashicorp/terraform/commit/5c619ca1baf2e21a155fcdb4c264cc9e24a2a353) | website: Remove links to the getting started guide's old location |
| [`06275647e2b53d97d4f0a19a0fec11f6d69820b5`](https://github.com/hashicorp/terraform/commit/06275647e2b53d97d4f0a19a0fec11f6d69820b5) | Update CHANGELOG.md |
| [`d5f9411f5108260320064349b757f55c09bc4b80`](https://github.com/hashicorp/terraform/commit/d5f9411f5108260320064349b757f55c09bc4b80) | command: Fix bug when using terraform login on Windows |
| [`4b6d06cc5dcb78af637bbb19c198faff37a066ed`](https://github.com/hashicorp/terraform/commit/4b6d06cc5dcb78af637bbb19c198faff37a066ed) | Update CHANGELOG.md |
| [`dd01a35078f040ca984cdd349f18d0b67e486c35`](https://github.com/hashicorp/terraform/commit/dd01a35078f040ca984cdd349f18d0b67e486c35) | Update CHANGELOG.md |
| [`225466bc3e5f35baa5d07197bbc079345b77525e`](https://github.com/hashicorp/terraform/commit/225466bc3e5f35baa5d07197bbc079345b77525e) | Cleanup after v0.12.23 release |

## 5. Коммит создания функции providerSource

Коммит создания: [`8c928e83589d90a031f811fae52a81be7153e82f`](https://github.com/hashicorp/terraform/commit/8c928e83589d90a031f811fae52a81be7153e82f) — main: Consult local directories as potential mirrors of providers.

Определение найдено в файле `provider_source.go`, строка 19 в коммите создания. Для обнаружения исторического файла использован `git grep`, затем `git log -S` (поиск изменения числа вхождений точной строки определения). Проверено, что в коммите функция есть, а во всех его непосредственных родителях её определения нет.

```bash
git grep -n -E "^func[[:space:]]+providerSource[[:space:]]*\(" v0.14.0 -- "*.go"
git log --reverse --format="%H%x09%s" -S"func providerSource(" v0.14.0 -- "provider_source.go"
git show -s --format="%H%n%an <%ae>%n%s" 8c928e83589d90a031f811fae52a81be7153e82f
```


## 6. Все изменения функции globalPluginDirs

Файл исторического определения: `plugins.go`. Вначале найдено определение в теге `v0.12.24`. История конкретной функции (а не всех вызовов и не всего файла) получена с помощью `git log -L`.


```bash
git log --no-patch --format="%H%x09%s" -L :globalPluginDirs:plugins.go f0b00c45f70310f97c2255839d0342315070f635
```


| Полный хеш | Комментарий |
|---|---|
| [`78b12205587fe839f10d946ea3fdc06719decb05`](https://github.com/hashicorp/terraform/commit/78b12205587fe839f10d946ea3fdc06719decb05) | Remove config.go and update things using its aliases |
| [`52dbf94834cb970b510f2fba853a5b49ad9b1a46`](https://github.com/hashicorp/terraform/commit/52dbf94834cb970b510f2fba853a5b49ad9b1a46) | keep .terraform.d/plugins for discovery |
| [`41ab0aef7a0fe030e84018973a64135b11abcd70`](https://github.com/hashicorp/terraform/commit/41ab0aef7a0fe030e84018973a64135b11abcd70) | Add missing OS_ARCH dir to global plugin paths |
| [`66ebff90cdfaa6938f26f908c7ebad8d547fea17`](https://github.com/hashicorp/terraform/commit/66ebff90cdfaa6938f26f908c7ebad8d547fea17) | move some more plugin search path logic to command |
| [`8364383c359a6b738a436d1b7745ccdce178df47`](https://github.com/hashicorp/terraform/commit/8364383c359a6b738a436d1b7745ccdce178df47) | Push plugin discovery down into command package |

Отдельно учтён коммит, в котором прежнее определение исчезло из файла `plugins.go`: [`7c4aeac5f30aed09c5ef3198141b033eea9912be`](https://github.com/hashicorp/terraform/commit/7c4aeac5f30aed09c5ef3198141b033eea9912be) — stacks: load credentials from config file on startup (#35952). Он не входит в вывод `-L`, поскольку после него прежней функции в этом файле нет. Поэтому история строк построена от его первого родителя `f0b00c45f70310f97c2255839d0342315070f635`.

Итого: 5 коммитов истории строк функции; дополнительно один коммит исчезновения прежнего определения.

## 7. Автор функции synchronizedWriters

**Ответ: Martin Atkins.**

Коммит создания: [`5ac311e2a91e381e2f52234668b49ba670aa0fe5`](https://github.com/hashicorp/terraform/commit/5ac311e2a91e381e2f52234668b49ba670aa0fe5) — main: synchronize writes to VT100-faker on Windows.

Определение найдено в файле `synchronized_writers.go`, строка 15 в коммите создания. Для обнаружения исторического файла использован `git grep`, затем `git log -S` (поиск изменения числа вхождений точной строки определения). Проверено, что в коммите функция есть, а во всех его непосредственных родителях её определения нет.

```bash
git grep -n -E "^func[[:space:]]+synchronizedWriters[[:space:]]*\(" v0.12.24 -- "*.go"
git log --reverse --format="%H%x09%s" -S"func synchronizedWriters(" v0.12.24 -- "synchronized_writers.go"
git show -s --format="%H%n%an <%ae>%n%s" 5ac311e2a91e381e2f52234668b49ba670aa0fe5
```


## Материалы проверки

- [Фактический вывод всех команд Git](evidence/commands.txt)
- [Ответы в JSON с полными хешами](evidence/results.json)

### Скриншоты

Скриншоты HTML-представления фактически полученного вывода Git; это не имитация терминала. Полный необработанный по содержанию журнал доступен текстом.

![Результат выполнения команд: 1. Полный хеш и комментарий](evidence/01-git-output.png)

![Результат выполнения команд: 2. Тег, соответствующий коммиту](evidence/02-git-output.png)

![Результат выполнения команд: 3. Родители merge-коммита](evidence/03-git-output.png)

![Результат выполнения команд: 4. Коммиты между v0.12.23 и v0.12.24](evidence/04-git-output.png)

![Результат выполнения команд: 5. Создание функции providerSource](evidence/05-git-output.png)

![Результат выполнения команд: 6. История изменений функции globalPluginDirs](evidence/06-git-output.png)

![Результат выполнения команд: 7. Автор функции synchronizedWriters](evidence/07-git-output.png)
