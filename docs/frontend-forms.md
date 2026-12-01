# Карта форм и how-to

Тостов нет (`react-hot-toast` / sonner не установлены). Ошибки: `alert()`, текст под полем, или стейт `error` в модалке. Успех: `router.push`, `alert`, либо зелёная строка на 2–5 секунд.

Нет Formik. Есть два мира:

1. **React Hook Form + Zod** — login, register, new request, profile.
2. **useState + `<form onSubmit>`** — всё остальное.

Серверные Zod-схемы не шарятся. После успешного клиента сервер всё равно валидирует (`isValidText`, лимиты длины, мат, телефоны).

---

## Формы с React Hook Form + Zod

### 1. Вход — `app/login/page.tsx`

- Схема в том же файле: `phone` min 10, `password` min 1.
- Маска: `hooks/usePhoneMask.ts`. Поле телефона **не** через `register("phone")`, а controlled `value={phoneValue}`. В RHF телефон кладётся `setValue("phone", phoneValue)` в `useEffect`. На сервер уходит `getRawValue()` (цифры, с 7).
- Пароль: `PasswordInput` с `{...register("password")}` — **имя поля в `register` = `id` проп** (`id="password"`).
- Отправка: `useMutation` → `POST /api/auth/login` `{ phone, password }`.
- Pending: кнопка `disabled={loginMutation.isPending}`, текст «Вход...».
- Успех: пауза 100 мс (cookie) → `useAuth().refetch()` → `router.push("/profile")`.
- Ошибка: `alert(error.message)`. Сервер всегда отвечает «Неверный телефон или пароль» (или 403 бан).

### 2. Регистрация — `app/register/page.tsx`

- Схема: name ≥2, phone ≥10, password ≥8, confirmPassword, cityId, три checkbox `refine(val === true)`.
- `refine` на совпадение паролей, path `confirmPassword`.
- Города: `useCities()` → `<select {...register("cityId")}>`. Пока грузятся — селект пустой.
- `POST /api/auth/register` без `confirmPassword`, с `termsAccepted`, `privacyAccepted`, `ageAccepted`.
- Успех: `alert("Регистрация успешна! Теперь войдите.")` + `/login`. Сессия **не** создаётся.
- Ошибка: `alert`. 409 — телефон занят. 400 — чекбоксы, мат в имени, короткий пароль, нет города.

### 3. Новая заявка — `app/requests/new/page.tsx`

- Схема: title 5–40, description 60–1500, district 3–80 и не «только цифры», budget optional string, deadline required, termsAccepted.
- Хуки: `useAuth` (редирект на login), `useRequests().createRequest`.
- `POST /api/requests` `{ title, description, district, budget?: number, deadline: number }`. Чекбокс на сервер **не** уходит — это только UI.
- Счётчики символов через `watch()`.
- Успех: `/requests`. Инвалидация `requests`, `my-requests`, `feed` внутри хука.
- Ошибка: `alert(error.message)` — в т.ч. «Уберите контакты из текста...», мат, суточный лимит.

Клиент **не** проверяет телефоны в тексте. Человек вставит `8-928-...` в описание → 400 с сервера.

### 4. Профиль (редактирование) — `app/profile/page.tsx`

- Схема: `name` ≥2, `description` optional, `avatar` url или `""`, `cityId`.
- `useForm` + `useProfile().updateProfile` → `PUT /api/profile`.
- Аватар — строка URL, не file input. Сервер дополнительно гоняет URL через `lib/avatar.ts` (https, не private IP).
- После успеха кэш `profile` и `auth` обновляется без полного refetch.
- Ошибки полей: `styles.error` под инпутом. Серверные — смотри `updateProfile` / alert в `onSubmit` страницы.

---

## Формы на useState

### 5. Отклик на заявку — `app/requests/[id]/page.tsx`

Состояния: `comment`, `charCount`, `termsAccepted`. Не RHF.

- Минимум 60 символов (кнопка `disabled`, если меньше) + галочка оферты.
- `POST /api/requests/:id/offer` `{ comment }` через `offerMutation`.
- Сервер: `isValidText`, не автор, заявка `active` и `expiresAt > now`, уникальность (requestId, userId).
- Pending: «Отправка...». Успех: инвалидация query этой заявки, форма прячется (`hasUserOffered`).
- Ошибка: смотри `offerMutation` — обычно `alert` или текст рядом (проверь `onError` в том же файле).

### 6. Редактирование заявки — тот же `app/requests/[id]/page.tsx`

Стейт `editForm: { title, description, district, budget, deadline }`. Автор, статус active.

