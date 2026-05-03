# Command Line Argument Parser

Библиотека на C++ для парсинга аргументов командной строки.

Проект реализует небольшой `argparser`, который позволяет описывать ожидаемые аргументы программы, разбирать `argc/argv`, получать значения флагов, позиционных и именованных параметров, а также валидировать входные данные.

Реализация выполнена в учебных низкоуровневых ограничениях: без классов, шаблонов, стандартных контейнеров и `std::string` внутри библиотеки. Основной акцент сделан на ручной работе с C-style строками, динамической памятью, указателями и массивами структур.

## Возможности

- создание парсера аргументов командной строки;
- поддержка коротких и длинных имён аргументов;
- поддержка позиционных аргументов;
- поддержка именованных аргументов;
- поддержка флагов;
- поддержка аргументов типов `int`, `float` и `char[]`;
- поддержка обязательных и необязательных аргументов;
- поддержка повторяющихся значений;
- получение количества повторяющихся значений;
- получение значения по индексу;
- поддержка пользовательских функций валидации;
- поддержка синтаксиса с пробелом: `--name value`;
- поддержка синтаксиса через `=`: `--name=value`;
- вывод справки по аргументам;
- автоматические тесты на GoogleTest.

## Стек

- C++23;
- CMake;
- GoogleTest;
- стандартная библиотека C++;
- C-style строки;
- динамическая память;
- указатели;
- структуры;
- перегрузка функций.

## Структура проекта

```txt
.
├── bin
│   ├── CMakeLists.txt
│   └── main.cpp
├── lib
│   ├── CMakeLists.txt
│   ├── argparser.cpp
│   └── argparser.h
├── tests
│   ├── CMakeLists.txt
│   └── argparser_tests.cpp
├── CMakeLists.txt
├── README.md
└── .gitignore
```

Основные файлы:

| Файл | Описание |
|---|---|
| `lib/argparser.h` | публичный интерфейс библиотеки |
| `lib/argparser.cpp` | реализация парсера |
| `bin/main.cpp` | пример использования библиотеки |
| `tests/argparser_tests.cpp` | автоматические тесты |
| `CMakeLists.txt` | основная конфигурация сборки |

## Сборка

Создать директорию сборки:

```bash
cmake -S . -B build
```

Собрать проект:

```bash
cmake --build build
```

После сборки будут доступны:

```txt
build/bin/labwork3
build/tests/argparser_tests
```

## Запуск примера

В директории `bin` находится пример консольного приложения, которое умеет складывать или умножать переданные числа.

Сборка и запуск:

```bash
cmake --build build --target labwork3
./build/bin/labwork3 --sum 2 4 6
```

Пример вывода:

```txt
Result: 12
```

Запуск умножения:

```bash
./build/bin/labwork3 --mult 2 4 6
```

Пример вывода:

```txt
Result: 48
```

В примере также используется валидация: принимаются только чётные числа.

## Тестирование

Проект содержит автоматические тесты на GoogleTest.

Запуск тестов:

```bash
cmake --build build --target argparser_tests
./build/tests/argparser_tests
```

Также можно использовать `ctest`:

```bash
ctest --test-dir build --output-on-failure
```

Тесты проверяют:

- пустой парсер;
- флаги;
- короткие и длинные имена аргументов;
- позиционные аргументы;
- именованные аргументы;
- синтаксис `--name value`;
- синтаксис `--name=value`;
- повторяющиеся аргументы;
- обязательные и необязательные значения;
- аргументы типов `int`, `float` и `char[]`;
- пользовательские функции валидации;
- получение повторяющихся значений по индексу;
- работу с вложенными пользовательскими структурами;
- корректную обработку некорректных входных данных.

## Быстрый пример использования

```cpp
#include <iostream>
#include <lib/argparser.h>

int main(int argc, char** argv) {
    bool verbose = false;
    int port = 0;
    char host[nargparse::kMaxArgLen] = {};

    nargparse::ArgumentParser parser = nargparse::CreateParser("server");

    nargparse::AddFlag(parser, "-v", "--verbose", &verbose, "verbose output");
    nargparse::AddArgument(parser, "-p", "--port", &port, "port");
    nargparse::AddArgument(parser, nullptr, "--host", &host, "host");

    if (!nargparse::Parse(parser, argc, (const char**)argv)) {
        nargparse::PrintHelp(parser);
        nargparse::FreeParser(parser);
        return 1;
    }

    std::cout << "host: " << host << std::endl;
    std::cout << "port: " << port << std::endl;
    std::cout << "verbose: " << verbose << std::endl;

    nargparse::FreeParser(parser);
    return 0;
}
```

