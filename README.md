# Щоденці — CodeRise

Командний Fullstack-проєкт команди **CodeRise**, створений у межах навчання в GoIT.

## Про проєкт

**«Щоденці»** — це вебплатформа про корисні звички та особистий досвід. Мета проєкту — надати користувачам місце для публікації статей, знайомства з авторами та пошуку матеріалів за тематичними категоріями.

Наразі підготовлено базову Backend-архітектуру: сервер Express, підключення до MongoDB, глобальні middleware, маршрутизацію верхнього рівня та порожні моделі Mongoose. Прикладні ендпоінти, повні схеми моделей і Frontend ще не реалізовані.

## Команда

- Назва команди: **CodeRise**
- Назва проєкту: **Щоденці**

## Технології

У поточній Backend-частині використовуються:

- Node.js та npm;
- Express;
- MongoDB та Mongoose;
- CORS;
- dotenv;
- Helmet;
- Celebrate;
- bcrypt;
- cookie-parser;
- http-errors;
- Nodemon для локальної розробки.

## Структура монорепозиторію

```text
project-CodeRise/
├── backend/       # Backend на Node.js, Express і MongoDB
├── frontend/      # Запланована Frontend-частина проєкту
└── README.md
```

На поточному етапі в репозиторії ініціалізовано лише папку `backend/`. Папку `frontend/` буде додано під час окремого етапу налаштування Frontend.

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

## Встановлення та запуск Backend

### 1. Клонувати репозиторій

```bash
git clone https://github.com/088beyourself-boop/project-CodeRise.git
cd project-CodeRise/backend
```

### 2. Встановити залежності

```bash
npm install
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

## Змінні оточення

| Змінна | Призначення |
| --- | --- |
| `PORT` | Порт, на якому запускається Backend-сервер |
| `MONGO_URL` | Рядок підключення до MongoDB |
| `FRONTEND_DOMAIN` | Дозволений домен Frontend для налаштування CORS |

Секретні значення та реальні облікові дані не повинні зберігатися в репозиторії.
