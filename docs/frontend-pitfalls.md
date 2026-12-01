# Ограничения, TODO, сборка, чего в проекте нет

## 1. Сложные и неоптимальные места

### Дубли типов и форматтеров

Интерфейс заявки скопирован в `useFeed`, `useRequests`, `useMyRequests`, `profile/page.tsx`, `requests/[id]/page.tsx`. `formatDate` / `formatBudget` / `getDeadlineText` живут в `feed/page.tsx` и заново в NotificationBell, карточках профиля. Правка формата даты = несколько файлов.

### Два клиента профиля

`useAuth` и `useProfile` оба делают GET `/api/profile` с разными queryKey. Имеет смысл оставить `useAuth` как источник user, а `useProfile` только для `updateProfile`.

### Гигантские страницы

- `app/admin/page.tsx` — ~1000 строк, все табы, модалки бана, смена роли, город-реквесты. Рефактор: вынести таб в `app/admin/components/`, не меняя API.
- `app/requests/[id]/page.tsx` — просмотр + edit + отклик + список офферов + закрытие + отзыв.
- `app/profile/page.tsx` — шапка, форма, вкладки заявок/откликов/отзывов.

### Мёртвый код

| Что | Путь |
|---|---|
| EmailWarning | `app/components/EmailWarning/` — не импортирован; текст про восстановление по почте устарел |
| ChangePasswordModal | `app/components/ChangePasswordModal/` — settings рисует свою модалку; баг `isLoading` при раннем return |
| `Image` import | `app/components/layout/Header/Header.tsx` |
| `/offers` | `app/offers/page.tsx` только redirect; `app/offers/page.module.scss` мёртвый |
| Footer advertising | закомментированный Link |
| `useRequests` GET | страница «создать» использует только `createRequest`, но хук всё равно при монтировании бьёт `GET /api/requests` |

### Избранное на ленте

`FavoriteButton` → `useFavorites` грузит весь список, чтобы проверить одну звезду. На `/feed` с 12 карточками это один запрос, но ответ растёт линейно.

### `alert()` как UX

Login, register, new request, часть admin. В админке ещё `alert` на ошибки удаления. Замены на тосты нет — если добавишь библиотеку, придётся пройтись по всем `alert(`.

### PasswordInput завязан на RHF

Проп `register: any` и `{...register(id)}`. В settings/смене пароля его нет — там голые input. Унифицировать не обязательно.

### Баг usePhoneMask vs 11 цифр

Маска всегда рисует `+7` + 10 цифр. `getRawValue`: если в value уже есть 7 (из `+7`), вернёт 11 цифр. Логика «startsWith 8» почти не срабатывает, потому что форматирование выкидывает ведущую 7/8 из хвоста. Для Дагестана ок. Не используй маску для городских номеров без кода.

### Клиент слабее сервера

Zod на new request не знает про мат и телефоны. Пользователь видит красную кнопку «Опубликовать», потом `alert` с серверным текстом. Это нормально, но при отладке смотри Network, не только подсказки под полем.

### Опечатка файла стилей

`app/requests/Requsts.module.scss` — переименовывать только вместе с импортом в `app/requests/page.tsx`.

## 2. Захардкоженные данные

| Что | Где | Заменить когда |
|---|---|---|
| Цены рекламы, «1000 активных пользователей» | `app/advertising/page.tsx` | если вообще откроете рекламу |
| Причины жалоб | `ComplaintButton.tsx` `REASON_OPTIONS` | новые категории модерации |
| Сроки 3 / 7 / 30 | select'ы формы заявки, фильтр ленты, API | новый слот срока = везде + формула `expiresAt` |
| Дедлайн-emoji 🔥🟢🔵 | `FeedCard.tsx` | редизайн |
| Логотип «LH» | Header | когда будет картинка |
| Плейсхолдер оператора `[ФИО/ИП]` | `app/privacy/page.tsx` | юр. лицо |
| Маркетинговые тексты лендинга | `app/page.tsx` | живые цифры, не выдумывать |
| `http://localhost:3000` fallback | `lib/jwt.ts` `getSiteUrl` | на проде должен быть VERCEL_URL или SITE_URL |

Мок-API и json-fixtures нет. Города только из БД (seed).

## 3. Сборка и линтер

Команды:

```powershell
npx tsc --noEmit    # должен быть 0
npm run lint        # eslint .  — сейчас падает
npm run build       # prisma generate && next build
```

`package.json` `"lint": "eslint ."`. В Next 16 `next lint` воспринимает `lint` как каталог — поэтому скрипт не `next lint`.

