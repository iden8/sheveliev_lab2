## Комп'ютерні системи імітаційного моделювання
## СПм-25-2, **Шевелєв Владислав Русланович**
### Лабораторна робота №**2**. Редагування імітаційних моделей у середовищі NetLogo

<br>

### Варіант 4, модель у середовищі NetLogo:
[Urban Suite - Pollution](http://www.netlogoweb.org/launch#http://www.netlogoweb.org/assets/modelslib/Curricular%20Models/Urban%20Suite/Urban%20Suite%20-%20Pollution.nlogo)

<br>

### Внесені зміни у вихідну логіку моделі, за варіантом:

**Реалізація позитивного впливу наявності електростанцій на вірогідність появи нових людей.**  
У базовій моделі електростанції впливають виключно на зростання рівня забруднення. Для відображення соціально-економічної користі від виробництва електроенергії (підвищення рівня життя та доступності енергоресурсів) у блок `globals` додано глобальний параметр `power-plant-birth-bonus` (`0.005`), який збільшує ймовірність народження нових людей пропорційно до кількості діючих електростанцій на полі:
<pre>
globals [
  power-plant-birth-bonus
  near-plant-tree-multiplier
  critical-pollution-level
]
</pre>
У процедурі `reproduce` обчислюється скоригована ймовірність народження `effective-birth-rate` залежно від кількості електростанцій (`active-plants`), а також додано перевірку відсутності перенаселення поточної клітинки (`count other people-here = 0`):
<pre>
to reproduce  ;; person procedure
  let active-plants count patches with [ is-power-plant? ]
  let effective-birth-rate birth-rate + (active-plants * power-plant-birth-bonus)
  if health > 4 and count other people-here = 0 and random-float 1 < effective-birth-rate [
    hatch-people 1 [
      set health 5
    ]
  ]
end
</pre>

**Збільшення вірогідності висадки дерев у клітинах поблизу електростанцій.**  
Для імітації створення санітарно-захисних зелених зон навколо промислових об'єктів до `patches-own` додано змінну `near-power-plant?`, а до глобальних налаштувань — коефіцієнт посилення висадки дерев `near-plant-tree-multiplier = 3`:
<pre>
patches-own [
  pollution
  is-power-plant?
  near-power-plant?
]
</pre>
Під час генерації електростанцій у процедурі `create-power-plants` усі клітинки в радіусі 2 кроків (`in-radius 2`) позначаються як прилеглі до електростанції, а в процедурі `maybe-plant` ймовірність посадки дерева на таких клітинках помножується на 3 (при цьому посадка дерев безпосередньо на клітинці самої станції заборонена):
<pre>
to create-power-plants
  ask n-of power-plants patches [
    set is-power-plant? true
    ask patches in-radius 2 [
      set near-power-plant? true
    ]
  ]
end

to maybe-plant  ;; person procedure
  let current-planting-rate planting-rate
  if near-power-plant? and not is-power-plant? [
    set current-planting-rate planting-rate * near-plant-tree-multiplier
  ]
  if not is-power-plant? and random-float 1 < current-planting-rate [
    hatch-trees 1 [
      set health 5
      set color green
    ]
  ]
end
</pre>

<br>

### Внесені зміни у вихідну логіку моделі, на власний розсуд:

**Додано токсичне пошкодження дерев при перевищенні критичного рівня забруднення.**  
У вихідній моделі дерева очищують повітря з фіксованою швидкістю незалежно від концентрації шкідливих речовин. Для підвищення реалістичності введено глобальний поріг `critical-pollution-level = 2.5`: якщо рівень забруднення на клітинці перевищує це значення, дерево втрачає додаткове здоров'я в процедурі `cleanup`:
<pre>
to cleanup  ;; tree procedure
  set pcolor green + 3
  if pollution > critical-pollution-level [
    set health health - ((pollution - critical-pollution-level) * 0.15)
  ]
  set pollution max (list 0 (pollution - 1))
  ask neighbors [
    set pollution max (list 0 (pollution - .5))
  ]
  set health health - 0.1
end
</pre>

**Додано відновлення здоров'я людей у чистих зелених зонах.**  
У процедуру `eat-pollution` впроваджено позитивний рекреаційний ефект: якщо людина перебуває на клітинці з низьким забрудненням (`pollution <= 0.5`) і там росте дерево (`any? trees-here`), її здоров'я відновлюється на `+0.03` (не вище максимуму `5`):
<pre>
to eat-pollution  ;; person procedure
  ifelse pollution > 0.5 [
    set health (health - (pollution / 10))
  ] [
    if any? trees-here [
      set health min (list 5 (health + 0.03))
    ]
  ]
end
</pre>

![Скріншот моделі в процесі симуляції](model.png)

Фінальний код моделі та її інтерфейс доступні за [посиланням](urban_suite_pollution_mod.nlogo).

<br>

## Обчислювальні експерименти

### 1. Вплив кількості електростанцій (`power-plants`) на чисельність популяції людей

* **Початкові умови:** `initial-population = 30`, `birth-rate = 0.1`, `planting-rate = 0.05`, `polluting-rate = 3`, контрольний час моделювання — `100` років (`years = 100`).
* **Змінний параметр:** `power-plants` (`0`, `2`, `5`, `8`, `12`).

| № прогону | Кількість електростанцій (`power-plants`), од. | Чисельність людей (`count people`), осіб | Примітка щодо перебігу симуляції |
| :---: | :---: | :---: | :--- |
| 1 | `0` | `0` | Популяція вимерла на 92-му році |
| 2 | `2` | `224` | Стабільне зростання та озеленення |
| 3 | `5` | `322` | Стійкий розвиток популяції |
| 4 | `8` | `625` | Висока народжуваність у зелених зонах |
| 5 | `12` | `1586` | Інтенсивний приріст населення |

![Графік експерименту](chart1.png)

**Висновок до експерименту:** за повної відсутності електростанцій (`power-plants = 0`) базова народжуваність (`0.1`) у поєднанні з природним виснаженням здоров'я та обмеженням щільності заселення клітинок не забезпечує відтворення населення, тому популяція вимирає на 92-му році симуляції (`0` осіб на 100-му році). Поява електростанцій стимулює народжуваність завдяки енергетичному бонусу (`+0.005` за кожну станцію), а трикратне посилення висадки дерев у радіусі 2 клітин навколо станцій ефективно стримує дифузію забруднення та підтримує здоров'я людей у зелених зонах. У результаті зі збільшенням кількості електростанцій з `2` до `12` чисельність популяції на 100-му році зростає з `224` до `1586` осіб.