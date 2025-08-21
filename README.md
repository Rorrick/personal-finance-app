# 💰 Personal Finance Dashboard

A clean and interactive web application to help users track their income, expenses, and overall financial health. Built with Angular and ng2-charts, this app provides useful visual insights through pie and line charts, and a modern responsive design.

## 🔧 Features

- ✅ Add, edit, and delete income and expense transactions
- 📊 Visualize spending breakdown via a Pie Chart
- 📈 Track monthly expense trends with a Line Chart
- 💵 Dynamic calculations of:
  - Total income
  - Total expenses
  - Current balance
- 📋 Transaction history table with enhanced styling
- 💡 Responsive and mobile-friendly layout
- 🎨 Themed with modern SCSS design

## 🖼️ Preview

![App Preview](https://Rorrick.github.io/personal-finance-app/assets/preview.png)  
_(Add a screenshot of your app here if hosted)_

## 🚀 Live Demo

Hosted on GitHub Pages:  
🔗 [https://Rorrick.github.io/personal-finance-app](https://Rorrick.github.io/personal-finance-app)

## 🛠️ Technologies Used

- **Angular 18+**
- **TypeScript**
- **ng2-charts** (wrapper for Chart.js)
- **SCSS** for styling
- **LocalStorage** for persistent transaction data

## 📁 Project Structure

```bash
src/
├── app/
│   ├── components/
│   │   ├── income-card/
│   │   ├── expenses-card/
│   │   ├── balance-card/
│   │   ├── add-transaction/
│   │   ├── transaction-history/
│   │   ├── spending-chart/
│   │   └── line-chart/
│   ├── services/
│   │   └── transaction.service.ts
│   └── app.component.ts
└── styles.scss
# Clone the repo
git clone https://github.com/Rorrick/personal-finance-app.git

# Navigate to project folder
cd personal-finance-app

# Install dependencies
npm install

# Run locally
ng serve

# Build for production
ng build --base-href "https://Rorrick.github.io/personal-finance-app/"

# Deploy to GitHub Pages
npx angular-cli-ghpages --dir=dist/personal-finance-app
