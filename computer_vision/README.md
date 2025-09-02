# Определение возраста покупателей

В данном проекте построили модель, которая по фотографии определит приблизительный возраст человека. Сетевой супермаркет внедряет систему компьютерного зрения для обработки фотографий покупателей. Фотофиксация в прикассовой зоне поможет определять возраст клиентов, чтобы:

- Анализировать покупки и предлагать товары, которые могут заинтересовать покупателей этой возрастной группы
- Контролировать добросовестность кассиров при продаже алкоголя

В нашем распоряжении был набор фотографий людей с указанием возраста. Провели исследовательский анализ набора фотографий. Подготовили данные к обучению. Обучили нейронную сеть и рассчитали её качество.

Условиями задачи было использование метрики **MAE** не более **8** и функции потерь **MSE**.

При создании модели была использована предобученная модель **ResNet c 50 слоями** на базе данных **ImageNet** и адаптирована под нашу задачу.

<div>
  <p style="display: inline-block; vertical-align: middle; margin: 0; padding: 0; color: #ffffff; font-size: 16px; white-space: nowrap;">
    Инструменты:
  </p>
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="35" height="35" style="vertical-align: middle; margin: 0 8px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" alt="NumPy" width="35" height="35" style="vertical-align: middle; margin: 0 8px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" width="35" height="35" style="vertical-align: middle; margin: 0 8px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/keras/keras-original.svg" alt="Keras" width="35" height="35" style="vertical-align: middle; margin: 0 8px;"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" alt="Pandas" width="35" height="35" style="vertical-align: middle; margin: 0 8px;"/>
</div>








