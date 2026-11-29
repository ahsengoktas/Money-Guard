# 💰 Money Guard

**English** | [Türkçe](README.tr.md)

### Manage your finances. Simplify your life.

**Money Guard** is a responsive personal finance application for tracking income and expenses, monitoring balances, exploring spending patterns and viewing exchange rates. Developed by the two-person **FinDuo** team as part of the GoIT React team project.

🌐 **[Live Demo](https://ahsengoktas.github.io/Money-Guard/)** · 💻 **[GitHub Repository](https://github.com/ahsengoktas/Money-Guard)**

![Money Guard dashboard with balance, transactions and exchange rates](docs/images/dashboard.webp)

---

## ✨ Key Features

- 🔐 Registration, login and logout with form validation and protected routes
- 💰 Current balance and transaction history in one dashboard
- 📝 Add, edit and delete income and expense records with automatic balance updates
- 📊 Category-based expense charts, monthly and yearly filters, and financial summaries
- 💱 USD and EUR purchase and sale rates with one-hour caching
- 📱 Responsive layouts for mobile, tablet and desktop
- 🔔 Loading indicators, notifications and error handling

<details>
<summary>📊 Explore the Statistics screen</summary>

![Money Guard statistics with a category chart and period filters](docs/images/statistics.webp)

</details>

---

## 🛠 Tech Stack

| Area                 | Technologies                                                               |
| -------------------- | -------------------------------------------------------------------------- |
| Frontend             | `React` · `JavaScript` · `HTML5` · `CSS3` · `CSS Modules`                  |
| Routing & state      | `React Router` · `Redux Toolkit` · `React Redux` · `Redux Persist`         |
| Forms & validation   | `React Hook Form` · `Yup`                                                  |
| APIs & charts        | `Axios` · `Wallet API` · `Monobank API` · `Chart.js` · `react-chartjs-2`   |
| UI                   | `React Datepicker` · `React Toastify` · `React Loader Spinner`             |
| Tooling & deployment | `Vite` · `Oxlint` · `Prettier` · `Git` · `GitHub Actions` · `GitHub Pages` |

---

## 👥 Team & Contributions

| Team member       | Role               | Development areas                                                                                                           | Profiles                                                                                                |
| ----------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Ahsen Göktaş**  | Frontend Developer | Authentication · Dashboard & Navigation · Statistics · Repository Management & PR Integration                               | [GitHub](https://github.com/ahsengoktas) · [LinkedIn](https://www.linkedin.com/in/ahsengoktas/)         |
| **Zeynep Şimşek** | Frontend Developer | Transactions & Balance · Income & Expense Forms · Currency · Loader · Shared UI Foundations · Presentation Design & Content | [GitHub](https://github.com/simsekzeynep) · [LinkedIn](https://www.linkedin.com/in/zeynep-t-9207911a3/) |

We collaborated through feature branches, pull requests and code reviews to integrate our modules into a consistent product.

---

## 🏗 Project Structure

```text
src/
├── assets/       # Icons and optimized images
├── components/   # Reusable UI and feature components
├── helpers/      # Shared validation and statistics helpers
├── hooks/        # Custom React hooks
├── pages/        # Application pages
├── redux/        # Store, slices, selectors and async operations
├── routes/       # Public, private and currency route guards
├── services/     # Wallet API client
├── styles/       # Global styles, fonts and design tokens
├── app.jsx       # Application routes and loading state
└── main.jsx      # Application entry point and providers
```

### Technical Highlights

- Modular Redux architecture and authentication token persistence.
- Route-level lazy loading with React.lazy and Suspense.
- Separate authenticated Wallet API client and public currency requests, with caching, duplicate-request prevention and timeouts.
- Responsive CSS Modules, shared design tokens, SVG icons and WebP assets.
- Automated GitHub Pages deployment through GitHub Actions.

---

## 🚀 Getting Started

**Requirements:** Node.js 22.12+ and npm (the deployment workflow uses Node.js 22).

```bash
git clone https://github.com/ahsengoktas/Money-Guard.git
cd Money-Guard
npm ci
```

Create a `.env` file in the project root using `.env.template` as a reference:

```dotenv
VITE_API_URL=https://wallet.b.goit.study/api
VITE_CURRENCY_API_URL=https://api.monobank.ua/bank/currency
```

Use the API endpoints shown above. Both variables are needed for the corresponding API features. Vite exposes `VITE_` variables to the browser; never store private credentials in them.

```bash
npm run dev
```

Open the local address printed by Vite (usually `http://localhost:5173`).

| Command                        | Purpose                                                           |
| ------------------------------ | ----------------------------------------------------------------- |
| `npm run build`                | Production build                                                  |
| `npm run preview`              | Preview the production build                                      |
| `npm run lint`                 | Code quality check with Oxlint                                    |
| `npm run format`               | Format files with Prettier                                        |
| `npm run format:check`         | Check formatting without editing files                            |
| `node --test tests/*.test.mjs` | Run existing Node.js tests (in a shell supporting glob expansion) |

---

## ✅ Project Quality

**Responsive Design** · **Lazy Loading** · **WebP & SVG Assets** · **GitHub Actions Deployment**

The repository includes tests for currency, loader and statistics logic, together with linting and formatting tools.

### 📈 PageSpeed Insights Results

The following scores were recorded during the project evaluation and presented in the project presentation. All eight scores exceed the required minimum of 70/100.

| Metric         | 📱 Mobile  | 🖥️ Desktop |
| -------------- | :--------: | :--------: |
| Performance    | 🟢 **99**  | 🟢 **100** |
| Accessibility  | 🟢 **100** | 🟢 **100** |
| Best Practices | 🟢 **100** | 🟢 **100** |
| SEO            | 🟢 **91**  | 🟢 **91**  |

[Run a new PageSpeed Insights analysis](https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fahsengoktas.github.io%2FMoney-Guard%2F)

> Scores reflect the recorded evaluation, not a live measurement. Results may vary between runs.

---

## 📄 License & Attribution

This educational team project was developed as part of the [**GoIT**](https://goit.global/tr/) Full Stack Developer Program.

Money Guard uses the **Wallet API** for financial records and the **Monobank API** for exchange rates. Third-party services and assets remain subject to their respective providers' terms and licenses.

No separate open-source license is currently declared in the repository.

**© 2026 FinDuo**