Пример запуска:

```bash
./server --host localhost --port 8080 -v
```

## Основной интерфейс

Весь интерфейс библиотеки находится в namespace `nargparse`.

### Создание парсера

```cpp
nargparse::ArgumentParser parser = nargparse::CreateParser("program_name");
```

Можно указать максимальную длину строкового аргумента:

```cpp
nargparse::ArgumentParser parser = nargparse::CreateParser("program_name", 128);
```

### Освобождение ресурсов

```cpp
nargparse::FreeParser(parser);
```

Парсер использует динамическую память, поэтому после завершения работы нужно вызвать `FreeParser`.

## Флаги

Флаг — это аргумент без значения. Если он встретился в командной строке, связанная переменная становится `true`.

```cpp
bool verbose = false;

nargparse::AddFlag(
    parser,
    "-v",
    "--verbose",
    &verbose,
    "enable verbose output"
);
```

Пример запуска:

```bash
./program -v
```

или:

```bash
./program --verbose
```

Также можно задать значение по умолчанию:

```cpp
bool debug = false;

nargparse::AddFlag(
    parser,
    "-d",
    "--debug",
    &debug,
    "debug mode",
    true
);
```

## Позиционные аргументы

Позиционный аргумент не имеет короткого или длинного имени. Он определяется по порядку появления в командной строке.

```cpp
int number = 0;

nargparse::AddArgument(parser, &number, "number");
```

Пример запуска:

```bash
./program 42
```

После парсинга:

```cpp
number == 42
```

## Именованные аргументы

Именованный аргумент может иметь короткое и длинное имя.

```cpp
int port = 0;

nargparse::AddArgument(
    parser,
    "-p",
    "--port",
    &port,
    "port"
);
```

Поддерживаются оба варианта запуска:

```bash
./program -p 8080
```

```bash
./program --port 8080
```

Также поддерживается форма через `=`:

```bash
./program --port=8080
```

## Строковые аргументы

Строковые аргументы хранятся в заранее выделенном массиве `char`.

```cpp
char name[nargparse::kMaxArgLen] = {};

nargparse::AddArgument(
    parser,
    "-n",
    "--name",
    &name,
    "name"
);
```

Пример запуска:

```bash
./program --name test_app
```

Строка будет записана в массив `name`.

## Вещественные аргументы

```cpp
float ratio = 0.0f;

nargparse::AddArgument(
    parser,
    "-r",
    "--ratio",
    &ratio,
    "ratio"
);
```

Пример запуска:

```bash
./program --ratio 0.75
```

## Повторяющиеся аргументы

Библиотека поддерживает аргументы, которые могут встречаться несколько раз.

```cpp
int first_value = 0;

nargparse::AddArgument(
    parser,
    "-n",
    "--number",
    &first_value,
    "numbers",
    nargparse::kNargsZeroOrMore
);
```

Пример запуска:

```bash
./program -n 10 -n 20 -n 30
```

Первое значение записывается в переменную `first_value`:

```cpp
first_value == 10
```

Количество значений можно получить так:

```cpp
int count = nargparse::GetRepeatedCount(parser, "numbers");
```

Получение значения по индексу:

```cpp
int value = 0;
nargparse::GetRepeated(parser, "numbers", 1, &value);
```

После этого:

```cpp
value == 20
```

## Режимы количества аргументов

Для аргументов поддерживаются режимы:

| Режим | Значение |
|---|---|
| `kNargsRequired` | значение обязательно, допускается одно значение |
| `kNargsOptional` | значение необязательно |
| `kNargsZeroOrMore` | ноль или больше значений |
| `kNargsOneOrMore` | одно или больше значений |

Пример обязательного аргумента:

```cpp
int value = 0;
nargparse::AddArgument(parser, &value, "value", nargparse::kNargsRequired);
```

Пример повторяющегося аргумента:

```cpp
int first_value = 0;
nargparse::AddArgument(parser, &first_value, "values", nargparse::kNargsOneOrMore);
```