- `PUT /api/requests/:id` тем же телом.
- Сервер снова гоняет `isValidText` по title/description/district.
- Кнопки «Сохранить» / «Отмена», `updateMutation.isPending`.

### 7. Жалоба — `app/components/ComplaintButton/ComplaintButton.tsx`

Пропсы: `targetType: "request" | "offer" | "user"`, `targetId`, опционально `authorId`.

- Причины — константа `REASON_OPTIONS` в файле.
- `POST /api/complaints` `{ targetType, targetId, reason, description }`.
- Успех: текст «Жалоба отправлена», через 2 с модалка закрывается.
- Не рендерится гостю и если `authorId === user.id`.

### 8. Новый отзыв — `app/components/ReviewModal/ReviewModal.tsx`

- Стейт `rating` (1–5, звёзды), `comment`.
- `useCreateReview()` → `POST /api/reviews` `{ toUserId, requestId, rating, comment? }`.
- Сервер: заявка `closed`, оффер `completed`, участник сделки, один отзыв на пару (requestId, fromUserId).
- `isPending` на кнопке. Ошибка: `error.message` в модалке. Тостов нет.

Открывается с карточки заявки (`canLeaveReview`) и с карточки отклика.

### 9. Правка отзыва — `app/components/EditReviewModal/EditReviewModal.tsx`

С `profile/page.tsx` + `useUpdateMyReview` → `PUT /api/reviews/:id`. Сервер снова `isValidText` на комментарий.

### 10. Смена пароля — `app/settings/page.tsx` (инлайн-модалка)

Не RHF. Поля current / new / confirm. Клиент: длина ≥8, совпадение, new ≠ old.

- `POST /api/auth/change-password` `{ currentPassword, newPassword, confirmPassword }`.
- Успех: «Пароль успешно изменён!», через 2 с модалка закрывается. **Cookie сбрасывается** на сервере + `sessionVersion++`. Старая вкладка на следующем API-запросе получит 401. Страница settings сама пользователя не разлогинивает мгновенно — Header ещё держит кэш `auth` до 5 мин, пока не будет запроса.
- Дубль: `app/components/ChangePasswordModal/ChangePasswordModal.tsx` — **не подключён**. Если начнёшь его использовать, не забудь: при ошибке длины он делает `return` до `finally`, оставляя `isLoading === true` (баг).

### 11. Удаление аккаунта — `app/settings/page.tsx`

Модалка, поле пароля. `POST /api/user/delete` `{ password }`. Успех: `logout.mutateAsync()` + `/`.

### 12. Привязка email — `app/settings/page.tsx`

Модалка, regex email. `POST /api/user/send-verification` `{ email }`. Сейчас почти всегда **503** «Почта на сервере не настроена». Не продавай это пользователям.

### 13. Выход со всех устройств — `app/settings/page.tsx`

Кнопка + `confirm()`. `POST /api/auth/logout-all` → logout → `/login`.

### 14. Экспорт ПД — `app/settings/page.tsx`

`GET /api/user/export` → blob → скачивание `localhelp-data-....json`.

### 15. Сброс пароля по ссылке — `app/reset-password/page.tsx`

`?token=` из admin reset-link. `POST /api/auth/reset-password` `{ token, newPassword }`. Обёрнуто в `<Suspense>` из-за `useSearchParams`. Успех → логин.

### 16. Подтверждение email — `app/verify-email/page.tsx`

Не форма. `useEffect` + `GET /api/user/verify-email?token=`.

### 17. Реклама — `app/advertising/page.tsx`

`name, email, company, message` в одном `formData`. `POST /api/advertising`. Страница в middleware публичная, API требует логин (`requireUser`). Гость с формы получит 401. Цены и «1000 активных пользователей» — захардкоженный маркетинг, не из БД.

### 18. Запрос города — `app/page.tsx`

Инпут `cityName`. Без логина → `/login?from=/`. `POST /api/city-requests` `{ cityName }`. Успех 3 секунды. Админ видит очередь в табе админки.

### 19. Забыл пароль — `app/forgot-password/page.tsx`

Формы нет. Текст + `SUPPORT_CONTACT`.

---

## Не-формы, но мутации с UI

