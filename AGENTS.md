# AGENTS.md

Уся інформація про цей проєкт — архітектура, правила, рішення, відкриті задачі, баги й поточний статус — лежить у Memo: MCP-сервер `memo`, проєкт **#30 «simple-redis-cache»**.

- На початку роботи виклич `memo_structure` для проєкту 30, далі шукай потрібне через `memo_find`.
- Після кожної завершеної задачі оновлюй записи в Memo, а не MD-файли.
- Перед компактом контексту запиши статус задачею в кімнаті `compaction`; після компакту прочитай її й закрий.
- Якщо інструментів Memo немає, скажи про це користувачеві.

У репозиторії навмисно лишаються лише короткий `README.md`, цей файл, `CLAUDE.md` і `readme.txt` (WordPress-формат зі `Stable tag`, `Requires PHP` і changelog).

## Client data

This repository is public, or may become public. Never commit client-identifying
information:

- client or project names (use "a production store", not the real name)
- client hostnames — write `shop.test`, never `real-client.test`
- store statistics (product, order or customer counts)
- incident reports that name a client ("the batch CLI wiped ~777 term pairs of <client>")

This covers code, comments, tests, docs **and commit messages**. Internal notes that
need the real names belong in a private repo or in `.plans/`, never here.
