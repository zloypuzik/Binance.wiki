# Расчет StepSize
### Покупка -> Покупка -> Продажа

Для примера используем пары BNBETH -> MATICBNB -> MATICETH

| MATICETH      | BNBETH        | MATICBNB        | MATICETH      |
|:------------- |:------------- |:--------------- | :-------------|
| baseAsset     | BNB           | MATIC           | MATIC         |
| quoteAsset    | ETH           | BNB             | ETH           |

_stepsize_ расчитывается по _baseAsset_

***
### 3-й круг
Необходимо расчитать сколько нужно монет для торговли в 3-ем круге.
```python3
quantity_pair_c_raschet = Decimal(usdt_count) / Decimal(price_bids_g_MATICETH)
quantity_pair_c_raschet = Decimal(f_minqty_size_down(quantity_pair_c_raschet, stepSize_g_MATICETH))
test3 = quantity_pair_c_raschet
```
Пара_C: MATICETH # Продаем 15.0 MATIC за 0.009747000 ETH по цене 0.00064980  
test3 - это _15.0 MATIC_  
Мы получили необходимое количество монет (test3), которое необходимо приобрести во втором круге.  

***

### 2-й круг
Округляем 'test3' согласно шагу Binance 'stepSize' и длбавляем результат в переменную 'dd'
```python3
dd = Decimal(f_minqty_size_down(test3, stepSize_g_MATICBNB))
```
Проверяем, что если 'test3' после округления уменьшился, то увеличиваем его на 1 шаг 'stepSize'
```python3
while dd < test3:
    dd = (f_minqty_size_up(dd, stepSize_g_MATICBNB))
test3 = dd
```
Далее необходимо вычеслить, сколько необходимо 'BNB' для покупки 'MATIC'
```python3
quantity_pair_b_raschet = Decimal(test3) * Decimal(price_asks_g_MATICBNB)
test2 = quantity_pair_b_raschet
```
test2 = количество 'BNB' необходимое для покупки 'test3'
<section class="someclass">

### Пример Маркдауна внутри HTML

Выделять слова можно при помощи `*` и `_` . Например, это _italic_ и это тоже *italic*. А вот так уже __strong__, и так тоже **strong**.

</section>