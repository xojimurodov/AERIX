# Политика конфиденциальности AERIX AI

*Действует с 28 декабря 2026 г. Разработчик: AVEN GROUP.*
*English version below.*

AERIX — голосовой ассистент, который работает на вашем компьютере с Windows. Здесь коротко и честно описано, какие данные он использует, куда они уходят и как их удалить.

## Коротко

- AERIX постоянно слушает микрофон, но **проверяет, позвали ли его, прямо на вашем компьютере**. Пока вы не сказали «Эйрикс», не нажали кнопку микрофона или горячую клавишу, звук никуда не отправляется.
- Ваш запрос (голос или текст) отправляется в облачный ИИ, чтобы получить ответ. **Сервер AERIX не сохраняет ни голос, ни тексты.**
- История разговоров и то, что AERIX о вас запомнил, хранятся **только на вашем компьютере и зашифрованы**.
- Мы не продаём данные, не показываем рекламу и не используем данные для слежки.

## Что уходит с компьютера и куда

| Что | Когда | Куда |
|---|---|---|
| Запись вашей фразы (несколько секунд звука) | Только когда вы обратились к AERIX: назвали по имени, нажали микрофон или горячую клавишу, либо продолжили разговор в течение нескольких секунд после его ответа | Распознавание речи Groq, через сервер AERIX |
| Текст запроса, несколько последних реплик разговора и факты, которые AERIX о вас запомнил | Когда нужен ответ ИИ | ИИ Groq; если Groq перегружен — Google Gemini; через сервер AERIX |
| Снимок экрана | Только если вы просите: «что на экране», «что за ошибка» | ИИ Groq, через сервер AERIX |
| Скопированный текст (буфер обмена) | Только если вы просите: «переведи, что я скопировал» | ИИ Groq, через сервер AERIX |
| Фото, кадры и звук видео, текст файлов | Только если вы сами отправили их в чат | ИИ Groq (если он перегружен — Google Gemini), через сервер AERIX |
| Название монеты или валютной пары | Когда нужны цены, график, уведомление о цене, тренажёр или демо-счёт | Binance и Coinbase (публичные цены, без вашего счёта); они видят ваш IP-адрес |
| Запрос календаря экономических новостей (без ваших данных) | Для утреннего плана и напоминаний о новостях | Forex Factory (faireconomy.media); он видит ваш IP-адрес |
| Текст сообщений Telegram | Только если вы просите прочитать или отправить сообщения | Telegram; прочитанный текст может уйти в ИИ, чтобы ответить вам |
| Случайный номер устройства и номер версии | При каждом запросе к серверу AERIX | Сервер AERIX (Cloudflare), для дневного лимита |
| Проверка обновлений | При запуске и раз в день | GitHub |
| Загрузка голоса (один раз, около 300 МБ; ваши данные не передаются) | При первом ответе | python.org, pytorch.org, pypi.org, silero.ai |

Если вы указали собственный ключ Groq, запросы идут в Groq напрямую, минуя сервер AERIX.

## Что хранит сервер AERIX

Сервер работает на Cloudflare и нужен, чтобы вам не требовались собственные ключи. Он передаёт запрос в Groq или Gemini и возвращает ответ. **Содержимое запросов, звук и ответы он не сохраняет.**

Для бесплатного дневного лимита он хранит только счётчики:

- случайный номер устройства, который AERIX создал при установке (он не связан с вашим именем, почтой или аккаунтом), и число запросов за день;
- хеш IP-адреса вместе с датой (сам IP-адрес не хранится) и число запросов за день.

Счётчики старше двух дней удаляются автоматически каждый день.

## Что хранится на вашем компьютере

