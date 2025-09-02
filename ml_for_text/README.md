# Классификация тональности текста

Интернет-магазин запускает новый сервис. Теперь пользователи могут редактировать и дополнять описания товаров, как в вики-сообществах. Магазину нужен инструмент, который будет искать токсичные комментарии и отправлять их на модерацию. 

В данном проекте мы обучим модель классифицировать комментарии на позитивные и негативные. В нашем распоряжении был набор данных с разметкой о токсичности правок.

Условием задачи было значение метрики качества *F1* не меньше **0.75**.

Обработку текста и лемматизацию делали при помощи библиотеки **NLTK**.

Перед нами стояла задача классификации, выбрали 3 модели для данной задачи:
- **LinearSVC**
- **DecisionTreeClassifier** 
- **LogisticRegression**

Подбор гиперпараметров осуществлялся при мощи библиотеки **Optuna** с байесовской оптимизацией.

Выбрали лучшую модель при помощи кросс-валидации и проверили ее качество на тестовых данных.

<div>
  <p style="display: inline-block; vertical-align: middle; margin: 0; padding: 0; color: #ffffff; font-size: 16px; white-space: nowrap;">
    Инструменты:
  </p>
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" alt="Pandas" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/scikitlearn/scikitlearn-original.svg" alt="Scikit-learn" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/matplotlib/matplotlib-original.svg" alt="Matplotlib" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" alt="NumPy" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
</div>


