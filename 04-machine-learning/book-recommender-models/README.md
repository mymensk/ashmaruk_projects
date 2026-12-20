# Рекомендательная система для книжного сервиса: сравнение четырёх подходов

**Задача.** Книжный сервис с каталогом около 500 книг показывает на главной странице всем пользователям один и тот же блок «Популярное». Подборка не учитывает вкусы, и конверсия в чтение почти не растёт. Нужно сравнить подходы к персональным рекомендациям и обоснованно выбрать замену популярному списку.

## Что сделано

- проверка данных: полные дубликаты, пропуски, корректность ключей между таблицами;
- EDA: заполненность матрицы взаимодействий (3,49%), длинный хвост популярности, распределение оценок;
- временной сплит train / validation / test без утечек: каталог, истории и вся статистика строятся только по train;
- собственная реализация Precision@K, Recall@K, MAP@K, NDCG@K и Coverage, единая функция оценки для всех моделей;
- четыре модели: popularity baseline, content-based (жанр + TF-IDF + год), item-based CF (косинусное сходство), ALS (`implicit`);
- число факторов ALS выбрано на валидации, тестовая выборка — только для итоговой таблицы;
- проверка устойчивости различий парным бутстрепом и диагностика выдачи по жанрам.

## Результат

Топ-10 рекомендаций, 354 пользователя с историей, релевантна книга с оценкой 4–5 в тестовом периоде.

| Модель | Precision@10 | Recall@10 | MAP@10 | NDCG@10 | Coverage |
|---|---|---|---|---|---|
| Popularity (baseline) | 0,028 | 0,065 | 0,021 | 0,046 | 0,028 |
| Content-based | 0,020 | 0,056 | 0,019 | 0,039 | 0,966 |
| Item-based CF | **0,101** | **0,277** | **0,145** | **0,221** | 0,880 |
| ALS, 64 фактора | 0,079 | 0,221 | 0,124 | 0,187 | 0,962 |

- item-based CF лучше baseline по NDCG@10 в 4,8 раза; хотя бы одну подходящую книгу в подборке видят 55% пользователей вместо 20%, а в выдачу попадает 440 книг каталога вместо 14;
- преимущество item-based CF над ALS устойчиво: 95% бутстреп-интервал разницы NDCG@10 — [0,017; 0,052];
- контентная модель охватывает почти весь каталог, но по точности не лучше baseline: она угадывает жанр, а не конкретную книгу;
- рекомендация — вывести item-based CF в A/B-тест, а для новых пользователей оставить популярное. Оценка офлайновая и относится только к пользователям с историей.

**Стек:** Python, pandas, NumPy, SciPy (sparse), scikit-learn (TF-IDF, OneHotEncoder, cosine similarity), implicit (ALS), matplotlib

**Решение:** [`book_recommender_models.ipynb`](book_recommender_models.ipynb)

> Учебный датасет Яндекс Практикума не публикуется. Ноутбук сохранён с выводами ячеек, поэтому результаты видны без запуска.

---

## In English

**Book recommender system: comparing four approaches**

Top-10 recommendations for a book service with a 500-title catalog: popularity baseline, content-based (genre + TF-IDF + year), item-based collaborative filtering and implicit ALS. Leak-free time-based train / validation / test split, hand-written Precision@K, Recall@K, MAP@K, NDCG@K and Coverage, one evaluation function and one user pool for all models, paired bootstrap for model differences.

**Key result:** item-based CF reaches NDCG@10 = 0.221, 4.8× the popularity baseline, while showing 88% of the catalog instead of 3%

_Notebooks and code comments are in Russian._
