# QA Bookings UI tests

UI-тесты QA Bookings на Python: Playwright + pytest.

## Один раз

```powershell
python -m pip install -r requirements.txt
python -m playwright install chromium
```

## Перед работой

```powershell
docker compose -f env/compose.yaml up -d --wait
```

Приложение: http://localhost:8091

## Запуск тестов

```powershell
python -m pytest
python -m pytest --headed --slowmo 500
python -m pytest tests/test_login.py
```

Windows: если запуск с окном падает с ошибкой, попробуйте Edge:

```powershell
python -m pytest --headed --browser-channel msedge
```

## После работы

```powershell
docker compose -f env/compose.yaml stop
```

## Восстановить контрольную точку

```powershell
python tools/restore_checkpoint.py путь\к\CP-1.0.zip
```
