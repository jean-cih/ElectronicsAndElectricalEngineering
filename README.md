<div>

# ElectronicsAndElectricalEngineering

## ИССЛЕДОВАНИЕ ПАССИВНЫХ R-, C-, L-ЦЕПЕЙ

**Цель:**

Закрепление теоретического учебного материала по построению, анализу и расчету частотных и переходных характеристик простых R-, C-, L-цепей.

Освоение методики анализа и расчета частотных и переходных характеристик цепей.

Приобретение умений экспериментального исследования рассматриваемых цепей с использованием лабораторной станции NI ELVIS ǀǀ+ и программы схемотехнического проектирования NI MULTISIM 12.

**Ход работы:**

**ИНТЕГРИРУЮЩЕЕ ЗВЕНО**

1. Собрать схему интегрирующего звена (см. рис. 23) на рабочем столе лабораторного стенда NI ELVIS ǀǀ<sup>+</sup>, используя ранее рассчитанные значения элементов цепи.

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.002.png">
</p>

Исходные данные:

f<sub>в</sub> = 2000 Гц

R<sub>н</sub> = 2000 Ом

U<sub>вх</sub> = 10 В

U<sub>вых(f=0)</sub> = 4 В

Расчёт параметров:

<p align="center">
  U<sub>вых</sub> = U<sub>вх</sub> · R<sub>н</sub> / (R<sub>н</sub> + R<sub>1</sub>) → R<sub>1</sub> = U<sub>вх</sub> · R<sub>н</sub> / U<sub>вых</sub> − R<sub>н</sub> = (10 · 2000) / 4 − 2000 = 3 кОм
</p>

<p align="center">
  ω = 1 / (R<sub>1</sub> · C<sub>1</sub>) = 2πf → C<sub>1</sub> = 1 / (R<sub>1</sub> · R<sub>н</sub> / (R<sub>1</sub> + R<sub>н</sub>) · 2πf) = 1 / (3000 · 2000 / (3000 + 2000) · 2π · 2000) = 66 нФ
</p>

2. Снять АЧХ и ФЧХ исследуемой цепи. Определить значения высшей граничной частоты, используя виртуальные измерительные приборы лабораторного стенда.

Высшая граничная частота — ω = 1 / (R<sub>1</sub> · R<sub>н</sub> / (R<sub>1</sub> + R<sub>н</sub>) · C<sub>1</sub>) = 12 кГц.

| С1 = 66 нФ |
| :-: |
| R<sub>н</sub> = 2 кОм |

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.003.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.004.jpeg">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.005.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.006.jpeg">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.007.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.008.jpeg">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.009.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.010.jpeg">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.011.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.012.jpeg">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.013.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.014.jpeg">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.015.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.016.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.017.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.018.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.019.jpeg">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.020.jpeg">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.021.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.022.png">
</p>

3. Исследовать влияние значений элементов цепи на ход АЧХ цепи.

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.023.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.024.png">
</p>

4. При исходных значениях элементов цепи рассчитать значение С1, обеспечивающее получение f<sub>в</sub> = 40 кГц. Подать на вход цепи последовательность положительных прямоугольных импульсов с амплитудой 5 В, частотой следования f, принимающую значения 20, 40, 80 кГц. В этих условиях снять диаграммы выходного напряжения, совместив их с диаграммами входного, и измерить параметры выходных импульсов (минимальное и максимальное значения выходных импульсов, длительности переднего и заднего фронтов).

Для расчёта ёмкости конденсатора С<sub>1</sub> применим формулу

<p align="center">
  C<sub>1</sub> = 1 / (R<sub>1</sub> · R<sub>н</sub> / (R<sub>1</sub> + R<sub>н</sub>) · 2πf) = 1 / (3000 · 2000 / (3000 + 2000) · 2π · 40000) = 1,7 нФ
</p>

и снимем осциллограммы при f<sub>в</sub> = 20, 40, 80 кГц.

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.025.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.026.jpeg">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.027.jpeg">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.028.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.029.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.030.jpeg">
</p>

| f, кГц | t<sub>фп</sub>, мкс | t<sub>фз</sub>, мкс | U<sub>max</sub>, В | U<sub>min</sub>, В |
| :- | :- | :- | :- | :- |
| 20 | 11.5 | 11.6 | 2 | 0 |
| 40 | 9.5 | 8.95 | 1.94 | 0.084 |
| 80 | 5.5 | 5.5 | 1.67 | 0.33 |

**ДИФФЕРЕНЦИРУЮЩЕЕ ЗВЕНО**

1. Собрать схему дифференцирующего звена (см. рис. 27) на рабочем столе лабораторного стенда NI ELVIS ǀǀ+, используя ранее рассчитанные значения элементов цепи.

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.031.png">
</p>

Исходные данные:

f<sub>н</sub> = 30 Гц

R<sub>1</sub> = 400 Ом

U<sub>вых(f=∞)</sub> = 4 В

