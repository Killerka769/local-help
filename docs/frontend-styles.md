# Система стилей

Tailwind, CSS-переменные в `:root`, shadcn/ui, тёмная тема — **отсутствуют**. Стилизация: глобальный SCSS + CSS Modules на каждую страницу/компонент.

## 1. Как это устроено

### Глобально: `app/globals.scss`

Подключается **один раз** из `app/layout.tsx` (`import "./globals.scss"`). Содержит:

```scss
$primary: #2563eb;
$primary-dark: #1d4ed8;
$text-dark: #111827;
$text-gray: #6b7280;
$border: #e5e7eb;
$white: #ffffff;
```

Эти `$`-переменные **не видны** в `*.module.scss`. Sass-модули компилируются по отдельности и не импортируют `globals.scss`. Фактически палитра в `globals.scss` используется только там же (reset, `body`, `.container`). Кнопки и ссылки красятся **захардкоженным** `#2563eb` в каждом модуле.

Ещё в globals:

- reset `* { margin:0; padding:0; box-sizing }`
- `body`: `font-family: system-ui, -apple-system, 'Inter', 'Segoe UI', Roboto, sans-serif` — Inter **не подключён** через `next/font` и не лежит в `public/`
- класс `.container`: max-width 1280px, padding 1rem / 2rem с 768px

Многие страницы **не используют** глобальный `.container`, а копируют свой `.container` в модуле (Header, login, feed). Менять globals.container недостаточно.

### Модули: `Имя.module.scss` рядом с TSX

Импорт всегда локальный:

```tsx
import styles from "./page.module.scss";
// ...
<div className={styles.card}>
```

Композиция: `` className={`${styles.input} ${errors.x ? styles.inputError : ""}`} ``.

Имена файлов не единообразны:

- `page.module.scss` — feed, settings, faq, …
- `Login.module.scss`, `Register.module.scss`, `NewRequests.module.scss`, `Profile.module.scss`
- опечатка: `app/requests/Requsts.module.scss` (без «e»)

### Иконки и шрифт логотипа

Иконки — emoji и инлайн SVG в Footer, не lucide/react-icons.

В `Header.module.scss` для логотипа:

```scss
font-family: var(--font-montserrat), sans-serif;
```

Переменная `--font-montserrat` **нигде не задаётся** (`next/font` не используется). Браузер откатывается на sans-serif. Если нужен Montserrat — подключить `next/font/google` в `layout.tsx` и повесить className на `<html>` либо определить CSS-переменную.

## 2. Цвета, отступы, брейкпоинты

Канонические значения (скопированы везде, не из токенов):

| Роль | Значение |
|---|---|
| Primary | `#2563eb` |
| Primary hover | `#1d4ed8` |
| Текст | `#111827` / `#374151` |
| Вторичный текст | `#6b7280` |
| Рамка | `#e5e7eb` |
| Ошибка инпута | `#dc2626` + `box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.1)` |
| Фон страниц-форм | `linear-gradient(135deg, #f9fafb 0%, #ffffff 100%)` |
| Кнопка primary | фон `#2563eb`, hover `#1d4ed8`, белый текст, `border-radius` ~0.75–1.5rem |

Брейкпоинты (нет общего mixins-файла):

| px | Где |
|---|---|
| 480 | карточки логина/регистрации, часть лендинга |
| 640 | лендинг |
| 768 | Header: скрыть бургер, показать `desktopNav`; globals `.container` |

Админка (`app/admin/page.module.scss`) — **ни одного `@media`**. На телефоне таблицы уезжают в горизонтальный скролл. Это сознательно (один админ).

Тёмной темы нет, `prefers-color-scheme` не обрабатывается.

## 3. Как безопасно поменять вид

### Основной цвет сайта

Поиск по репозиторию: `#2563eb` и `#1d4ed8`. Вхождений сотни, во всех `*.module.scss` и в `globals.scss`.

Правильный путь на будущее (один раз):

1. Вынести в `app/globals.scss`:

```scss
:root {
  --color-primary: #2563eb;
  --color-primary-dark: #1d4ed8;
}
```

2. Заменить в модулях `background: #2563eb` → `background: var(--color-primary)` (и hover на `--color-primary-dark`).
3. Пока этого нет — менять цвет = replace_all `#2563eb` → новый, `#1d4ed8` → более тёмный. Проверь градиенты `linear-gradient(135deg, #2563eb, #1d4ed8)`.

