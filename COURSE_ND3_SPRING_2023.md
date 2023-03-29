# Репозиторий курса "Машинное обучение", группа НД3.

## Весенний семестр 2023 года.

### Конспекты лекций и семинаров:

1. Вводная лекция:
    * [Структура курса.](https://github.com/ugapanyuk/courses_current/blob/main/pres/tmo/tmo_intro.pdf) 
    * [Инструментальные средства анализа данных.](https://github.com/ugapanyuk/courses_current/wiki/IDE) 
    * [Средства и способы визуализации данных.](https://github.com/ugapanyuk/courses_current/wiki/VISUAL)
    * [Наборы данных.](https://github.com/ugapanyuk/courses_current/wiki/DSLIST)
    * [Пример разведочного анализа данных.](https://nbviewer.jupyter.org/github/ugapanyuk/courses_current/blob/main/notebooks/eda/eda_visualization.ipynb)

1. [Искусственный интеллект, анализ данных и машинное обучение.](https://github.com/ugapanyuk/courses_current/blob/main/pres/common/ml_ai.pdf)

1. Библиотеки обработки данных для языка Python:
    * [Презентация.](https://github.com/ugapanyuk/courses_current/blob/main/pres/tmo/data_libs_lect.pdf)
    * [Введение в библиотеку Numpy.](https://nbviewer.jupyter.org/github/ugapanyuk/courses_current/blob/main/notebooks/pandas/numpy_tutorial.ipynb)
    * [Введение в библиотеку SciPy.](https://nbviewer.jupyter.org/github/ugapanyuk/courses_current/blob/main/notebooks/pandas/scipy_tutorial.ipynb)
    * [Введение в библиотеку Pandas.](https://nbviewer.jupyter.org/github/ugapanyuk/courses_current/blob/main/notebooks/pandas/pandas_tutorial.ipynb)
    * [Введение в библиотеку PandaSQL.](https://nbviewer.jupyter.org/github/ugapanyuk/courses_current/blob/main/notebooks/pandas/pandasql_tutorial.ipynb)

1. Функциональная парадигма программирования.
    * [Материалы к лекции.](https://github.com/ugapanyuk/courses_current/blob/main/python/pdf/square_roots.pdf)
    * [Примеры кода.](https://github.com/ugapanyuk/courses_current/tree/main/python/code/square_roots_code)

1. Введение в Python. Введение в ООП:
    * [История языка Python и основные ссылки.](https://github.com/ugapanyuk/BKIT_2022/wiki/python_intro)
    * [Используемые средства разработки.](https://github.com/ugapanyuk/BKIT_2022/wiki/IDE)
    * [Базовые конструкции языка Python.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/lect_1/python_lect_1.ipynb)
    * [Документация по ООП.](https://docs.python.org/3/tutorial/classes.html)
    * [Расширенные возможности объектно-ориентированного программирования в Python.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/oop/oop_adv.ipynb)
    * [Встроенные типы данных в Python.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/types_collections/built_in_types.ipynb)

1. Виртуальные окружения. Модули, пакеты:

    * **Остался раздел по модулям и пакетам !!!**

    * [Презентация.](https://github.com/ugapanyuk/courses_current/blob/main/python/pdf/modules.pdf)
    * [Примеры кода.](https://github.com/ugapanyuk/courses_current/tree/main/python/code/lect2_code)
    * Виртуальные окружения в анаконде:
        * [Документация.](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)
        * [Создание среды для ноутбуков.](https://stackoverflow.com/questions/58068818/how-to-use-jupyter-notebooks-in-a-conda-environment) Инструкция: 
        ```
        conda create -n my-conda-env                               # creates new virtual env
        conda activate my-conda-env                                # activate environment in terminal
        conda install ipykernel                                    # install Python kernel in new conda env
        ipython kernel install --user --name=my-conda-env-kernel   # configure Jupyter to use Python kernel
        ```

        * [Устранение ошибки "CondaSSLError: OpenSSL appears to be unavailable on this machine."](https://www.youtube.com/watch?v=hfKAV6OYaKw)
        * [Использование в Visual Studio Code.](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)

1. Коллекции:
    * [Коллекции в Python.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/types_collections/collections.ipynb)

1. Функциональное программирование в Python:
    * [Функциональные возможности обработки коллекций.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/fp/fp_collections.ipynb)
    * [Параметры функций. Использование args, и kwargs.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/fp/args_kwargs.ipynb)
    * [Декораторы функций.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/fp/decorators.ipynb)
    * [Итераторы и генераторы.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/fp/iterators_generators.ipynb)
    * [Контекстные менеджеры.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/fp/context_managers.ipynb)
    * [Работа с файлами в Python.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/fp/files/files.ipynb)
    * [Новые возможности функционального программирования в Python 3.10.](https://docs.python.org/3.10/whatsnew/3.10.html)

1. Модульное тестирование и фреймворк Flask
    * [Введение в модульное тестирование.](https://github.com/ugapanyuk/BKIT_2022/blob/master/pdf/bkit_test.pdf)
    * [Введение в разработку веб-приложений на Python с использованием веб-фреймворка Flask.](https://github.com/ugapanyuk/BKIT_2022/blob/master/pdf/bkit_flask.pdf)
    * [Пример реализации сервиса на Flask.](https://github.com/ugapanyuk/BKIT_2022/tree/main/code/nums)
    * [Пример вызова сервиса на Flask.](https://nbviewer.jupyter.org/github/ugapanyuk/BKIT_2022/blob/main/notebooks/nums/run_num_service.ipynb)

1. Создание веб-приложений для демонстрации моделей машинного обучения. 
    - [Создание веб-приложений для демонстрации моделей машинного обучения.](https://github.com/ugapanyuk/courses_current/blob/main/pres/common/web_libs_lect.pdf)
        - [Пример для фреймворка streamlit](https://github.com/ugapanyuk/ml_streamlit_example_22)
        - [Пример для фреймворка gradio](https://github.com/ugapanyuk/ml_gradio_example)
        - [Пример для фреймворка dash](https://github.com/ugapanyuk/ml_dash_example)  


## Пример практического задания:

- [Типовой проект по машинному обучению (описание).](https://github.com/ugapanyuk/courses_current/wiki/TYPICAL_PROJECT)
- [Типовой проект по машинному обучению (пример).](https://nbviewer.jupyter.org/github/ugapanyuk/courses_current/blob/main/notebooks/ml_project_example/project_classification_regression.ipynb)

