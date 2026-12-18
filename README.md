# Щоденці — CodeRise

Командний Fullstack-проєкт команди **CodeRise**, створений у межах навчання в GoIT.

## Про проєкт

**«Щоденці»** — це вебплатформа про корисні звички та особистий досвід. Мета проєкту — надати користувачам місце для публікації статей, знайомства з авторами та пошуку матеріалів за тематичними категоріями.

Наразі підготовлено базову архітектуру монорепозиторію: Backend на Express і Frontend на Next.js. Створено інфраструктурні налаштування, маршрути верхнього рівня, провайдери, спільні стилі та заготовки сторінок. Прикладні ендпоінти, повні схеми моделей і функціональність сторінок ще не реалізовані — це окремі завдання учасників команди.

## Команда

- Назва команди: **CodeRise**
- Назва проєкту: **Щоденці**

## Технології

### Backend

- Node.js 22–24 та npm;
- Express;
- MongoDB та Mongoose;
- CORS, dotenv і Helmet;
- Celebrate, bcrypt, cookie-parser і http-errors;
- Nodemon для локальної розробки.

### Frontend

- Next.js, React, TypeScript та App Router;
- CSS Modules і modern-normalize;
- Axios і TanStack Query;
- Zustand;
- Formik і Yup;
- шрифти Inter і Sora через `next/font`.

## Структура монорепозиторію

```text
project-CodeRise/
├── backend/       # Node.js, Express і MongoDB
├── frontend/      # Next.js, React і TypeScript
├── render.yaml    # Blueprint для Backend на Render
└── README.md
```

Основна структура Backend:

```text
backend/
├── src/
│   ├── constants/
│   ├── controllers/
│   ├── db/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── validations/
│   └── server.js
├── .env.example
├── package.json
└── package-lock.json
```

Основна структура Frontend:

```text
frontend/
├── public/
│   └── icons/
├── src/
│   ├── api/
│   ├── app/
│   ├── components/
│   ├── providers/
│   ├── store/
│   └── types/
├── .env.example
├── package.json
└── package-lock.json
```

## Встановлення та запуск Backend

### 1. Клонувати репозиторій

```bash
git clone https://github.com/088beyourself-boop/project-CodeRise.git
cd project-CodeRise/backend
```

### 2. Встановити залежності

```bash
npm ci
```

### 3. Створити локальний файл змінних оточення

Створіть у папці `backend/` файл `.env` на основі `.env.example` та заповніть власними значеннями. Файл `.env` не потрібно додавати до Git.

```env
PORT=3000
MONGO_URL=your_mongodb_connection_string
FRONTEND_DOMAIN=http://localhost:3001
```

### 4. Запустити сервер

Режим розробки з автоматичним перезапуском:

```bash
npm run dev
```

Звичайний запуск:

```bash
npm start
```

За стандартного локального налаштування сервер запускається на `http://localhost:3000`.

Перевірка стану сервера доступна за адресою `http://localhost:3000/health`.

## Встановлення та запуск Frontend

```bash
cd project-CodeRise/frontend
npm ci
cp .env.example .env.local
npm run dev
```

Frontend запускається на `http://localhost:3001`.

Доступні команди:

```bash
npm run dev        # локальна розробка на порту 3001
npm run lint       # перевірка ESLint
npm run typecheck  # перевірка TypeScript
npm run build      # production-збірка
npm start          # запуск зібраного застосунку
```

## Змінні оточення

### Backend

| Змінна | Призначення |
| --- | --- |
| `PORT` | Порт, на якому запускається Backend-сервер |
| `MONGO_URL` | Рядок підключення до MongoDB |
| `FRONTEND_DOMAIN` | Дозволений origin Frontend для CORS; кілька origin можна вказати через кому |

### Frontend

| Змінна | Призначення |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Публічна базова адреса Backend API, включно з `/api` |

Секретні значення та реальні облікові дані не повинні зберігатися в репозиторії.

## Деплой

### Backend — Render

У корені репозиторію знаходиться `render.yaml` з базовою конфігурацією сервісу.

1. У Render створіть Blueprint або Web Service з репозиторію `project-CodeRise`.
2. Для ручного Web Service вкажіть Root Directory `backend`.
3. Build Command: `npm ci --omit=dev`.
4. Start Command: `npm start`.
5. Health Check Path: `/health`.
6. Додайте секретну змінну `MONGO_URL`.
7. Додайте `FRONTEND_DOMAIN` з production URL Frontend.
8. Не задавайте `PORT`: Render передає його автоматично.
9. Якщо Atlas обмежує мережевий доступ, додайте вихідні IP-діапазони Render до MongoDB Atlas Network Access.

### Frontend — Vercel

1. Імпортуйте той самий GitHub-репозиторій у Vercel.
2. Framework Preset: `Next.js`.
3. Root Directory: `frontend`.
4. Node.js Version: `24.x`.
5. Додайте `NEXT_PUBLIC_API_URL=https://<render-service>.onrender.com/api` для Production і Preview.
6. Запустіть deployment та скопіюйте production URL.
7. Оновіть `FRONTEND_DOMAIN` у Render цим URL і виконайте повторний deploy Backend.
8. Перевірте Frontend, `GET /health` Backend та запити браузера без CORS-помилок.

## Робота з Git і Pull Request

- `main` містить лише перевірений код; прямі зміни в `main` не використовуються для індивідуальних завдань.
- Перед початком роботи оновіть `main`: `git switch main` і `git pull --ff-only origin main`.
- Створюйте окрему гілку від актуальної `main`.
- Рекомендовані назви: `feature/<task>`, `fix/<task>`, `docs/<task>`, `chore/<task>`.
- Один Pull Request має вирішувати одне завдання і не містити сторонніх змін.
- Перед PR виконайте релевантні перевірки: lint, typecheck, build або запуск Backend.
- У PR додайте короткий опис, посилання на Issue, кроки перевірки та скриншоти для UI-змін.
- Автор не зливає власний PR без review. Після зауважень додавайте нові commits, а не переписуйте чужу історію.
- Використовуйте squash merge, якщо команда не погодила іншу стратегію.
- Після merge видаліть робочу гілку та оновіть локальну `main`.

## GitHub Projects

Рекомендована базова дошка для команди:

1. У профілі власника репозиторію відкрийте **Projects → New project → Board**.
2. Назвіть проєкт `CodeRise — Щоденці`.
3. Зв’яжіть його з репозиторієм `project-CodeRise` та зробіть цей репозиторій типовим.
4. Налаштуйте статуси: `Backlog`, `Ready`, `In progress`, `In review`, `Done`.
5. Додайте поля `Priority`, `Sprint`, `Estimate` і `Area` (`Backend`, `Frontend`, `Design`, `QA`, `Docs`).
6. Увімкніть workflow автоматичного додавання нових Issues і Pull Requests із репозиторію.
7. Залиште автоматичне переведення закритих Issues і merged Pull Requests у `Done`.
8. У **Settings → Manage access** запросіть Scrum Master та призначте роль **Admin**. Ця роль дозволяє редагувати проєкт і керувати доступом.
9. Іншим учасникам надайте `Write`, а спостерігачам — `Read`.

Створення GitHub Project і зміна ролей виконуються власником вручну, оскільки ці дії змінюють доступ до командних ресурсів.
