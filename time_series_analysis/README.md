#  Прогнозирование заказов такси

Компания собрала исторические данные о заказах такси в аэропортах. Чтобы привлекать больше водителей в период пиковой нагрузки, нужно спрогнозировать количество заказов такси на следующий час. В данном проекте построили модель для такого предсказания.

Условием данной задачи было значение метрики *RMSE* на тестовой выборке не больше **48**.

В данном проекте:

- Загрузили данные и выполнили их ресемплирование по одному часу
- Проанализировали данные
- Обучили разные модели с различными гиперпараметрами
- Сделали тестовую выборку размером 10% от исходных данных
- Проверили данные на тестовой выборке и сделать выводы

Перед нами стояла задача временных рядов. Для работы с ними использовали библиотеку **statsmodels**.

Использовали 2 модели - **CatBoostRegressor** и **LinearRegression**, выбрали лучшую путем кросс-валидации и замерили скорость обучения, так как главной целью проекта является прогноз количество заказов на следующий час, следовательно нужна более быстрая модель.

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
