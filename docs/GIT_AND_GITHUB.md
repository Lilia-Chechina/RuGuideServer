# Git и GitHub для RuGuideServer

## Что выкладывать на GitHub

**На GitHub выкладывается весь проект — корневая папка `RuGuideServer`.**

В одном репозитории:
- `RuGuideServer/` — корень репо
  - `.gitignore`, `docker-compose.yml`, `docs/`, `RuGuideBackend/`
  - **Не в репо:** `.env`, `app.env` (секреты)

Итого: репозиторий = одна папка `RuGuideServer`. Коммитить всё, кроме того, что в `.gitignore`.

## Что не должно попадать на GitHub

- Секреты: `.env`, `app.env`
- В `RuGuideBackend/.gitignore`: `.build`, `Packages`, `DerivedData`, `xcuserdata`, `*.xcodeproj`, `.env`, `.env.*`

## Как организовать

1. `cd /Users/pearl.lilie/Desktop/Labs/RuGuideServer`
2. `git init` (если ещё не сделано)
3. `git add .` → `git status` (убедись, что .env и app.env не в списке)
4. `git commit -m "..."` → `git remote add origin <url>` → `git push -u origin main`

Опционально: завести `.env.example` (без паролей) и закоммитить — по нему видно, какие переменные нужны.
