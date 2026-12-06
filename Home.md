# Local LLM benchmarks

Вики — точка входа: выводы, рецепты и навигация. Все цифры, трейсы прогонов и скрипты лежат в
[репозитории](https://github.com/semenoffalex/local-llm-benchmarks).

## Машины и наборы

| Машина | Что считалось | Где смотреть |
|---|---|---|
| MacBook Air M2, 24 ГБ | SMAB в двух кампаниях: сравнение рантаймов и поиск оркестратора (38 прогонов, 6 движков, 15+ моделей) | [smab/m2-24gb](https://github.com/semenoffalex/local-llm-benchmarks/tree/main/smab/m2-24gb) |
| RTX 4070 Ti SUPER, 16 ГБ | DS-1000, SMAB (7 моделей), MCP-Atlas | [ds1000](https://github.com/semenoffalex/local-llm-benchmarks/tree/main/ds1000), [smab](https://github.com/semenoffalex/local-llm-benchmarks/tree/main/smab), [mcp-atlas](https://github.com/semenoffalex/local-llm-benchmarks/tree/main/mcp-atlas) |

## Итог: что брать на Apple Silicon

**Оркестратор для агентских вызовов инструментов:** Gemma 4 E2B (QAT, UD-Q4_K_XL) на llama.cpp с
MTP-драфтом `n_max=2` — **97.6% SMAB, 61 t/s декода, 56 с на прогон**. Режим максимума качества —
тот же сервер с `--reasoning-budget 256` (**99.2%**, ~10 минут).
Подробно: [FINAL-REPORT.md](https://github.com/semenoffalex/local-llm-benchmarks/blob/main/smab/m2-24gb/FINAL-REPORT.md).

### Рецепты, которые дали прирост

| Рецепт | Выигрыш | Разбор |
|---|---|---|
| MTP-драфт `mtp-gemma-4-E2B-it.gguf` (59 МБ) | **+16%** декода, качество не меняется | [MTT-MTP.md](https://github.com/semenoffalex/local-llm-benchmarks/blob/main/recipes/MTT-MTP.md) |
| Глубина драфта `n_max=2` вместо 3 | **+8%** (третья позиция принимается в 37% случаев) | там же |
| Бюджет мышления `--reasoning-budget 256` | **+1.6 пункта** Overall и меньше токенов, чем без бюджета | [REASONING-BUDGET.md](https://github.com/semenoffalex/local-llm-benchmarks/blob/main/recipes/REASONING-BUDGET.md) |
| QAT-квант вместо обычного 4-битного | **+4.5 пункта** (97.6% против 93.1%) | [FINAL-REPORT.md](https://github.com/semenoffalex/local-llm-benchmarks/blob/main/smab/m2-24gb/FINAL-REPORT.md) |

### Что не сработало (проверено, не повторять)

- **Ollama MLX+MTP** («до 90% быстрее»): 17–23 t/s против 48–61 у llama.cpp — nvfp4 на M2 не
  аппаратный, тег 7.5 ГБ вместо 2.62
- **DSpark** для MiniCPM5: `only supports CUDA, NPU or XPU`
- **Эксперты MoE на CPU** (`-cmoe`): 9.3 против 10.6 t/s
- **KV `q8_0`** на M2 Air: медленнее FP16 (15.5 против 19.5 t/s)
- **`--threads-batch 8`**: вешает 32K-префилл
- **MiniCPM5-15B-A2.5B** как оркестратор: 96.9–97.0% при 5.5–10.6 мин — Metal выжимает лишь 24%
  шины на gather экспертов

## Команда запуска победителя

```bash
harness/start_e2b_optimal.sh                      # 97.6%, 61 t/s
REASONING_BUDGET=256 harness/start_e2b_optimal.sh # 99.2%, режим качества
```

Мышление для OpenAI-совместимых запросов гасится в теле:
`"chat_template_kwargs": {"enable_thinking": false}`.

## Навигация по репозиторию

| Папка | Что внутри |
|---|---|
| [engines/](https://github.com/semenoffalex/local-llm-benchmarks/tree/main/engines) | разборы движков: SGLang/MLX, mistral.rs, Ollama, AX Engine, MoE на Metal — что ломается и почему |
| [recipes/](https://github.com/semenoffalex/local-llm-benchmarks/tree/main/recipes) | переносимые рецепты и правила, включая проверку внешних советов |
| [harness/](https://github.com/semenoffalex/local-llm-benchmarks/tree/main/harness) | скрипты запуска, замеров префилла/декода, A/B и харнесс |
| [smab/](https://github.com/semenoffalex/local-llm-benchmarks/tree/main/smab) | результаты SMAB: RTX 16 ГБ и M2 24 ГБ отдельно, `summary.csv` |
| [habr-post/](https://github.com/semenoffalex/local-llm-benchmarks/tree/main/habr-post) | статья «Gemma 4 на M2: сравнение бэкендов» |

## Методические правила

1. На безвентиляторном корпусе абсолютные t/s — нижняя оценка: одна и та же команда давала
   51 → 15.5 t/s. Сравнивать только попеременно, в одном состоянии машины.
2. Расхождение stdout и JSON — признак порчи прогона (два скрипта с `pkill` убили замеры друг
   друга). Перед серией: `pgrep -fl "smab run"`.
3. Спекуляция не может испортить качество: драфт предлагает, основная модель проверяет.
4. Цифры разных машин не сравнивать — только `Overall` и только с оговоркой о железе.
