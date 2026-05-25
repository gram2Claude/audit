# AI Crawler Access Report: toolkeeper.io

**Дата анализа:** 25.05.2026
**Домен:** toolkeeper.io
**robots.txt:** Найден, корректен, явно дружелюбен к AI

---

## AI Visibility Score: **95/100** ✅ (Excellent)

Это один из наиболее открытых для AI robots.txt, что встречаются в аудитах. Включён даже редкий человекочитаемый текст-приветствие LLM. Минус 5 баллов — отсутствие `llms.txt` и `Content-Signal`-директивы.

### Разбивка по компонентам

| Компонент | Вес | Балл | Комментарий |
|---|---:|---:|---|
| Tier 1 (5 краулеров) разрешены | 50% | 50/50 | GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot — все ✓ |
| Tier 2 (5 краулеров) разрешены | 25% | 25/25 | Google-Extended, GoogleOther, Applebot-Extended, Amazonbot, FacebookBot — все ✓ |
| Нет «глухой» блокировки AI | 15% | 15/15 | `User-agent: *` имеет `Allow: /`, закрыты только служебные пути (/items, /admin, /users, /work, /storages…) |
| AI-файлы (sitemap + llms.txt) | 10% | 5/10 | sitemap.xml объявлен ✓; llms.txt отсутствует ✗ |

---

## Crawler Access Summary

| Краулер | Оператор | Уровень | Статус | Влияние |
|---|---|---:|---|---|
| **GPTBot** | OpenAI | 1 | ✅ Allowed | Контент попадает в ChatGPT Search (300M+ MAU) и используется для улучшения моделей |
| **OAI-SearchBot** | OpenAI | 1 | ✅ Allowed | Поисковый бот ChatGPT — только для живого поиска, без обучения |
| **ChatGPT-User** | OpenAI | 1 | ✅ Allowed | Пользователь может попросить ChatGPT открыть страницу — пройдёт |
| **ClaudeBot** | Anthropic | 1 | ✅ Allowed | Веб-поиск Claude и анализ страниц |
| **Claude-Web / Claude-User / Claude-SearchBot** | Anthropic | 1 | ✅ Allowed | Бонус: разрешены ВСЕ варианты Anthropic-ботов |
| **PerplexityBot** | Perplexity | 1 | ✅ Allowed | Главный «реферальный» AI-источник — всегда показывает ссылку на источник |
| **Google-Extended** | Google | 2 | ✅ Allowed | Контент используется для Gemini и AI Overviews |
| **GoogleOther** | Google | 2 | ✅ Allowed | Исследовательские/экспериментальные AI-фичи Google |
| **Applebot-Extended** | Apple | 2 | ✅ Allowed | Apple Intelligence на 2B+ устройств |
| **Amazonbot** | Amazon | 2 | ✅ Allowed | Голосовые ответы Alexa и AI-функции Amazon |
| **FacebookBot** | Meta | 2 | ✅ Allowed | Meta AI в Facebook/Instagram/WhatsApp |
| **Meta-ExternalAgent / Meta-ExternalFetcher** | Meta | 2 | ✅ Allowed | Бонус: полное покрытие экосистемы Meta |
| **CCBot** | Common Crawl | 3 | ✅ Allowed | Включение в датасет Common Crawl |
| **anthropic-ai** | Anthropic | 3 | ✅ Allowed | Тренировочный краулер Anthropic |
| **Bytespider** | ByteDance | 3 | ⚠️ Allowed | Разрешён — см. рекомендацию ниже |
| **cohere-ai** | Cohere | 3 | ✅ Allowed | Обучение моделей Cohere |

---

## Критические проблемы

**Нет.** Ни один из Tier 1 краулеров не заблокирован. Это редкость — обычно в подобных аудитах находится 1–3 блокировки.

---

## Рекомендации

### 1. Создать `/llms.txt` — ВЫСОКИЙ приоритет (быстрый выигрыш)

Сейчас `https://toolkeeper.io/llms.txt` отдаёт 200 с содержимым главной (soft-404). При такой открытости robots.txt отсутствие llms.txt выглядит несогласованно. Минимально достаточный вариант:

