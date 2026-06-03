# n8n · Clone Viral Reels with HeyGen AI Avatar

n8n workflow, що бере віральний Instagram Reel, переписує його скрипт під свою нішу, генерує брендоване відео з AI-аватаром і автоматично постить у соцмережі. Це **стадія 2 (створення відео)** контент-конвеєра: вона стикується зі стадією 1 (аналіз конкурентів і болей ЦА — Reddit-монітор + скрейп віральних рілсів).

## Що робить (потік)

1. **Trigger** (Airtable) — новий URL рілса або запис зі статусом Approved.
2. **Download IG Reel** (Apify) — скрейпить рілс конкурента.
3. **Generate Script, Caption, Overlay** (OpenAI + Structured Output Parser) — переписує хук/скрипт/опис/оверлей під нішу. Цей промпт міняється під курс/персонажа.
4. **Create Avatar Video** (HeyGen API) — генерує відео з аватаром, з B-roll або без (гілка If Background).
5. **Wait / Check Status** — чекає, поки HeyGen дорендерить.
6. **Publish Everywhere** (Blotato) — постить у Instagram, Facebook, Pinterest, YouTube, LinkedIn, Twitter/X, TikTok, Threads, Bluesky (зайві платформи деактивуються в нодах).
7. **Log Error** (Airtable) — лог невдалих ранів.

## Сервіси / креденшали (треба свої)

| Сервіс | Навіщо | Нода |
|--------|--------|------|
| **Apify** | скрейп рілса | Download IG Reel |
| **OpenAI** | переписування скрипту | OpenAI Chat Model |
| **HeyGen** (paid API plan) | AI-аватар відео | Create Avatar Video / Get Avatar Video |
| **Blotato** | мультипостинг у 9 мереж | усі `[BLOTATO]` ноди |
| **Airtable** | БД рілсів + лог | Approved / Insert Draft / New Reel URL / Log Error |

## Налаштування

1. Увімкнути «Verified Community Nodes» в адмінці n8n, поставити ноди **Blotato** і **Apify**.
2. Створити Airtable-базу, вставити її URL у обидва Airtable-тригери (Base URL + Table URL).
3. У ноді **Setup** вписати свій `HeyGen_API`, `Avatar_ID`, `Voice_ID`.
4. У нодах підключити свої креденшали (OpenAI, Apify, Blotato, Airtable).
5. Підлаштувати промпт у «Generate Script…» під свою нішу. **Structured Output Parser не чіпати.**

> Оригінальний шаблон: Blotato «7 Clone Viral Reels with AI Avatar» — https://help.blotato.com/api/templates/7-clone-viral-reels-with-ai-avatar

## Безпека

`HeyGen_API` у ноді Setup у цьому файлі — **плейсхолдер** (`PASTE_YOUR_HEYGEN_API_KEY_HERE`). Реальний ключ ніколи не комітимо: вписуємо локально після імпорту workflow у n8n.
