# Архитектура фронтенда

Алиас `@/` указывает на корень репозитория (`tsconfig.json` → `"@/*": ["./*"]`). Папки `src/`, `types/`, `styles/` **нет**.

## 1. Дерево (фронт + точки стыка с бэкендом)

```
local-help/
  app/
    layout.tsx                 корневой layout: Header + {children} + Footer
    providers.tsx              QueryClientProvider (TanStack Query v5)
    globals.scss               reset, шрифт, $primary — НЕ импортируется модулями
    page.tsx                   главная (лендинг), форма «запросить город»
    page.module.scss
    sitemap.ts / robots.ts     SEO, не UI
    feed/page.tsx              публичная лента + фильтры
    login/page.tsx
    register/page.tsx
    forgot-password/page.tsx   текст «пишите в поддержку», формы нет
    reset-password/page.tsx    форма по ?token= (выдаёт SUPER_ADMIN)
    verify-email/page.tsx      читает ?token=, дергает GET /api/user/verify-email
    requests/page.tsx          «мои заявки»
    requests/new/page.tsx      создание заявки
    requests/[id]/page.tsx     карточка: просмотр, edit, отклик, закрытие
    requests/[id]/layout.tsx   generateMetadata для OG
    offers/page.tsx            redirect → /profile/offers
    offers/[id]/page.tsx       карточка отклика
    profile/page.tsx           свой профиль + редактирование
    profile/[id]/page.tsx      чужой профиль
    profile/[id]/layout.tsx    OG чужого профиля
    profile/offers/page.tsx    мои отклики
    profile/favorites/page.tsx
    profile/notifications/page.tsx
    settings/page.tsx          пароль, logout-all, email, экспорт, удаление
    settings/layout.tsx        только metadata title
    admin/page.tsx             вся админка на одной странице (табы)
    admin/users/[id]/page.tsx  карточка пользователя (SUPER_ADMIN)
    how-it-works/ faq/ terms/ privacy/
    blocked/page.tsx
    advertising/page.tsx       заявка на рекламу (не рекламировать)
    components/                общие UI-компоненты (см. ниже)
    api/                       бэкенд, фронт сюда только fetch'ит
  hooks/                       клиентские обёртки над /api/*
  lib/                         серверные хелперы (фронт импортирует только часть)
  utils/                       валидация телефона и мат/контакты (сервер + типы)
  middleware.ts                защита роутов до рендера страницы
  public/favicon.ico           единственный файл в public/
```

Нет: `pages/` (Pages Router), Tailwind, shadcn, Zustand, Redux, Context (кроме QueryClient), toast-библиотеки, `next/font`.

## 2. Layout и навигация

`app/layout.tsx` оборачивает **все** страницы:

```tsx
<Providers>
  <Header />
  {children}
  <Footer />
</Providers>
```

Header и Footer есть везде, включая `/login`, `/admin`, `/blocked`. Отдельного сайдбара нет. Навигация — ссылки в `app/components/layout/Header/Header.tsx`.

Десктоп (≥768px): Лента, Мои отклики, Мои заявки, колокольчик, имя/аватар → `/profile`. Если `user.role` ADMIN или SUPER_ADMIN — ссылка «Админ-панель». Гость видит только «Войти».

Мобильно: бургер, то же меню + кнопка «Выйти». Регистрация в бургере есть, в десктоп-нав — нет (гость идёт на `/login`, оттуда на `/register`).

Footer (`app/components/layout/Footer/Footer.tsx`): как это работает, FAQ, terms, privacy, контакт из `lib/support.ts`. Ссылка на `/advertising` закомментирована.

Чтобы страница попала в тот же chrome — достаточно положить `app/<маршрут>/page.tsx`. Header править только если нужна новая ссылка в меню.

Nested layouts:

| Файл | Зачем |
|---|---|
| `app/settings/layout.tsx` | `metadata.title = "Настройки"`, UI не меняет |
| `app/requests/[id]/layout.tsx` | OG: title заявки, description = город + район + текст |
| `app/profile/[id]/layout.tsx` | OG чужого профиля, url через `getSiteUrl()` |

Почти все `page.tsx` — `"use client"`. Исключения: `app/offers/page.tsx` (серверный `redirect`), layout'ы, `sitemap.ts`, `robots.ts`. Корневой `layout.tsx` — Server Component, внутри него клиентские Header/Footer.

## 3. Общие компоненты vs страничные

Все переиспользуемые лежат в `app/components/`. Страница **не** выносит свою вёрстку в папку страницы как компонент — разметка живёт в `page.tsx`, стили рядом (`page.module.scss` или опечатка `Requsts.module.scss`).

### Общие (`app/components/`)