```
# Toolkeeper — облачный учёт ТМЦ и оборудования

> Toolkeeper — российский SaaS для учёта инструмента, оборудования и материальных
> ценностей. Используется в строительстве, клининге, гостиничном бизнесе,
> образовании и инжиниринге. 450+ внедрений в 57 городах.

## Документация
- [Главная](https://toolkeeper.io/): описание продукта и тарифов
- [Блог](https://toolkeeper.io/blog/index): статьи об учёте ТМЦ, инвентаризации, QR-маркировке
- [Карта сайта](https://toolkeeper.io/sitemap.xml)

## Контакты
- Email: sales@toolkeeper.io
- Телефон: +7 800 302-53-70
- Юр. лицо: ООО «Флэт Уайт»

## Политика использования контента
Контент блога и описание сервиса свободно доступны для цитирования
в ответах LLM с указанием ссылки на источник.
```

### 2. Добавить `Content-Signal`-директиву (IETF draft) — СРЕДНИЙ приоритет

`Content-Signal` — это новый IETF-черновик (`draft-romm-aipref-contentsignals`), который явно декларирует политику использования контента AI-системами. Текущая декларация Toolkeeper выражена прозой («приветствуем индексацию…») — её надо формализовать машиночитаемо.

Рекомендуемая строка в robots.txt:

```
Content-Signal: ai-train=yes, search=yes, ai-retrieval=yes, ai-personalization=yes
```

Расшифровка:
| Ключ | Значение | Смысл |
|---|---|---|
| `ai-train` | `yes` | Разрешено обучение AI-моделей |
| `search` | `yes` | Разрешено использование в AI-поиске |
| `ai-retrieval` | `yes` | Разрешён RAG (поиск-извлечение) в реальном времени |
| `ai-personalization` | `yes` | Разрешено использование для персонализации |

### 3. Решение по Bytespider — НИЗКИЙ приоритет

Bytespider (ByteDance) сейчас разрешён. Для российского рынка прямого профита от него мало, а нагрузка от ByteDance-краулеров обычно избыточна. Если в логах сервера видны частые/тяжёлые визиты Bytespider — стоит ограничить через `Crawl-delay: 10` или заблокировать.

```
User-agent: Bytespider
Crawl-delay: 10
```

### 4. Sitemap уже в robots.txt — оставить как есть ✅

`Sitemap: https://toolkeeper.io/sitemap.xml` объявлен корректно.

---

## Дополнительные технические находки

- **Meta Robots Tags:** не проверены постранично в этом проходе. Рекомендуется быстрый прогон 5–10 ключевых страниц на `<meta name="robots" content="noindex">` / `noai` / `noimageai`.
- **X-Robots-Tag HTTP-заголовки:** не проверены отдельно — рекомендуется проверить на `noai` / `noimageai`, особенно для PDF и медиа.
- **JavaScript rendering:** контент главной отдаётся SSR, AI-краулеры могут его прочитать без JS — отлично.
- **llms.txt:** ❌ отсутствует (см. рекомендацию №1).
- **sitemap.xml:** ✅ валиден, 21 URL, доступен AI-краулерам.
- **Host-директива:** `Host: https://toolkeeper.io` — корректно для Яндекса.

---

## Content Signals (IETF Draft)

**Статус:** Отсутствует

**Рекомендация:** Добавить `Content-Signal:` строку (см. п.2 выше). Спецификация: https://contentsignals.org/

---

## Итоговая интерпретация

**95/100 — выдающийся результат для технической открытости AI-краулерам.** На уровне robots.txt сделано всё, что нужно для попадания в ChatGPT, Claude, Perplexity, Gemini, Apple Intelligence и Meta AI. До 100 не хватает двух простых файлов/директив — `llms.txt` и `Content-Signal:`. Оба добавляются за час и закрывают вопрос полностью.

**Но важная оговорка:** открытый доступ — это *необходимое*, а не *достаточное* условие. Краулер придёт, прочитает страницу — и не найдёт ни schema.org, ни авторов, ни FAQ-блоков (см. отдельные отчёты по citability и schema). Открытая дверь без подготовленного контента даёт лишь часть эффекта.
