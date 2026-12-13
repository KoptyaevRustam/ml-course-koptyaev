# 🤖 ML Course — Портфолио проектов

**Студент:** Коптяев Рустам Сергеевич  
**Группа:** АСОиУб-23-2  
**Дисциплина:** Машинное обучение и искусственный интеллект  
**Учебный год:** 2026/2027

Репозиторий содержит практические проекты, выполненные в рамках курса машинного обучения. Каждый модуль посвящён отдельному этапу построения ML-решений: от анализа и подготовки данных до прогнозирования и развёртывания моделей.

## 📚 Модули курса

| # | Модуль | Тема | Статус | Ссылка |
|---|---|---|---|---|
| 1 | `module-1-titanic` | EDA и бинарная классификация | ✅ Готово | [Открыть](./module-1-titanic/) |
| 2 | `module-2-house-prices` | Предобработка данных и регрессия | ✅ Готово | [Открыть](./module-2-house-prices/) |
| 3 | `module-3-ensembles` | Ансамблевые методы | ✅ Готово | [Открыть](./module-3-ensembles/) |
| 4 | `module-4-features` | Инженерия признаков | ✅ Готово | [Открыть](./module-4-features/) |
| 5 | `module-5-timeseries` | Временные ряды и прогнозирование | ✅ Готово | [Открыть](./module-5-timeseries/) |
| 6 | `module-6-neural` | Нейросетевые архитектуры | ⏳ Ожидается | — |
| 7 | `module-7-mlops` | MLOps и деплой | ⏳ Ожидается | — |

## 📊 Результаты по модулям

| Модуль | Лучшая модель | Основная метрика | Дата сдачи |
|---|---|---|---|
| 1. Titanic | Logistic Regression | ROC-AUC = 0.86 | 2026-09-29 |
| 2. House Prices | Lasso | R² = 0.91 | 2026-11-03 |
| 3. Ensembles | LightGBM (Optuna) | ROC-AUC = 0.84 | 2026-11-03 |
| 4. Features | LightGBM (Optuna) | ROC-AUC = 0.9327 | 2026-11-03 |
| 5. Time Series | Gradient Boosting | MASE = 1.835 | 2026-12-01 |

## 📂 Структура репозитория

```text
ml-course-koptyaev/
├── README.md
├── .gitignore
│
├── module-1-titanic/
│   ├── README.md
│   ├── notebook.ipynb
│   ├── data/
│   └── models/
│
├── module-2-house-prices/
│   ├── README.md
│   ├── notebook.ipynb
│   ├── data/
│   ├── models/
│   └── examples/
│
├── module-3-ensembles/
│   ├── README.md
│   ├── notebook.ipynb
│   ├── data/
│   └── models/
│
├── module-4-features/
│   ├── README.md
│   ├── notebook.ipynb
│   ├── data/
│   └── models/
│
├── module-5-timeseries/
│   ├── README.md
│   ├── notebook.ipynb
│   ├── data/
│   └── models/
│
├── module-6-neural/
│
└── module-7-mlops/
```
