---
title: Ripple Reveal
parent: Шейдеры
grand_parent: GDD
nav_order: 1
permalink: /gdd/shaders/ripple-reveal/
---

# Ripple Reveal

Глоссарий — [ripple reveal]({{ site.baseurl }}/gdd/glossary#ripple-reveal).

## Описание

Расходящаяся сфера звука от позиции игрока. В момент прохождения сферы через геометрию —
поверхность проявляется. После прохождения волны геометрия переходит в
[fade-режим]({{ site.baseurl }}/gdd/shaders/fade-geometry).

## Параметры

| Параметр | Описание |
|---|---|
| Радиус | Зависит от силы [крика]({{ site.baseurl }}/gdd/glossary#shout) |
| Скорость распространения | Константа |
| Цвет волны | Холодный, синеватый |

## Используется

- Основная механика игрока
- Вводная сцена — первый крик после пробуждения