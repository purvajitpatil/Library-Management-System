# Library Management System

**Track books, members and loans, with a dashboard.** A full-stack college project.

`React` `Tailwind CSS` `Node.js` `Express` `Prisma` `SQLite` `JWT`

## Screenshots

![Dashboard with totals and the most borrowed books](screenshots/dashboard.png)

| Books and stock | Issue and return |
|---|---|
| ![Books and stock](screenshots/books.png) | ![Issue and return](screenshots/issue-return.png) |

Screens use the demo data from `npm run seed` and four loans made in the app.

## Highlights

- **Consistent stock:** issuing or returning a book updates the loan and the stock in one database transaction, and marks a book unavailable when none are left.
- **Checks before a loan:** the book is in stock, and the member does not already have it.
- **Late fee:** 14 days are free, then ₹2 a day, worked out on return.
- **Dashboard** with totals and the most borrowed books.
- **Validated input** with Zod, and bcrypt-hashed passwords.

## Run it

You need Node.js 20 or later.

```bash
git clone https://github.com/purvajitpatil/Library-Management-System.git
cd Library-Management-System

cd backend
npm install
cp .env.example .env          # Windows: copy .env.example .env
npx prisma generate
npm run db:deploy             # creates the SQLite database
npm run seed
npm run dev                   # http://localhost:4000

# second terminal, from the repository root
cd frontend
npm install
cp .env.example .env
npm run dev                   # http://localhost:5173
```

Demo login after seeding: `admin@college.com` / `password123`.

## API

| Endpoint | Purpose |
|---|---|
| `POST /register`, `POST /login` | Account and token |
| `GET /books?q=`, `POST /books`, `PUT` and `DELETE /books/:id` | Catalogue, with search |
| `GET /members`, `POST /members`, `PUT` and `DELETE /members/:id` | Members |
| `POST /issue`, `POST /return` | Lend and take back a book |
| `GET /issued`, `GET /borrowers` | Open loans, loan history |
| `GET /dashboard/summary` | Totals and top books |

Send the token as `Authorization: Bearer <token>`.

## Project structure

```
backend/prisma            schema, migrations, sample data
backend/src/controllers   business logic
backend/src/validators    input rules
frontend/src/pages        React pages
```

## Limits

- Editing and deleting books and members works in the API, but the pages do not offer it yet.
- No automated tests yet.
- The login token is kept in `localStorage`; an httpOnly cookie would be safer in production.
