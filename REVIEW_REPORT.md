Code Review: ML Pipeline

1. Модульность и изоляция

src/features.py, add_time_features: функция мутирует переданный DataFrame — ломает изоляцию и повторные вызовы. Рекомендация: df = df.copy() в начале; названия колонок передавать аргументами.

src/data.py: загрузку перенести в data/ingestion.py, split и предобработку — в data/preprocessing.py; функции из features (работа с данными) вынести в data/preprocessing.py.

src/main.py: конфиг вынести в utils/config.py, путь к данным хранить в JSON; порядок: загрузка → предобработка → генерация признаков.

src/model.py: класс/тренировку перенести в models/training.py; оценку в models/evaluation.py; скрипты scripts/train.py, scripts/predict.py.

Итог: устранить мутацию (copy), разнести код по пакетам (data/ingestion, data/preprocessing, models, scripts), конфигурируемые данные — в конфиг.


2. Тестирование

tests/test_data.py: добавить unit-тесты для add_time_features и split_data. Добавить тесты на модель: TaxiFareModel (fit/predict).

Итог: помимо теста загрузки — unit-тесты для add_time_features, split_data и для модели (fit/predict). По желанию — один e2e на пайплайн.


3. Воспроизводимость

src/data.py, train_test_split: нет random_state — разбиение каждый раз другое.

src/model.py, GradientBoostingRegressor: нет random_state — обучение не воспроизводимо.

src/main.py: путь к данным — в коде data/main.csv, в репо файл data/uber.csv; вынести путь в конфиг (JSON), данные положить в ./data/raw/ (например, uber.csv). Версии библиотек, параметры, random_seed и пути к данным фиксировать в конфиге.

Итог: добавить random_state в train_test_split и в GradientBoostingRegressor; путь к датасету и seed/параметры — в config (JSON).


4. Документация

README: доработать — описание установки и запуска (python3 -m venv venv, source venv/bin/activate), примеры использования, настройки конфигураций, описание зависимостей и логики модулей, запуск мониторинга и debug-режима. Установка зависимостей: pip install uv, uv pip install -r requirements, сгенерировать lock-файл. requirements: перейти на uv и pyproject.toml для зависимостей.

Итог: README — полная инструкция (venv, установка, запуск, конфиг, какой файл данных ожидается); зависимости через pyproject.toml + lock.


Дополнительные замечания

Стиль и линтер: два пробела между top-level функциями (E302 в data.py); newline в конце main.py и model.py (W292). Убрать неиспользуемые импорты: os, pandas в main; datetime в features.

Импорты: указывать без префикса src.

Качество кода: docstrings и описание входов/выходов функций; статическая типизация; валидация входных параметров — логика в src/data/validation.py.

Надёжность данных: load_data — обернуть в try/except с читаемой ошибкой; после чтения CSV проверить наличие всех ожидаемых колонок.

Аргументы: имена аргументов функций — lowercase (напр. в model).

Логирование: добавить src/utils/logger.py и использовать в пайплайне.

Структура обучения: определить функцию train_model() (создать модель, вызвать fit, вернуть типизированную модель); скрипт обучения — scripts/train.py, предсказания — scripts/predict.py; оценку вынести в evaluate_model() в models/evaluation.py.


Фидбек

Код разбит на модули, но изоляция нарушена мутацией в add_time_features; пути и параметры захардкожены. Тестов недостаточно (нет тестов фич, split и модели). Воспроизводимость страдает из-за пути к данным и отсутствия random_state. Документация не позволяет «склонировал — установил — запустил». Учёт замечаний ревью улучшит поддерживаемость и воспроизводимость.


Итог: выполнить правки по модульности (copy, пакеты, конфиг), тестам (фичи, split, модель), воспроизводимости (random_state, config), документации и доп. замечаниям (линтер, типизация, валидация, логгер, train_model/scripts).
