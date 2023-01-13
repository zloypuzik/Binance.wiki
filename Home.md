# Расчет StepSize
### Покупка -> Покупка -> Продажа

Для примера используем пары BNBETH -> MATICBNB -> MATICETH

```python3
quantity_pair_c_raschet = Decimal(usdt_count) / Decimal(price_bids_g_MATICETH)
quantity_pair_c_raschet = Decimal(f_minqty_size_down(quantity_pair_c_raschet, stepSize_g_MATICETH))
test3 = quantity_pair_c_raschet
```