Линтер: порядка **112 проблем (42 error, 70 warning)** — в основном `@typescript-eslint/no-explicit-any` и unused. **Build их не блокирует.** Падать на CI, если включишь eslint в pipeline, будет. Не чисти пачкой «any» в админке без нужды: это не красная линия.

TypeScript `strict: true`. Частые грабли:

- `error: any` в catch — так везде.
- `params: Promise<{ id: string }>` — Next 16. Не возвращай к синхронному `params`.
- Prisma client после смены schema: `npx prisma generate`, иначе tsc не видит поля (`district` в API — это JSON, в Prisma колонка всё ещё `address`).

Build на Vercel: `vercel.json` `prisma generate && next build`. Без `DATABASE_URL` generate ок, но sitemap/layout, которые ходят в БД, должны ловить ошибки (sitemap ловит). `middleware` в Next 16 пишет warning «use proxy instead» — на работу не влияет.

Картинки: не переводи аватар на `next/image`, пока `remotePatterns` пустой.

## 4. Специфический функционал — проверка по факту репозитория

### Корзина, заказ, оплата, СБП

**Нет.** Нет localStorage-корзины, Zustand, веса, помола, эквайринга. Деньги только «на месте», это текст оферты. Заказы в БД — это заявки `Request` + отклики `Offer`, не shop checkout.

### Запись / бронь / доставка / Telegram-бот

**Нет.** «Заявка» = соседская помощь, не запись к врачу. Уведомления — таблица `Notification` + колокольчик, не Telegram-бот и не почта. Рекламная форма пишет в `AdvertisingRequest`. Запрос города — `CityRequest`. Жалобы — `Complaint`. Всё в Postgres.

### Поиск, фильтры, каталог

Каталога товаров нет. Лента: `app/feed/page.tsx` + `hooks/useFeed.ts`.

Фильтры в query string API (`GET /api/feed`):

- `search` — `title`/`description` contains, debounce 500 мс (`useDebounce`)
- `deadline` — 3 / 7 / 30 / all
- `budgetMin` / `budgetMax`
- `sortBy` — `date` \| `budget_asc` \| `budget_desc`
- `city` — id города; у залогиненного по умолчанию его `cityId`
- пагинация `page`, `limit` (клиент 12, сервер max 50)

Живой поиск = перерисовка `queryKey` после debounce, не отдельный endpoint. Пустая выдача: текст «В вашем районе пока тихо» + кнопка `/requests/new`, не «Ничего не найдено».

### PWA и медиа

- Манифест объявлен в metadata, файла `public/manifest.json` **нет**
- Service worker нет
- Кнопки Install нет
- Аватары — URL в профиле, `<img>`
- Загрузки в `/uploads` нет
- `next.config.ts` `images.remotePatterns: []`

### Аналитика и плавающие кнопки

Яндекс.Метрики, GA, виджета WhatsApp **нет**. «Соцсети» в футере — две SVG, обе ведут на `supportHref()` (почта или t.me из env). Отдельной плавающей кнопки телефона нет.

WhatsApp как канал продукта — после approve стороны звонят по номеру из JSON, не через wa.me в UI. Ссылки wa.me в тексте заявок **блокируются** фильтром контактов.

## 5. На что смотреть, если «фронт сломался», а API живой

1. 401 на `/api/profile` в Header → cookie нет или `sessionVersion` разъехался (смена пароля, бан, logout-all).
2. Форма 400 с текстом про контакты/мат — смотри `utils/badWords.ts`, не Zod.
3. Лента пустая у гостя — нет `city` в query, API отдаёт все города; у юзера без заявок в его городе CTA это норма.
4. После создания заявки её нет в ленте — `expiresAt` / status, или фильтр города.
5. Телефон «не показывается» — сначала Network JSON. Если в JSON `null`, это защита, не CSS.
6. Админка «Доступ запрещён» — роль в БД USER, перелогиниться после SQL.
7. Колокольчик врёт — до 60 с poll; или смотри `unreadCount` в ответе GET `/api/notifications`, не считай по текущей странице (это уже починено в хуке).

## 6. Что не надо прикручивать «как в типичном лендинге»

Корневой README запрещает: чат, SMS, карты, PWA, Redis, комиссии, Resend до домена, публичный точный адрес. Фронт под это не готовился: нет слотов под карту, нет store корзины, нет layout без Header для «приложения». Если появится оплата — это новый домен задачи, не «добавить кнопку в FeedCard».