- **История разговоров и запомненные факты** зашифрованы средствами Windows (DPAPI). Прочитать их может только ваша учётная запись Windows на этом компьютере.
- **Заметки** и **файлы в «Облаке»** лежат обычными файлами в папке AERIX, без шифрования. «Облако» — это полка на вашем компьютере: в интернет файлы не загружаются, пока вы сами не спросите о файле в чате.
- **Ключи** (Groq, Telegram api_hash) тоже зашифрованы.
- **Вход в Telegram.** Файл сессии хранится в папке AERIX и никуда не передаётся. Он даёт доступ к вашему аккаунту, поэтому не пересылайте эту папку никому.
- **Журнал работы** в обычной версии записывает только события («получена фраза», «открыто приложение») без того, что вы сказали, без имён и путей к файлам.
- **Голос AERIX** синтезируется прямо на компьютере, без интернета. Голос Ксении — модель [Silero](https://github.com/snakers4/silero-models) (лицензия CC BY-NC-SA 4.0); AERIX скачивает её с официального сайта и проверяет каждый файл.

Папки с данными: `%AppData%\AERIX` и `%LocalAppData%\AERIX`.

## Сторонние сервисы

Ваш запрос обрабатывают сервисы со своими правилами:
[Groq](https://groq.com/privacy-policy/), [Google Gemini API](https://ai.google.dev/gemini-api/terms), [Cloudflare](https://www.cloudflare.com/privacypolicy/), [Telegram](https://telegram.org/privacy), [GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

## Как удалить данные

- **История:** вкладка «История» → «Очистить», или выключите «Сохранять историю».
- **Заметки и облако:** кнопка с корзиной у заметки или файла (файл попадёт в Корзину Windows).
- **Память:** скажите «Эйрикс, забудь всё».
- **Telegram:** Настройки → «Выйти».
- **Всё сразу:** удалите AERIX через «Параметры Windows → Приложения», затем удалите папки `%AppData%\AERIX` и `%LocalAppData%\AERIX`.

## Тестовая версия

Сейчас AERIX — бесплатная тестовая версия. Сообщения об ошибках и вопросы о данных принимаются в [Issues](https://github.com/xojimurodov/AERIX/issues) репозитория. Если правила изменятся, новая версия появится на этой странице.

---

# AERIX AI Privacy Policy

*Effective December 28, 2026. Developer: AVEN GROUP.*

- AERIX listens to the microphone all the time, but **checks whether it was called on your PC**. Audio leaves the PC only after you say "AERIX", press the microphone button or hotkey, or keep talking within a few seconds of its answer.
- Your request (a short recording or text), the last few turns of the conversation and the facts AERIX remembers about you are sent to the AI (Groq; Google Gemini as a backup) through the AERIX server. A screenshot or the clipboard text is sent only when you ask about them; photos, video frames and sound, and texts of files only when you put them into the chat. **The AERIX server does not store audio, requests or answers.** With your own Groq key, requests go to Groq directly.
- For the free daily limit the server keeps only a random device ID (not linked to your identity), a hash of the IP address with the date (never the address itself) and request counts. Counts older than two days are deleted daily.
- Conversation history, remembered facts and keys are stored only on your PC, encrypted with Windows DPAPI. The Telegram session stays on your PC. The log in release builds contains no speech, names or file paths. Speech synthesis runs offline: the voice (Xenia, a [Silero](https://github.com/snakers4/silero-models) model, CC BY-NC-SA 4.0) and its runtime are downloaded once from python.org, pytorch.org, pypi.org and silero.ai, each file checked against its checksum.
- Notes and the files on the "Cloud" shelf are kept as ordinary, unencrypted files on your PC; the shelf uploads nothing unless you ask about a file in the chat.
- Prices come from Binance and Coinbase and the news calendar from Forex Factory (faireconomy.media): they see your IP address and the coin asked for, nothing else.
- No data is sold, used for ads or for tracking.
- To delete: History → Clear; "AERIX, forget everything"; Settings → Log out of Telegram; uninstall AERIX and delete `%AppData%\AERIX` and `%LocalAppData%\AERIX`.
- Questions: [Issues](https://github.com/xojimurodov/AERIX/issues).
