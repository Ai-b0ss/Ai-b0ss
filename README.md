# Игорь Глуховский

**AI-продукты · LLM / ML-интеграции · техническое руководство**

Создаю AI-системы от идеи до работающего продукта: определяю требования, проектирую и реализую архитектуру, соединяю модели с приложениями и API, проверяю результат на реальных устройствах. Разрабатываю с AI-инструментами и отвечаю за качество конечного решения.

Руководил командами на хакатонах и кейс-чемпионатах **МИФИ, ВШЭ, МИСИС, МФТИ, Островка и «ИИКузницы»**. Учусь на бизнес-информатике в **МИСИС**.

**[Портфолио](https://i99er-igor-portfolio.static.hf.space/)** · **[Подробные кейсы](https://i99er-igor-portfolio.static.hf.space/cases.html)** · **[Telegram](https://t.me/fff6pm)**

---

## Избранные проекты

| Продукт | Что реализовано |
| :--- | :--- |
| **[Цифровой механик](https://github.com/Ai-b0ss/digital-mechanic)** | AI-агент и веб-приложение диагностики ДВС коммерческого транспорта (команда ITAM, «ИИКузница»): разбор ответов ML API, поиск BM25+ с блокировкой по модели двигателя и постраничными ссылками PDF (офлайн-индексация **6 руководств ЯМЗ/ЗМЗ, 1 743 стр.**), детерминированный верификатор, честный отказ `INSUFFICIENT_EVIDENCE` и FSM из 16 состояний для оформления заявок в ТОиР только после подтверждения механика (`0` автоповторов). FastAPI, SQLite WAL, Docker Compose, **419 pytest** и Playwright E2E в CI. |
| **[Нейростенографист](https://github.com/Ai-b0ss/nuclear-neurostenographer)** | Полностью локальное Android-приложение для распознавания речи, разделения говорящих и создания стенограмм с таймкодами. GigaAM, Nemotron, Silero, FDDT, ONNX/INT8. **5,77% WER** на трёхголосом тесте на HONOR; медианная задержка живой расшифровки — **1,4 с**. |
| **[Цех.Знания](https://github.com/Ai-b0ss/manufacturing-ai)** | Локальный прототип поиска по инженерным документам, проверки цепочки редакций, извещений и PDF/STEP-свидетельств (выноски PDF, аналитические поверхности STEP). SQLite FTS5, OCR и локальная генерация через `llama.cpp` с проверкой цитат; прототип защищённого контура v0.6 (PostgreSQL RLS, Keycloak OIDC, Qdrant). **93 Python-теста** и **18 JS-проверок** в CI. |
| **[TravelTech](https://github.com/Ai-b0ss/traveltech-public)** | AI-планировщик поездок (О! Хакатон, Островок): один запрос на естественном языке, **19 источников данных и API** в архитектуре (в публичном снимке — LiteAPI sandbox и офлайн-режим), подбор маршрутов, отелей и бюджета, предпросмотр и версионирование поездки в SQLite. |
| **[Музейный компас](https://github.com/Ai-b0ss/code-with-purpose-2-2026)** | VK-бот и веб-анкета на основе LLM для отбора волонтёров Государственного исторического музея (ВШЭ): до 3 уточняющих вопросов, оценка по 5 критериям с серверной проверкой цитат, кабинет куратора, идемпотентная синхронизация SQLite + Google Sheets. **12 баллов IT-экспертов ВШЭ — максимум в кейсе.** |
| **[Ателье](https://github.com/Ai-b0ss/atelier-telegram-shop)** | Telegram Mini App и бот с каталогом, индивидуальным пошивом, версиями смет, атомарным резервированием остатков, админ-панелью и Excel-отчётами. Cloudflare Workers + D1, outbox-доставка уведомлений, резервное копирование и восстановление (**48 Python-тестов** и Node-тесты Worker). |

## Инфраструктура для AI-агентов

| Система | Что реализовано |
| :--- | :--- |
| **[Windows Bridge v3](https://github.com/Ai-b0ss/windows-bridge-core)** | Переносной локальный мост (`v2026.11.27-full-core`), подключающий AI-агента к Windows-ПК на `127.0.0.1`: zero-drop передача WinSock-сокета, SHA-верифицированный холодный откат, Skill-first согласие и пооконные права, работа с Chrome владельца через расширение Playwright без перехвата мыши, Cloudflare FlightController MCP и приватный GitHub-транспорт. **555+ Python-тестов** и Node-тесты в CI. |
| **[Linux Bridge v3](https://github.com/Ai-b0ss/linux-bridge-core)** | Автономный мост для Linux (VPS или ПК за NAT) на чистом Python 3.10+ stdlib без внешних pip-зависимостей: **42 операции** (система и шелл — 12, файлы — 12, встроенный WebSocket + Chromium CDP — 18) и Cloudflare Worker для подключения MCP-клиентов без белого IP. |
| **[Moodle Bridge](https://github.com/Ai-b0ss/misis-moodle-bridge-public)** | Read-only Python-клиент и мультимодальный индексатор для учебного портала МИСИС (`newlms.misis.ru`): API курсов, заданий, оценок и дедупликация дедлайнов с изоляцией ACL, fail-closed URL Guard, авторизация Windows DPAPI, локальный SQLite FTS5-индекс со стеммингом, пагинированный разбор PDF/DOCX/PPTX/XLSX, OCR и самодиагностика `moodle_doctor.py`. **196 офлайн-тестов** и аудит утечек в CI. |

**Другой прикладной инструмент:** [ChatGPT Conversation Availability Guard](https://github.com/Ai-b0ss/chatgpt-429-conversation-recovery) — расширение Chrome (`v0.9.4`) для восстановления чтения переписок при временных ошибках HTTP 429/502/503/504 с мультиплексированием React 18, Web Locks между вкладками и **29 регрессионными проверками**.

## Как работаю

**Продукт и команда:** исследования, требования, приоритизация, декомпозиция, распределение задач, защита решений.

**Архитектура и интеграции:** AI-агенты, RAG (BM25+ / FTS5), MCP / tool calling, REST API, Chromium CDP, Python, JavaScript, FastAPI, Cloudflare Workers / D1, SQLite, Docker Compose.

**Качество и релизы:** GitHub Projects / Issues / PR, GitHub Actions, сборки, интеграционные и Playwright E2E-тесты, воспроизводимые испытания на Android, Windows и Linux.

---

**Открыт к стажировкам и проектной работе в AI-продуктах, LLM-интеграциях и техническом руководстве.** [Связаться в Telegram](https://t.me/fff6pm).

<sub>English: AI product builder and hackathon team lead. Building LLM/ML-powered applications, grounded RAG agents, and cross-platform agent infrastructure with AI-assisted development, measurable testing, and real-device validation. [Portfolio](https://i99er-igor-portfolio.static.hf.space/).</sub>
