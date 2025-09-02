# Предсказание температуры

Чтобы оптимизировать производственные расходы, металлургический комбинат решил уменьшить потребление электроэнергии на этапе обработки стали. Для этого комбинату нужно контролировать температуру сплава. Нашей задачей было построить модель, которая будет её предсказывать. 

В данном проекте мы загрузили данные и выполним их первичный осмотр, провели исследовательский анализ и предобработку данных, сгенерировали новые признаки, подготовили данные для обучения, обучили несколько моделей, выбрали лучшую при помощи кросс-валидации, проверили ее качество на тестовой выборке и сделали рекомендации заказчику.

Перед нами стояла задача регрессии. Были выбраны 4 модели для обучения:
- RidgeCV
- RandomForestRegressor
- CatBoost
- Полносвязнная нейронная сеть с одним выходом

Условиями задачи было использование **MAE** не более **6.8** и определенного значения **RANDOM_STATE**.
<div>
  <p style="display: inline-block; vertical-align: middle; margin: 0; padding: 0; color: #ffffff; font-size: 16px; white-space: nowrap;">
    Инструменты:
  </p>
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" alt="Pandas" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/scikitlearn/scikitlearn-original.svg" alt="Scikit-learn" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/matplotlib/matplotlib-original.svg" alt="Matplotlib" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/keras/keras-original.svg" alt="Keras" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" alt="NumPy" width="35" height="35" style="vertical-align: middle; margin: 0 6px;"/>
</div>