Не правь только `globals.scss $primary` — кнопки не изменятся.

### Шрифт

Сейчас: `body` в `app/globals.scss`. Это единственное место, которое реально задаёт гарнитуру текста. Header-логотип живёт своей жизнью (`var(--font-montserrat)`).

Подключить Inter/Montserrat:

```tsx
// app/layout.tsx
import { Inter } from "next/font/google";
const inter = Inter({ subsets: ["cyrillic", "latin"] });
// <html className={inter.className}>
```

Не ставь шрифт только на `.logoText` — остальной UI останется system-ui.

### Кнопки и инпуты

Общего компонента `Button` / `Input` **нет**. Каждая страница копирует:

- `.btnPrimary` / `.submitBtn` / `.loginBtn`
- `.input`, `.textarea`, `.select`
- `.inputError`

Login и Register визуально близки (`Login.module.scss` ≈ `Register.module.scss`), но это два файла. Смена «всех кнопок» = правки во всех модулях либо вынос в `app/components/ui/` (его нет).

Инпуты с ошибкой форсятся через `!important` (login, register, new request, profile, PasswordInput) — обычного `border-color` на `:focus` не хватает.

### Адаптив

Header ломается, если убрать `@media (min-width: 768px)` у `.desktopNav` / `.burger` несогласованно: получишь и бургер, и десктоп-меню.

Карточки ленты — CSS grid в `app/feed/page.module.scss`. Не задавай фиксированную ширину карточки в `FeedCard.module.scss` больше колонки грида.

## 4. Костыли, о которых нужно знать

### z-index

| Значение | Где | Зачем |
|---|---|---|
| 40 | `EmailWarning.module.scss` | баннер (компонент не подключён) |
| 50 | `Header.module.scss` `.header` | sticky шапка |
| 1000 | модалки: Review, EditReview, Complaint, ChangePassword, settings overlay, admin overlay, чужой профиль бан, NotificationBell dropdown | поверх шапки |

Новая модалка: `z-index: 1000` как у остальных, overlay `position: fixed; inset: 0`. Если сделать 50 — уедет под Header. Если 1001 без нужды — попрёт колокольчик.

Header `z-index: 50` + `backdrop-filter: blur(8px)` + полупрозрачный белый. Контент с `position: sticky` внутри страницы может прятаться под шапку — добавь `padding-top` или учти высоту хедера (~56–64px).

### `!important`

Только обводка ошибочного инпута (`#dc2626`). Снимать `!important`, не убрав конфликт с `:focus { border-color: #2563eb }`, нельзя — фокус перебьёт ошибку.

Ещё: `app/profile/[id]/page.module.scss` — `color: #6b7280 !important` (вторичный текст).

### Фиксированные размеры

- логотип Header: 32×32 px
- `.container` 1280px
- карточки login/register `max-width: 480px`
- `FeedCard` режет title 60 / description 100 / имя 20 символов **в JS** (`truncateText` в `FeedCard.tsx`), не CSS `line-clamp`. Длинный заголовок визуально короткий, `title=` атрибут хранит полное
- админ-таблицы без min-width/overflow стратегии на узком экране

### Анимации

Нет framer-motion. Переходы: `transition: color 0.2s`, hover opacity на логотипе, бургер-линии (классы `.open` в Header). Хак-анимаций нет.

### Картинки

Везде `<img src={avatar}>`, не `next/image`. `Header.tsx` импортирует `Image` из `next/image` и **не использует** (мёртвый импорт, eslint). `next.config.ts`: `images.remotePatterns: []` — remote `next/image` всё равно не заведётся, пока не пропишешь хосты.

Аватар — URL строка в профиле (пользователь вставляет ссылку). Сломанный URL: `onError` → инициал. Загрузки файлов в `/uploads` нет.

## 5. Манифест и «PWA»

`app/layout.tsx` указывает `manifest: "/manifest.json"`. В `public/` лежит только `favicon.ico`. Файла манифеста **нет**, service worker нет, кнопки «Установить приложение» нет. Браузер на `/manifest.json` отдаст 404. Это не ломает UI, ломает валидность метаданных.
