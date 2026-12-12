Дипломный проект. Вторая часть. Задание 1: Юнит-тесты.
Stellar Burgers https://stellarburgers.education-services.ru/

В `praktikum` - заготовка кода;
В `tests` - в этой директории расположены тесты, разделенные по классам;
В `allure_results` - результаты выполнения тестов;
В `htmlcov` - результаты оценки тестового покрытия;
В `conftest` - фикстуры, необходимые для запуска тестов;
В `data` - тестовые данные;        
В `requirements.txt` - внешние зависимости;
В `README` - общая информация.

Установка зависимостей: `pip install -r requirements.txt`.
Запуск всех тестов: `pytest -v`.

Allure отчет:
pytest -v --alluredir=allure-results
allure generate allure-results -o allure-report --clean
allure open allure-report

Запуск тестов и оценка покрытия:
pytest --cov=tests - оценка покрытия.
pytest --cov=tests --cov-report=html - формирование HTML.
HTML отчет: htmlcov/index.html - открытие HTML в браузере.