С<sub>н</sub> = 0

Расчёт параметров:

<p align="center">
  C<sub>1</sub> = 1 / (R<sub>1</sub> · 2πf) = 1 / (1000 · 2π · 30) = 13,2 мкФ
</p>

2. Снять АЧХ и ФЧХ исследуемой цепи. Определить значения низшей граничной частоты, используя виртуальные измерительные приборы лабораторного стенда.
3. Исследовать влияние значений элементов цепи на ход АЧХ цепи.

| С1 = 13,2 мкФ |
| :- |
| R<sub>1</sub> = 400 Ом |

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.032.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.033.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.034.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.035.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.036.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.037.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.038.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.039.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.040.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.041.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.042.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.043.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.044.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.045.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.046.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.047.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.048.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.049.png">
</p>

4. При исходных значениях элементов цепи рассчитать значение С1, обеспечивающее получение f<sub>н</sub> = 4 кГц. Подать на вход цепи последовательность положительных прямоугольных импульсов с амплитудой 5 В, частотой следования f, принимающую значения 2, 4, 8 кГц. В этих условиях снять диаграммы выходного напряжения, совместив их с диаграммами входного, и измерить параметры выходных импульсов (значения положительного и отрицательного перепадов выходных импульсов, величину спада плоской вершины выходного импульса).

<p align="center">
  C<sub>1</sub> = 1 / (R<sub>1</sub> · 2πf) = 1 / (400 · 2π · 4000) = 99,5 нФ
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.050.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.051.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.052.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.053.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.054.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.055.png">
</p>

| f, кГц | ΔU<sub>п</sub>, В | ΔU<sub>о</sub>, В |
| :- | :- | :- |
| 2 | 12.2 | −12.2 |
| 4 | 11.6 | −11.6 |
| 8 | 10 | 10 |

**КОМПЕНСИРОВАННЫЙ ДЕЛИТЕЛЬ НАПРЯЖЕНИЯ**

1. В программе схемотехнического моделирования NI MULTISIM 12 собрать схему компенсированного делителя напряжения (рис. 31), используя ранее рассчитанные значения элементов цепи.

Исходные данные:

U<sub>вх</sub> = 20 В

U<sub>вых</sub> = 2 В

R<sub>2</sub> = 50000 Ом

С<sub>2</sub> = 200 пФ

Расчёт параметров:

<p align="center">
  k = U<sub>вых</sub> / U<sub>вх</sub> = 1/10
</p>

<p align="center">
  k = R<sub>2</sub> / (R<sub>2</sub> + R<sub>1</sub>) → R<sub>1</sub> = R<sub>2</sub> / k − R<sub>2</sub> = 50000 / (1/10) − 50000 = 450000 Ом = 450 кОм
</p>

<p align="center">
  R<sub>1</sub>C<sub>1</sub> = R<sub>2</sub>C<sub>2</sub> → C<sub>1</sub> = R<sub>2</sub>C<sub>2</sub> / R<sub>1</sub> = (50000 · 200 · 10<sup>−12</sup>) / 450000 = 22 · 10<sup>−12</sup> = 22 пФ
</p>

2. Снять АЧХ и ФЧХ исследуемой цепи.

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.056.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.057.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.058.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.059.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.060.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.061.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.062.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.063.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.064.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.065.png">
</p>

3. Исследовать влияние значений элементов цепи на ход частотных зависимостей цепи.

Исходя из полученных данных прослеживается следующая зависимость:

− При увеличении R<sub>1</sub> уменьшается амплитуда выходного сигнала со сдвигом влево;

− При увеличении С<sub>1</sub> увеличивается амплитуда выходного сигнала со сдвигом влево;

− При увеличении R<sub>2</sub> увеличивается амплитуда выходного сигнала со сдвигом вправо;

− При увеличении С<sub>2</sub> уменьшается амплитуда выходного сигнала со сдвигом вправо.

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.066.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.067.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.068.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.069.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.070.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.071.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.072.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.073.png">
</p>

4. Подать на вход цепи последовательность положительных прямоугольных импульсов с амплитудой 5 В и частотой следования f = 5 кГц. Снять диаграмму выходного напряжения при t<sub>1</sub> = t<sub>2</sub>, t<sub>1</sub> > t<sub>2</sub>, t<sub>1</sub> < t<sub>2</sub>, совместив их с диаграммой входного.

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.074.png">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.075.png">
</p>

<p align="center">
  <img src="Aspose.Words.beb72216-b2f7-4b75-bdb6-746c4e5371ca.076.png">
</p>

**Вывод:** В ходе лабораторной работы мы закрепили теоретический материал по построению, анализу и расчету частотных и переходных характеристик простых R-, C-, L-цепей. Освоили методики анализа и расчета частотных и переходных характеристик цепей. Приобрели умения экспериментального исследования рассматриваемых цепей с использованием лабораторной станции NI ELVIS ǀǀ+ и программы схемотехнического проектирования NI MULTISIM 12.