| Действие | Где кнопка | API |
|---|---|---|
| Одобрить отклик | `requests/[id]`, `offers/[id]` | `POST /api/offers/:id/approve` |
| Я выполнил | `offers/[id]` | `POST /api/offers/:id/complete-by-executor` |
| Подтвердить выполнение | `requests/[id]`, `offers/[id]` | `POST /api/offers/:id/finalize` |
| Закрыть без выполнения | `requests/[id]` | `POST /api/requests/:id/complete` + confirm с явным текстом |
| Удалить заявку | `requests/[id]`, мои заявки | `DELETE /api/requests/:id` |
| Удалить свой pending-отклик | `profile/offers`, `offers/[id]` | `DELETE /api/offers/:id` |
| Избранное | FeedCard | POST/DELETE `/api/favorites` |
| Прочитать уведомление | колокольчик | `POST /api/notifications/mark-read` `{ id }` или `"all"` |
| Бан / роль / удаление контента | `admin/page.tsx`, `admin/users/[id]` | `/api/admin/...` |
| Reset-link | задумай вызов из админки; **кнопки в UI нет** | `POST /api/admin/users/:id/reset-link` только curl |

Reset-link для поддержки: UI не сделан. Команда в корневом README.

---

## How-to

### Новая страница в том же Layout

1. Файл `app/имя/page.tsx`. Если нужны хуки/браузер — первая строка `"use client"`.
2. Стили: `app/имя/page.module.scss`, импорт `styles`. Копируй каркас с `app/faq/page.tsx` (простая) или `app/login/page.tsx` (форма).
3. Header/Footer появятся сами из `app/layout.tsx`.
4. Ссылка в меню: `app/components/layout/Header/Header.tsx` — и `desktopNav`, и `mobileMenu` (иначе на телефоне пункта не будет).
5. Доступ:
   - закрытая (нужен логин) — ничего, middleware уже 401/редирект для неизвестных путей;
   - публичная — добавь путь в `PUBLIC_PAGES` в `middleware.ts`;
   - только админ — проверяй `user.role` как в `app/admin/page.tsx` (middleware уже закрывает `/admin`, для `/foo` сам не закроет).
6. Metadata: либо `export const metadata` в **серверном** layout рядом (`app/имя/layout.tsx`), либо `generateMetadata`. Из `"use client"` page metadata не экспортируется (пример: settings вынес title в `settings/layout.tsx`).

### Новое поле в существующую форму

Пример: добавить «комментарий для исполнителя» в создание заявки.

1. **Клиент, Zod** — `app/requests/new/page.tsx`, объект `requestSchema`:

```ts
noteForExecutor: z.string().max(200).optional(),
```

2. **JSX** — ещё один `.field` по образцу `district`, `{...register("noteForExecutor")}`.
3. **onSubmit** — положи поле в `requestData`.
4. **Хук** — `CreateRequestData` в `hooks/useRequests.ts`.
5. **API** — `app/api/requests/route.ts` POST: вытащи из body, прогони `isValidText` если это пользовательский текст, запиши в Prisma.
6. **Схема БД** — колонка через **миграцию**, не `db push`. Пока колонки нет — API 500.
7. **Чтение** — GET feed/detail сериализатор сейчас явный список полей. Новое поле не уедет в JSON, пока не добавишь в `select` и в `toPublicRequest` / map.

Для login/register шаги те же, плюс маска телефона не ломается, если новое поле — обычный `register`.

Серверные лимиты могут быть строже клиента. Сверяй с `app/api/requests/route.ts` (description 60–1500 уже совпадает).

### Новая модалка

Образец: `app/components/ReviewModal/ReviewModal.tsx` + `ReviewModal.module.scss`.

1. Папка `app/components/ИмяМодалки/`.
2. Overlay: `.modal` `position: fixed; inset: 0; z-index: 1000; background: rgba(0,0,0,.5)`, клик по фону → `onClose`. Контент `stopPropagation`.
3. Пропсы: `onClose`, данные, колбэк `onSuccess`.
4. Мутация: хук в `hooks/` или `fetch` внутри.
5. Вставить в страницу: `const [open, setOpen] = useState(false); {open && <Modal onClose={() => setOpen(false)} />}`.
6. Не используй portal — в проекте его нет, fixed от viewport хватает.

### Новое уведомление (колокольчик)

Фронт ничего не создаёт. Пиши `prisma.notification.create` / `lib/notifications.ts` **в том же `$transaction`**, где меняется статус (как `complete-by-executor`). Поля: `userId`, `type`, `title`, `message`, `link`.

Клиент подхватит через poll 60 с (`hooks/useNotifications.ts`). Чтобы увидеть сразу — `queryClient.invalidateQueries({ queryKey: ["notifications"] })` после мутации, если ты на той же вкладке, что и получатель (обычно нет — получатель другой человек).

Тип `type` — свободная строка. Фильтра на клиенте по type нет, рендерится title/message.
