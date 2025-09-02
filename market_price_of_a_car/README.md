# Определение рыночной стоимости автомобилей

Сервис по продаже автомобилей с пробегом разрабатывает приложение для привлечения новых клиентов. В нём можно быстро узнать рыночную стоимость своего автомобиля. В данном проекте построили модель для определения стоимости. В нашем распоряжении были исторические данные: технические характеристики, комплектации и цены автомобилей.

Условиями задачи было использование метрики **RMSE**. 

Для решения данной задачи сначала была проведена предобработка данных.
Далее, используя пайплайны **scikit-learn**, данные были подготовлены и найдены лучшие гиперпараметры для двух моделей: **DecisionTreeRegressor** и **LightGBM**. Для них далее были проведены замеры времени обучения и предсказания. После применили кросс-валидацию для выбора лучшей модели. По всем показателям лучшая модель **LightGBM**. Проверили ее качество на тестовой выборке, метрика **RMSE**: **1618**.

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