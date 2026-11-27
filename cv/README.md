# 👁 Computer Vision

[← Все направления](../README.md)

Соревнования по изображениям: классификация, детекция, сегментация и
мультимодальные задачи. От аугментаций и разметки до инференса под ограничения
по времени и железу.

## Что тренирую

- Классификация: CNN и ViT, дообучение, mixup/cutmix и TTA.
- Детекция и сегментация: YOLO-семейство, U-Net-архитектуры, метрики mAP и IoU.
- Аугментации: albumentations, контроль утечек между train и valid.
- Инференс: батчинг, ONNX, оптимизация latency на CPU и GPU.

## Результаты

Раздел пополняется: для каждого соревнования — метрика, место и ссылка на решение.

<!--
Шаблон строки:

| [Название](https://www.kaggle.com/competitions/...) | score / medal | Top X% | [Ноутбук](./competition-name) |
-->

## Структура решения

```
cv/
└── competition-name/
    ├── README.md      # задача, метрика, итог
    ├── solution.ipynb # финальный ноутбук
    └── notes.md       # что пробовал и что сработало
```

---

<p align="center">
  <a href="../README.md">← Kaggle Competitions</a> ·
  <a href="https://github.com/tema-coder">Профиль</a>
</p>
