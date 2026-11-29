# Money Guard

**Money Guard** is a personal finance tracker: record your income and expenses, follow your balance, see where your money goes by category and month, and check current USD/EUR exchange rates — on desktop, tablet and mobile.

GoIT team project by **FinDuo**.

🔗 **Live demo:** [ahsengoktas.github.io/Money-Guard](https://ahsengoktas.github.io/Money-Guard/)

![Money Guard statistics page](docs/screenshot-statistics.jpg)

## Features

- **Registration and login** — validated forms with clear error messages and a password match indicator; the session survives a page refresh.
- **Transactions** — add, edit and delete income and expenses; the balance updates instantly, without reloading the page.
- **Statistics** — a doughnut chart and table of expenses by category, with total income and expenses for any month and year.
- **Currency rates** — USD and EUR buy/sell rates from the Monobank API, cached for an hour to avoid needless requests.
- **Responsive design** — layouts for mobile (320px+), tablet (768px+) and desktop (1280px+), following the Figma design.
- **Loading and errors** — a global loader for every request and toast notifications for backend errors.

## Team

| Member                                           | Responsibilities                                                                                                                                                                                                                 |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Ahsen Göktaş](https://github.com/ahsengoktas)   | Redux store and auth (register, login, logout, session refresh), private/public routes, registration and login pages, header and logout modal, dashboard layout and navigation, statistics, deployment and repository management |
| [Zeynep Şimşek](https://github.com/simsekzeynep) | UI foundation and design tokens, transactions (list, add, edit, delete), balance, currency rates, global loader, presentation                                                                                                    |

## Tech stack

- **React 19** and **Vite**
- **Redux Toolkit** with **redux-persist** (only the auth token is stored)
- **React Router** with lazy-loaded pages and private/public routes
- **Axios** for the Wallet API and the Monobank API
- **React Hook Form** + **Yup** for form validation
- **Chart.js** + **react-chartjs-2** for statistics
- **react-datepicker**, **react-toastify**, **react-loader-spinner**
- CSS Modules, **Oxlint** and **Prettier**
- **GitHub Actions** + **GitHub Pages** for deployment

## Performance

Measured with Google PageSpeed Insights on the live site:

|         | Performance | Accessibility | Best Practices | SEO |
| ------- | ----------- | ------------- | -------------- | --- |
| Mobile  | 99          | 100           | 100            | 91  |
| Desktop | 100         | 100           | 100            | 91  |

## Getting started

Requirements: Node.js 20.19+ or 22.12+.

```bash
git clone https://github.com/ahsengoktas/Money-Guard.git
cd Money-Guard
npm install
cp .env.template .env
npm run dev
```

Fill in `.env` before starting:

| Variable                | Value                                   |
| ----------------------- | --------------------------------------- |
| `VITE_API_URL`          | `https://wallet.b.goit.study/api`       |
| `VITE_CURRENCY_API_URL` | `https://api.monobank.ua/bank/currency` |

### Scripts

| Command                                   | Description                              |
| ----------------------------------------- | ---------------------------------------- |
| `npm run dev`                             | Start the development server             |
| `npm run build`                           | Build for production                     |
| `npm run preview`                         | Preview the production build             |
| `npm run lint`                            | Check the code with Oxlint               |
| `npm run format` / `npm run format:check` | Format or check formatting with Prettier |
| `node --test tests/*.test.mjs`            | Run the unit tests                       |

## Deployment

Every push to `main` builds the app and publishes it to GitHub Pages through [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). The API addresses come from the repository's Actions variables, and a copy of `index.html` is served as `404.html` so that refreshing any page keeps working.

## Project structure

```text
src/
├── components/   UI components (forms, header, navigation, tabs, chart, modals…)
├── pages/        Login, registration, dashboard and 404 pages
├── redux/        auth, finance, statistics, currency and global slices
├── routes/       Private, public and currency routes
├── services/     Shared Axios instance for the Wallet API
├── helpers/      Validation schemas and formatting helpers
├── hooks/        useMediaQuery
└── styles/       Global styles, fonts and design tokens
```