## Пользовательская валидация

Для аргументов можно передавать функцию проверки.

Пример проверки для `int`:

```cpp
bool IsPositive(const int& value) {
    return value > 0;
}

int port = 0;

nargparse::AddArgument(
    parser,
    "-p",
    "--port",
    &port,
    "port",
    nargparse::kNargsOptional,
    IsPositive,
    "must be positive"
);
```

Пример проверки для `float`:

```cpp
bool IsNormalized(const float& value) {
    return value >= 0.0f && value <= 1.0f;
}
```

Пример проверки для строки:

```cpp
bool IsNotEmpty(const char* const& value) {
    return std::strlen(value) != 0;
}
```

Если функция валидации возвращает `false`, парсинг завершается неуспешно.

## Help

Можно добавить стандартный флаг помощи:

```cpp
nargparse::AddHelp(parser);
```

Также можно вывести описание парсера вручную:

```cpp
nargparse::PrintHelp(parser);
```

Обычно это используется при ошибке парсинга:

```cpp
if (!nargparse::Parse(parser, argc, (const char**)argv)) {
    nargparse::PrintHelp(parser);
    nargparse::FreeParser(parser);
    return 1;
}
```

## Обработка ошибок

Функция `Parse` возвращает `true`, если аргументы успешно разобраны.

```cpp
bool ok = nargparse::Parse(parser, argc, argv);
```

Если входные данные некорректны, возвращается `false`.

Ошибкой считаются, например:

- неизвестный аргумент;
- отсутствие обязательного аргумента;
- неправильный тип значения;
- повтор одиночного аргумента;
- слишком длинная строка;
- значение, не прошедшее пользовательскую валидацию.

## Особенности реализации

Библиотека построена вокруг структуры `ArgumentParser`, которая хранит динамический массив описаний аргументов.

Основные элементы реализации:

- `ArgumentParser` — структура парсера;
- `Argument` — описание одного аргумента;
- `AddFlag` — добавление флага;
- `AddArgument` — добавление аргумента;
- `Parse` — разбор `argc/argv`;
- `MatchValue` — сопоставление аргумента и значения;
- `AddRepeatedValue` — сохранение повторяющихся значений;
- `GetRepeatedCount` — получение количества значений;
- `GetRepeated` — получение значения по индексу;
- `PrintHelp` — вывод информации о парсере;
- `FreeParser` — освобождение динамической памяти.

Массив аргументов расширяется вручную: при нехватке места создаётся новый массив большего размера, старые элементы копируются, после чего старая память освобождается.

Повторяющиеся значения также хранятся в динамическом массиве указателей. Для каждого значения выделяется память в зависимости от типа аргумента.

## Ограничения

Внутри библиотеки намеренно не используются:

- классы;
- шаблоны;
- `std::string`;
- `std::vector`;
- другие стандартные контейнеры.

Строки представлены как C-style строки, а все данные хранятся через указатели, структуры и динамические массивы.

## Пример с конфигурационной структурой

Библиотеку можно использовать для заполнения пользовательских структур.

```cpp
struct ServerConfig {
    char host[nargparse::kMaxArgLen];
    int port;
    bool verbose;
    float timeout;
};

ServerConfig config = {};

nargparse::AddArgument(parser, nullptr, "--host", &config.host, "server host");
nargparse::AddArgument(parser, "-p", "--port", &config.port, "server port");
nargparse::AddFlag(parser, "-v", "--verbose", &config.verbose, "verbose output");
nargparse::AddArgument(parser, "-t", "--timeout", &config.timeout, "timeout");
```

Пример запуска:

```bash
./program --host localhost -p 8080 -v -t 30.5
```

После парсинга поля структуры будут заполнены соответствующими значениями.

## Цель проекта

Цель проекта — реализовать собственную библиотеку для парсинга аргументов командной строки без использования готовых парсеров и высокоуровневых возможностей C++.

В ходе реализации были отработаны:

- работа с `argc` и `argv`;
- ручная обработка C-style строк;
- динамическое выделение и освобождение памяти;
- массивы структур;
- указатели на данные разных типов;
- union для хранения функций валидации;
- перегрузка функций;
- namespace;
- сборка библиотеки через CMake;
- написание автоматических тестов.