# Расчёт стоимости заказа

Функция `final_price` в `app/discount.py` принимает целое число рублей.
При сумме от 5000 рублей скидка составляет 5 %, дробная часть отбрасывается.
Нулевые и отрицательные суммы вызывают `ValueError`.

## Проверка на Python 3.12

Из корневого каталога проекта выполните команды в терминале.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
ruff check .
pytest
pip-audit -r requirements.txt
```

Для проверки зависимостей нужен доступ к PyPI.
В GitHub Actions эти три проверки запускаются независимо при открытии
или обновлении pull request и при отправке изменений в main.