## ОДНОКАСКАДНЫЕ УСИЛИТЕЛИ С ЕМКОСТНОЙ СВЯЗЬЮ НА БИПОЛЯРНЫХ ТРАНЗИСТОРАХ

**Цель лабораторной работы:**

· Закрепление теоретического учебного материала по вопросам построения, анализа и расчета базовых однокаскадных схем усилителей с емкостной связью (схемы ОБ, ОЭ, ОК).

· Освоение методики анализа и расчета режимов работы усилителей с емкостной связью по постоянному и переменному току на биполярных транзисторах.

· Освоение методики расчета предложенных схем усилителей по заданным исходным данным.

· Проведение экспериментального исследования предложенных схем с использованием лабораторной станции NI ELVIS ǀǀ+ и программы схемотехнического проектирования NI MULTISIM 12.

**Ход работы:**

**Расчёт схемы ОЭ:**

<p align="center">
  <img src="Aspose.Words.c012c0cf-d36a-4897-a52d-013fb77864d8.002.png">
</p>

Исходные данные:

E<sub>К</sub> = 5 В

E<sub>Б</sub> = E<sub>К</sub> = 5 В

U<sub>выхM</sub> = 2 В

R<sub>H</sub> = 400 Ом

R<sub>к</sub> = R<sub>H</sub> = 400 Ом

R<sub>Г</sub> = 1000 Ом

С<sub>Н</sub> = 100 пФ

f<sub>H</sub> = 80 Гц

f<sub>В</sub> ≥ 1 МГц

*β* = 150

1. Выбор положения рабочей точки на выходных характеристиках транзистора, обеспечивающей оптимальное воспроизведение входного сигнала с заданной амплитудой на нагрузке.

<p align="center">
  I<sub>КА</sub> = I<sub>к2</sub> = 12.5 / 2 = 6.25 мА
</p>

<p align="center">
  I<sub>БA</sub> = 42 мкА
</p>

<p align="center">
  U<sub>Б0</sub> = 0.6 В
</p>

2. Расчет величины напряжения источника питания (если его значение не задано).

E<sub>К</sub> = 5 В

E<sub>Э</sub> = 5 В

3. Выбор и расчет значений пассивных элементов схемы, обеспечивающих параметры статического и динамического режимов усилителя в заданном диапазоне частоты входного сигнала.

<p align="center">
  R<sub>Б</sub> = (E<sub>Б</sub> − U<sub>Б0</sub>) / I<sub>Б</sub> = (5 − 0.6) / (42 · 10<sup>−6</sup>) = 104.8 кОм
</p>

**Средние частоты:**

<p align="center">
  R<sub>ВХ(ОЭ)</sub> = 300 Ом
</p>

<p align="center">
  r<sub>Э</sub> = φ<sub>t</sub> / I<sub>Э</sub> = 0.0250 / 0.0127 = 2 Ом
</p>

<p align="center">
  r<sub>Б</sub> = r<sub>Э</sub> · (β + 1) − R<sub>ВХ(ОЭ)</sub> = 2 · 151 − 300 = 2 Ом
</p>

<p align="center">
  R<sub>КН</sub> = (R<sub>К</sub> · R<sub>Н</sub>) / (R<sub>К</sub> + R<sub>Н</sub>) = (400 · 400) / (400 + 400) ≈ 200 Ом
</p>

<p align="center">
  K<sub>Uo</sub> = β · R<sub>КН</sub> / (R<sub>г</sub> + R<sub>вх(ОЭ)</sub>) = 150 · 200 / (1000 + 300) ≈ 23.1
</p>

<p align="center">
  E<sub>Г</sub> = U<sub>Mвых</sub> / K<sub>Uo</sub> = 2 / 23.1 ≈ 0.09 В
</p>

**Низшие частоты:**

<p align="center">
  τ<sub>нэкв</sub> = 1/ω<sub>н</sub>, учитывая, что τ<sub>1н</sub> = τ<sub>2н</sub>
</p>

<p align="center">
  τ<sub>1н</sub> = τ<sub>2н</sub> = 1/(πf) = 1/(π · 80) = 4 мс
</p>

<p align="center">
  C<sub>1</sub> = τ<sub>1</sub> / (R<sub>Г</sub> + R<sub>ВХ</sub>) = 3.1 мкФ
</p>

<p align="center">
  C<sub>2</sub> = τ<sub>2</sub> / (R<sub>Н</sub> + R<sub>К</sub>) = 5 мкФ
</p>

<p align="center">
  <img src="Aspose.Words.c012c0cf-d36a-4897-a52d-013fb77864d8.003.png">
</p>

Вывод: в ходе лабораторной работы мы освоили методики анализа и расчета режимов работы усилителей с емкостной связью по постоянному и переменному току на биполярных транзисторах и провели исследования предложенных схем с использованием программы схемотехнического проектирования NI MULTISIM 12.

</div>
