# Unlimited SVG — Google Colab Studio

Готовый Google Colab с интерфейсом Gradio для официальной модели [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG).

[![Открыть в Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/3dstepansky/unlimited-svg-colab/blob/main/Unlimited_SVG_Colab.ipynb)

## Возможности

- загрузка PNG/JPG/WEBP;
- настройка температуры и длины генерации;
- предпросмотр SVG;
- просмотр и редактирование SVG-кода;
- скачивание результата.

## Запуск

1. Откройте ноутбук по кнопке выше.
2. Выберите **Среда выполнения → Сменить среду выполнения → L4 или A100**.
3. Выполните все ячейки сверху вниз.
4. Откройте публичную ссылку Gradio, появившуюся в последней ячейке.

Модель скачивается с Hugging Face при первом запуске. Вес модели — около 6–7 ГБ. T4 не используется, поскольку официальный checkpoint работает в BF16.
