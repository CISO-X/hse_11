# ДЗ 11 — Python для аналитиков ИБ: поиск негативных событий

В репозитории:

- `botsv1.json` — исходный набор логов (WinEventLog + DNS).
- `analyze_bots_logs.py` — скрипт анализа и визуализации.

## Что делает скрипт

1. Загружает и нормализует данные из `botsv1.json` с помощью `pandas`.
2. Делит логи на:
   - WinEventLog (Security),
   - DNS-логи (DNS).
3. Отмечает подозрительные события:
   - по EventCode для WinEventLog (4688, 4703, 4656),
   - по метке `suspicious` в `eventtype` для DNS.
4. Строит таблицу топ-10 подозрительных событий.
5. Визуализирует топ-10 с помощью `matplotlib`/`seaborn`.

## Запуск

```bash
pip install pandas matplotlib seaborn
python analyze_bots_logs.py
