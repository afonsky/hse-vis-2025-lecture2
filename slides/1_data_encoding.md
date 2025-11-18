# Как оптимально кодировать информацию?
<br>
<figure>
  <img src="/textbook/fig_3.7_1.svg" style="width: 850px !important;">
  <figcaption style="color:#b3b3b3ff; font-size: 11px; position: relative; top: -8px; left: 600px;">Источник:<br> <a href="https://www.cs.ubc.ca/~tmm/vadbook/">Рис. 3.7. T. Munzner. Visualization Analysis and Design.<br> A K Peters Visualization Series, CRC Press, 2014</a>
  </figcaption>
</figure>

<!--
Давайте начнём с мостика между данными и их отображением. Это организация данных.
-->

---
zoom: 0.96
--- 

# Как оптимально кодировать информацию?

### Если не знать значения слов и не соблюдать грамматические правила, смысл текста может быть утерян
<br>
<figure>
<img src="/encoder_decoder.svg" style="width: 850px !important;">
</figure>
<br>
<br>

### Это касается и визуализаций. Мы можем создавать визуальные образы, используя **словарь** (формы, цвет, текстура...) и **грамматику**. Если мы выучим их, то сможем добиться большего в визуальной коммуникации

--- 

# Как оптимально кодировать информацию?

<v-clicks depth="2">

* Важность <span v-mark="{ at: 2, color: 'orange', type: 'underline' }">ошибки восприятия</span> всегда должна быть сбалансирована с целью и задачей
* Часто нам не требуются точные значения, а особенности восприятия не имеют значения
  * Но иногда они важны
</v-clicks>
<br>
<v-click>
<div class="grid grid-cols-[5fr_5fr] gap-25">
<div>

#### Шрифт Helvetica
<SPAN style="font-family:'Helvetica';font-size:250%;background-color:cornsilk">x14l38I0nO</SPAN>

</div>
<div>


#### Шрифт Liberation
<SPAN style="font-family:'Liberation Mono';font-size:250%;background-color:cornsilk">x14l38I0nO</SPAN>
</div>
</div>
</v-click>
<br>

<v-clicks depth="2">

* Если это мой пароль, то ОК (нужно просто его запомнить)
* Если это пароль Wi-Fi для посетителей кофейни, то, возможно, нет
  * Есть путаница между верхним регистром `i` и нижним регистром `L`
  * Расстояние между символами может привести к ошибкам в интерпретации, что вызывает
разочарование клиентов кофейни
</v-clicks>

<!--
В каких ещё символах может возникнуть путаница?
-->

---
layout: quote
---

# "График подобен шутке:<br> если вам нужно её объяснить, она не сработала"

---
zoom: 0.86
--- 

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-gom2{border-color:inherit;font-size:medium;text-align:center;vertical-align:top}
</style>
<table class="tg"><thead>
  <tr>
    <th class="tg-gom2">JAN</th>
    <th class="tg-gom2">FEB</th>
    <th class="tg-gom2">MAR</th>
    <th class="tg-gom2">APR</th>
    <th class="tg-gom2">MAY</th>
    <th class="tg-gom2">JUN</th>
    <th class="tg-gom2">JUL</th>
    <th class="tg-gom2">AUG</th>
    <th class="tg-gom2">SEP</th>
    <th class="tg-gom2">OCT</th>
    <th class="tg-gom2">NOV<br></th>
    <th class="tg-gom2">DEC</th>
  </tr></thead>
<tbody>
  <tr>
    <td class="tg-gom2">2</td>
    <td class="tg-gom2">10</td>
    <td class="tg-gom2">4</td>
    <td class="tg-gom2">5</td>
    <td class="tg-gom2">6</td>
    <td class="tg-gom2">9</td>
    <td class="tg-gom2">1</td>
    <td class="tg-gom2">3</td>
    <td class="tg-gom2">5</td>
    <td class="tg-gom2">3</td>
    <td class="tg-gom2">4</td>
    <td class="tg-gom2">7</td>
  </tr>
</tbody>
</table>
<br>

<div class="grid grid-cols-[5fr_5fr] gap-10">
<div v-click at="1">
<figure>
  <img src="/year_1.svg" style="width: 450px !important;">
</figure>
</div>
<div v-click at="2">
<figure>
<img src="/year_2.svg" style="width: 450px !important;">
</figure>
</div>
</div>
<br>

<div class="grid grid-cols-[5fr_5fr] gap-10">
<div v-click at="3">
<figure>
  <img src="/year_3.svg" style="width: 450px !important;">
</figure>
</div>
<div v-click at="4">
<figure>
<img src="/year_4.svg" style="width: 450px !important;">
</figure>
</div>
</div>
<br>

<div class="grid grid-cols-[5fr_5fr] gap-10">
<div v-click at="5">
<figure>
  <img src="/year_5.svg" style="width: 450px !important;">
</figure>
</div>
<div v-click at="6">
<figure>
<img src="/year_6.svg" style="width: 450px !important;">
</figure>
</div>
</div>
<br>

<div class="grid grid-cols-[5fr_5fr] gap-10">
<div v-click at="7">
<figure>
  <img src="/year_7.svg" style="width: 450px !important;">
</figure>
</div>
<div v-click at="8">
<figure>
<img src="/year_8.svg" style="width: 450px !important;">
<figcaption style="color:#b3b3b3ff; font-size: 11px; position: relative; top: 7px; left: 250px;">Источник: <a href="https://github.com/eamonnmag/Visualization-Course">Eamonn Maguire</a>
  </figcaption>
</figure>
</div>
</div>

---

# И это простой пример с низкой размерностью

<br>

### Все эти визуализации кодируют информацию, но <span v-mark="{ at: 1, color: 'orange', type: 'highlight' }">ошибка декодирования</span> (интерпретация, сравнение, ...) для каждого графика своя
<br>
<br>

## Но почему?