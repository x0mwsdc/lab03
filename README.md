# Отчет по лабораторной работе lab03

## Выполнение работы

### Подготовка репозитория и перенос файлов
Был создан новый публичный репозиторий с названием lab03. Далее в терминале виртуальной машины была подготовлена рабочая директория, перенесены файлы исходного кода из предыдущей лабораторной работы и настроена связь с удаленным репозиторием:

* Инициализация нового локального Git-репозитория в каталоге lab03:
```bash
git init
```

* Переименование ветки по умолчанию в main:
```bash
git branch -m master main
```

* Копирование файлов исходного кода, заголовочных файлов, примеров и README из lab02:
```bash
cp -r ../lab02/sources .
cp -r ../lab02/include .
cp -r ../lab02/examples .
cp ../lab02/README.md .
```

* Связывание локального репозитория с удаленным репозиторием lab03 на GitHub:
```bash
git remote add origin [https://github.com/x0mwsdc/lab03.git](https://github.com/x0mwsdc/lab03.git)
```

### Настройка и запуск CMake
Для автоматизации процесса сборки проекта был создан конфигурационный файл CMakeLists.txt. В нем указана минимальная версия утилиты, стандарт языка C++, добавлены пути к заголовочным файлам, а также прописаны правила сборки статической библиотеки и исполняемых файлов:

* Создание и заполнение файла конфигурации CMakeLists.txt:
```bash
cat > CMakeLists.txt <<EOF
cmake_minimum_required(VERSION 3.10)
project(print_project)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories(include)

add_library(print sources/print.cpp)

add_executable(example1 examples/example1.cpp)
target_link_libraries(example1 print)

add_executable(example2 examples/example2.cpp)
target_link