| Компонент | Путь | Где используется | Заметка |
|---|---|---|---|
| Header | `layout/Header/Header.tsx` | корневой layout | `useAuth`, бургер, роль |
| NotificationBell | `layout/Header/NotificationBell/NotificationBell.tsx` | только Header | дропдаун, `useNotifications` |
| Footer | `layout/Footer/Footer.tsx` | корневой layout | |
| FeedCard | `FeedCard/FeedCard.tsx` | `app/feed/page.tsx` | `memo`, клик → `/requests/:id` |
| FavoriteButton | `FavoriteButton/FavoriteButton.tsx` | FeedCard | скрыт гостю и автору заявки |
| PasswordInput | `PasswordInput/PasswordInput.tsx` | login, register | глаз, `register` из RHF, `id` = имя поля |
| ComplaintButton | `ComplaintButton/ComplaintButton.tsx` | карточка заявки, чужой профиль | модалка внутри |
| ReviewModal | `ReviewModal/ReviewModal.tsx` | `requests/[id]`, `offers/[id]` | создание отзыва |
| EditReviewModal | `EditReviewModal/EditReviewModal.tsx` | `profile/page.tsx` | правка своего отзыва |

### Написаны, но никуда не подключены

| Компонент | Путь | Что делает |
|---|---|---|
| EmailWarning | `EmailWarning/EmailWarning.tsx` | баннер «подтвердите email». Текст врёт: почта не восстанавливает пароль |
| ChangePasswordModal | `ChangePasswordModal/ChangePasswordModal.tsx` | дубль смены пароля. Рабочая копия — инлайн в `settings/page.tsx` |

Не импортируй EmailWarning, пока не поправишь текст. ChangePasswordModal можно подключить вместо инлайна в settings, но сейчас это мёртвый код.

### Страничные «компоненты»

Админка (`app/admin/page.tsx`, ~1000 строк) — табы пользователи / заявки / отклики / жалобы / заявки на города / логи. Не разбита на компоненты. Карточка юзера — отдельный маршрут `app/admin/users/[id]/page.tsx`.

## 4. Типы и схемы

Папки `types/` нет. Интерфейсы объявлены **в том файле, где нужны**, и **дублируются**.

Примеры одного и того же «Request» в разных местах:

- `hooks/useFeed.ts` → `FeedRequest` (`district`, без `address`)
- `hooks/useRequests.ts` → `Request` (`district?` и устаревший `address?`)
- `hooks/useMyRequests.ts` → свой `Request`
- `app/profile/page.tsx` → свой `Request` / `Offer`
- `app/requests/[id]/page.tsx` → локальные типы ответа API
- `hooks/useAdminUsers.ts` экспортирует `AdminUser` — единственный тип, который шарится импортом в `admin/page.tsx`

Zod-схемы **только внутри страниц**, не в `lib/`:

- `app/login/page.tsx` → `loginSchema`
- `app/register/page.tsx` → `registerSchema`
- `app/requests/new/page.tsx` → `requestSchema`
- `app/profile/page.tsx` → `profileSchema`

Сервер **не использует** эти zod-схемы. Повторная проверка: `isValidText` / `isValidName` (`utils/badWords.ts`), `districtError` (`lib/district.ts`), `validatePassword` (`lib/password.ts`), `isValidPhone` (`utils/phoneValidation.ts`). Клиентская схема слабее серверной (на клиенте нет фильтра мата и телефонов в тексте).

## 5. Связь фронт ↔ бэкенд

Нет axios, нет tRPC, нет Server Actions. Паттерн:

```ts
const res = await fetch("/api/...", { method, headers: { "Content-Type": "application/json" }, body, credentials: default });
const json = await res.json();
if (!res.ok) throw new Error(json.error);
```

Cookie `token` httpOnly — браузер шлёт сам. Не клади JWT в localStorage / Authorization.

Обёртки: `hooks/*.ts`. Страницы, где fetch инлайн (без хука): `requests/[id]`, `offers/[id]`, `settings`, `admin/page.tsx` (часть действий), `admin/users/[id]`, `blocked`, `advertising`, `page.tsx` (город), `ComplaintButton`, `reset-password`, `verify-email`.

### Кэш TanStack Query

Задаётся в `app/providers.tsx`:

- `staleTime`: 5 минут
- `gcTime`: 10 минут
- `retry`: 1
- `refetchOnWindowFocus`: false

Исключения:

| Хук | staleTime / poll |
|---|---|
| `useFeed` | 5 секунд |
| `useCities` | 10 минут |
| `useAuth` | 5 мин, `retry: false`, 401 → `null` (не ошибка) |
| `useNotifications` | `refetchInterval: 60_000` |

После мутаций инвалидируют ключи вручную, например `createRequest` в `hooks/useRequests.ts`:

```ts
queryClient.invalidateQueries({ queryKey: ["requests"] });
queryClient.invalidateQueries({ queryKey: ["my-requests"] });
queryClient.invalidateQueries({ queryKey: ["feed"] });
```

`revalidatePath` / `revalidateTag` в проекте **нет**. Next cache для ленты не используется: страницы клиентские, API `force-dynamic` там, где важно (`app/api/cities/route.ts`).

Два хука бьют в один эндпоинт `GET /api/profile`:

- `useAuth` — ключ `["auth"]`, 401 = гость
- `useProfile` — ключ `["profile"]`, 401 = ошибка

После логина `useAuth.refetch()`. После PUT профиля `useProfile` пишет оба ключа. Расхождение на 5 минут возможно, если править профиль не через `updateProfile`.

## 6. Авторизация на клиенте vs middleware

Слоёв два.

**Edge (`middleware.ts`)** — до React. Нет cookie → редирект `/login?from=path` (HTML) или 401 (API). Роль и бан для `/admin` и `/api/admin` читаются из `GET /api/auth/validate` (БД), не из JWT. Публичные страницы: `/`, `/feed`, `/login`, `/register`, `/faq`, `/how-it-works`, `/terms`, `/privacy`, `/blocked`, `/forgot-password`, `/reset-password`, `/verify-email`, `/advertising`, `/requests/:id`, `/profile/:id`, `/offers/:id`.

Список `PUBLIC_PAGES` в middleware **не подхватывается автоматически** из Header. Новая закрытая страница заработает (cookie обязательна). Новая публичная — добавить путь в `PUBLIC_PAGES` / `isPublicPage`, иначе гость улетит на логин.

**Клиент.** `useAuth()` в Header и на страницах. Дополнительно многие страницы:

```ts
const { user, isLoading } = useAuth();
useEffect(() => {
  if (!isAuthLoading && !user) router.push("/login");
}, [...]);
```

Это дубль middleware. Нужен, потому что middleware не знает «мягкие» UI-состояния (кнопка «Откликнуться» только не автору и не гостю).

Скрытые элементы:

- FavoriteButton: нет user или автор заявки → `null`
- ComplaintButton: нет user или цель = я → `null`
- Header «Админ-панель»: только ADMIN / SUPER_ADMIN
- Телефон на карточке заявки/отклика: по полям API (`author.phone` / `canViewPhone`). Не доверяй только CSS — JSON уже без номера.

Забаненный: middleware пускает на `/blocked`, ленту, публичные карточки. `useAuth` с дефолтом **не** отдаст забаненного (`requireUser` без `allowBlocked` → 403). Баннер бана на ленте опирается на отдельные `/api/user/ban-info` и `/api/user/check-blocked`.

## 7. Хуки (`hooks/`)

| Файл | API | Ключ кэша |
|---|---|---|
| `useAuth.ts` | GET `/api/profile`, POST `/api/auth/logout` | `auth` |
| `useProfile.ts` | GET/PUT `/api/profile` | `profile` |
| `useCities.ts` | GET `/api/cities` | `cities` |
| `useFeed.ts` | GET `/api/feed?...` | `feed`, page, limit, filters |
| `useRequests.ts` | GET `/api/requests`, POST `/api/requests` | `requests` |
| `useMyRequests.ts` | GET `/api/my-requests`, DELETE `/api/requests/:id` | `my-requests` |
| `useMyOffers.ts` | GET `/api/my-offers` | `my-offers` |
| `useUserProfile.ts` | GET `/api/users/:id` | чужой профиль |
| `useFavorites.ts` | GET `/api/favorites/my`, POST/DELETE `/api/favorites` | `favorites` |
| `useNotifications.ts` | GET `/api/notifications`, POST mark-read | `notifications` |
| `useReviews.ts` | отзывы user / create / update / delete | `reviews` |
| `useMyReviews.ts` | GET `/api/reviews/my` + update/delete | свои отзывы |
| `usePhoneMask.ts` | нет сети | маска `+7 (XXX) XXX-XX-XX` |
| `useDebounce.ts` | нет сети | поиск ленты 500 мс |
| `useAdminUsers.ts` | GET `/api/admin/users` | `admin-users` |
| `useAdminRequests.ts` | GET `/api/admin/requests` | |
| `useAdminOffers.ts` | GET/DELETE `/api/admin/offers` | |
| `useAdminComplaints.ts` | GET `/api/admin/complaints` | |
| `useAdminLogs.ts` | GET `/api/admin/logs` | |

`useFavorites` грузит **весь** список избранного, чтобы `isFavorite(id)` на каждой карточке ленты. При росте избранного это лишний GET на каждого залогиненного, открывшего `/feed`.

## 8. Что фронт берёт из `lib/` (бэкенд-слой)

Клиентским компонентам можно импортировать только то, что не тянет Prisma:

| Импорт | Файл | Зачем на клиенте |
|---|---|---|
| `SUPPORT_CONTACT`, `supportHref` | `lib/support.ts` | футер, логин, FAQ, privacy, blocked |
| `getSiteUrl` | `lib/jwt.ts` | **не** в клиентских page.tsx; в server layout/metadata |

Не импортируй из клиентского компонента `lib/prisma.ts`, `lib/auth.ts`, `lib/adminLog.ts` — это сервер + БД.

`utils/badWords.ts` и `utils/phoneValidation.ts` рассчитаны на API. На клиенте фильтр мата **не вызывается** (кроме косвенно через ответ 400).
