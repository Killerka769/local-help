# Документация фронтенда Local Help

Операционный запуск, env, миграции и карта API — в корневом [`README.md`](../README.md). Здесь — как устроен UI, который писался отдельно от бэкенда.

| Файл | Содержание |
|---|---|
| [frontend-architecture.md](./frontend-architecture.md) | Папки, страницы, layout, связь с API, стейт, хуки, библиотеки |
| [frontend-styles.md](./frontend-styles.md) | SCSS-модули, цвета, брейкпоинты, как менять тему, костыли |
| [frontend-forms.md](./frontend-forms.md) | Все формы, валидация, how-to (страница / поле / модалка) |
| [frontend-pitfalls.md](./frontend-pitfalls.md) | Ограничения, TODO, сборка, чего в проекте нет |

Контекст: бэкенд — `app/api/**`, `lib/`, `prisma/`, `middleware.ts`. Фронт — `app/**/page.tsx`, `app/components/`, `hooks/`, `*.module.scss`. Почти все страницы — Client Components (`"use client"`). Данные с сервера идут через `fetch` на свои Route Handlers, не через Server Actions и не через tRPC.
