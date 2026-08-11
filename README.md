<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Budget Calculator Pro</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Outfit:wght@500;600;700&display=swap" rel="stylesheet">
<style>
  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  :root {
    --bg-1: #7c3aed;
    --bg-2: #ec4899;
    --accent: #7c3aed;
    --accent-light: #f3e8ff;
    --accent-dark: #5b21b6;
    --ink: #1c1b29;
    --ink-soft: #6b6880;
    --ink-faint: #a29fb5;
    --card: #ffffff;
    --page: #f8f5ff;
    --border: #e9d5ff;
    --success: #10b981;
    --success-bg: #d1fae5;
    --danger: #ef4444;
    --danger-bg: #fee2e2;
    --radius-lg: 20px;
    --radius-md: 14px;
    --radius-sm: 10px;
    --shadow-soft: 0 1px 2px rgba(28,27,41,0.04), 0 8px 24px rgba(28,27,41,0.06);
    --shadow-lift: 0 4px 10px rgba(124,58,237,0.18), 0 12px 32px rgba(124,58,237,0.14);
  }

  body {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    background: radial-gradient(circle at 20% 50%, rgba(124,58,237,0.15), transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(236,72,153,0.12), transparent 45%),
                linear-gradient(180deg, #f8f5ff 0%, #faf5ff 100%);
    color: var(--ink);
    padding: 3rem 1.25rem;
    line-height: 1.6;
    min-height: 100vh;
  }

  .container {
    max-width: 900px;
    margin: 0 auto;
  }

  header {
    margin-bottom: 2rem;
    text-align: center;
  }

  .badge-icon {
    width: 56px;
    height: 56px;
    border-radius: 16px;
    background: linear-gradient(135deg, #7c3aed, #ec4899);
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 1rem;
    box-shadow: 0 8px 24px rgba(124,58,237,0.3);
  }

  .badge-icon svg {
    width: 28px;
    height: 28px;
    stroke: #fff;
  }

  h1 {
    font-family: 'Outfit', sans-serif;
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 8px;
    color: var(--ink);
  }

  header p {
    font-size: 15px;
    color: var(--ink-soft);
  }

  .storage-note {
    display: inline-block;
    margin-top: 10px;
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: var(--accent-dark);
    background: var(--accent-light);
    padding: 6px 12px;
    border-radius: 999px;
  }

  .card {
    background: var(--card);
    border-radius: var(--radius-lg);
    border: 1.5px solid var(--border);
    padding: 1.75rem;
    margin-bottom: 1.5rem;
    box-shadow: 0 2px 8px rgba(124,58,237,0.06);
  }

  .section-label {
    font-size: 12px;
    color: var(--accent-dark);
    font-weight: 700;
    margin-bottom: 1rem;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .section-label svg {
    width: 14px;
    height: 14px;
    stroke: var(--accent);
  }

  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
    margin-bottom: 1.5rem;
  }

  label {
    font-size: 13px;
    color: var(--ink-soft);
    margin-bottom: 7px;
    font-weight: 500;
    display: block;
  }

  .input-wrap {
    position: relative;
    display: flex;
    align-items: stretch;
    gap: 8px;
  }

  input, select {
    width: 100%;
    padding: 11px 13px;
    border: 1.5px solid var(--border);
    border-radius: var(--radius-sm);
    font-size: 14px;
    background: #fbfaff;
    color: var(--ink);
    font-family: inherit;
    font-weight: 500;
    position: relative;
    z-index: 1;
  }

  select {
    cursor: pointer;
    appearance: none;
    padding-right: 35px;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%235b21b6' d='M1 4l5 4 5-4'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 10px center;
    padding-right: 30px;
  }

  input:focus, select:focus {
    outline: none;
    border-color: var(--accent);
    background-color: #fff;
    box-shadow: 0 0 0 4px var(--accent-light);
  }

  select:focus {
    background-color: #fff;
  }

  .prefix-right {
    position: absolute;
    right: 6px;
    top: 50%;
    transform: translateY(-50%);
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    color: var(--accent-dark);
    background: var(--accent-light);
    padding: 5px 9px;
    border-radius: 7px;
    pointer-events: none;
    z-index: 2;
  }

  button.btn-primary {
    width: 100%;
    padding: 16px 24px;
    background: linear-gradient(135deg, #7c3aed, #ec4899);
    color: #fff;
    border: none;
    border-radius: var(--radius-md);
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    margin-bottom: 1.5rem;
    transition: all 0.25s;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    box-shadow: 0 4px 15px rgba(124,58,237,0.3);
  }

  button.btn-primary:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 25px rgba(124,58,237,0.4);
  }

  .results {
    display: none;
  }

  .results.visible {
    display: block;
  }

  .metric-card {
    background: linear-gradient(135deg, #ffffff, #f8f5ff);
    border-radius: var(--radius-md);
    border: 1px solid #e9d5ff;
    padding: 1.1rem;
    box-shadow: 0 2px 8px rgba(124,58,237,0.05);
  }

  .metric-label {
    font-size: 12px;
    color: var(--ink-faint);
    margin-bottom: 8px;
    font-weight: 600;
    text-transform: uppercase;
  }

  .metric-value {
    font-size: 24px;
    font-weight: 700;
    color: var(--ink);
  }

  .tabs {
    display: flex;
    gap: 8px;
    margin-bottom: 1.5rem;
    border-bottom: 2px solid var(--border);
  }

  .tab-btn {
    padding: 12px 16px;
    background: transparent;
    border: none;
    border-bottom: 3px solid transparent;
    color: var(--ink-soft);
    font-weight: 600;
    font-size: 13px;
    cursor: pointer;
    transition: all 0.2s;
  }

  .tab-btn.active {
    color: var(--accent);
    border-bottom-color: var(--accent);
  }

  .tab-content {
    display: none;
  }

  .tab-content.active {
    display: block;
  }

  .progress-bar {
    width: 100%;
    height: 10px;
    background: #e5e7eb;
    border-radius: 5px;
    overflow: hidden;
    margin: 1rem 0;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #7c3aed, #ec4899);
    border-radius: 5px;
    transition: width 0.4s ease;
  }

  .goal-card {
    background: linear-gradient(135deg, #f3e8ff, #fce7f3);
    border: 1px solid #e9d5ff;
    border-radius: var(--radius-md);
    padding: 1.25rem;
    margin-bottom: 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .add-goal-form {
    background: #f0fdf4;
    border: 1.5px dashed #86efac;
    border-radius: var(--radius-md);
    padding: 1.25rem;
    margin-top: 1.5rem;
  }

  .form-group {
    margin-bottom: 10px;
  }

  .form-group input {
    width: 100%;
    padding: 10px;
    border: 1.5px solid #86efac;
    border-radius: var(--radius-sm);
    font-size: 13px;
  }

  .add-btn {
    width: 100%;
    padding: 10px;
    background: #22c55e;
    color: white;
    border: none;
    border-radius: var(--radius-sm);
    font-weight: 600;
    cursor: pointer;
    margin-top: 10px;
  }

  .add-btn:hover {
    background: #16a34a;
  }

  .history-item {
    background: #f3e8ff;
    border: 1px solid #e9d5ff;
    border-radius: var(--radius-md);
    padding: 1rem;
    margin-bottom: 0.8rem;
    display: flex;
    justify-content: space-between;
    cursor: pointer;
    transition: all 0.2s;
  }

  .history-item:hover {
    transform: translateX(4px);
    box-shadow: 0 4px 12px rgba(124,58,237,0.15);
  }

  @media (max-width: 480px) {
    .grid-2 {
      grid-template-columns: 1fr;
    }
  }

  .chart-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-top: 1.5rem;
    align-items: center;
  }

  .pie-canvas {
    display: flex;
    justify-content: center;
  }

  .pie-legend {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .legend-item {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 13px;
  }

  .legend-color {
    width: 16px;
    height: 16px;
    border-radius: 3px;
    flex-shrink: 0;
  }

  .legend-text {
    flex: 1;
  }

  .legend-percent {
    font-weight: 700;
    color: var(--accent);
    min-width: 40px;
    text-align: right;
  }

  .templates-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
    margin-top: 1.5rem;
  }

  .template-card {
    background: linear-gradient(135deg, #f3e8ff, #fce7f3);
    border: 1.5px solid #e9d5ff;
    border-radius: var(--radius-md);
    padding: 1.25rem;
    cursor: pointer;
    transition: all 0.2s;
    text-align: center;
  }

  .template-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 20px rgba(124,58,237,0.2);
    border-color: var(--accent);
  }

  .template-icon {
    font-size: 32px;
    margin-bottom: 0.5rem;
  }

  .template-name {
    font-weight: 700;
    color: var(--ink);
    margin-bottom: 0.5rem;
  }

  .template-desc {
    font-size: 12px;
    color: var(--ink-soft);
    line-height: 1.4;
  }

  @media (max-width: 480px) {
    .chart-container {
      grid-template-columns: 1fr;
    }

    .templates-grid {
      grid-template-columns: 1fr;
    }
  }

  .advice-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1rem;
    margin-top: 1.5rem;
  }

  .advice-card {
    background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
    border: 1.5px solid #fcd34d;
    border-radius: var(--radius-md);
    padding: 1.25rem;
    box-shadow: 0 4px 12px rgba(217, 119, 6, 0.1);
  }

  .advice-card.success {
    background: linear-gradient(135deg, #d1fae5 0%, #a7f3d0 100%);
    border-color: #6ee7b7;
  }

  .advice-card.warning {
    background: linear-gradient(135deg, #fee2e2 0%, #fecaca 100%);
    border-color: #fca5a5;
  }

  .advice-card.info {
    background: linear-gradient(135deg, #cffafe 0%, #a5f3fc 100%);
    border-color: #67e8f9;
  }

  .advice-header {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 0.75rem;
  }

  .advice-icon {
    font-size: 24px;
  }

  .advice-title {
    font-weight: 700;
    font-size: 14px;
    color: #78350f;
  }

  .advice-card.success .advice-title {
    color: #065f46;
  }

  .advice-card.warning .advice-title {
    color: #7c2d12;
  }

  .advice-card.info .advice-title {
    color: #164e63;
  }

  .advice-text {
    font-size: 13px;
    line-height: 1.5;
    color: #78350f;
  }

  .advice-card.success .advice-text {
    color: #047857;
  }

  .advice-card.warning .advice-text {
    color: #92400e;
  }

  .advice-card.info .advice-text {
    color: #164e63;
  }

  .advice-list {
    margin-top: 0.5rem;
    padding-left: 1.5rem;
  }

  .advice-list li {
    font-size: 12px;
    margin-bottom: 0.3rem;
  }

  .button-group {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    margin-bottom: 1.5rem;
  }

  .btn-reset {
    background: linear-gradient(135deg, #ef4444, #f97316);
  }

  .btn-reset:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 25px rgba(239, 68, 68, 0.4);
  }

  @media (max-width: 480px) {
    .button-group {
      grid-template-columns: 1fr;
    }
  }

  .modal {
    display: none;
    position: fixed;
    z-index: 1000;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
    animation: fadeIn 0.2s ease;
  }

  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  .modal-content {
    background-color: var(--card);
    margin: 10% auto;
    padding: 2rem;
    border-radius: var(--radius-lg);
    width: 90%;
    max-width: 500px;
    box-shadow: 0 8px 32px rgba(124, 58, 237, 0.3);
    animation: slideIn 0.3s ease;
  }

  @keyframes slideIn {
    from {
      transform: translateY(-50px);
      opacity: 0;
    }
    to {
      transform: translateY(0);
      opacity: 1;
    }
  }

  .modal-header {
    font-size: 20px;
    font-weight: 700;
    margin-bottom: 1.5rem;
    color: var(--ink);
  }

  .modal-input {
    width: 100%;
    padding: 12px 14px;
    border: 1.5px solid var(--border);
    border-radius: var(--radius-sm);
    font-size: 14px;
    background: #fbfaff;
    color: var(--ink);
    font-family: inherit;
    font-weight: 500;
    margin-bottom: 1.5rem;
  }

  .modal-input:focus {
    outline: none;
    border-color: var(--accent);
    box-shadow: 0 0 0 4px var(--accent-light);
  }

  .modal-buttons {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }

  .modal-btn {
    padding: 12px 16px;
    border: none;
    border-radius: var(--radius-md);
    font-weight: 600;
    cursor: pointer;
    font-size: 14px;
    transition: all 0.2s;
  }

  .modal-btn-save {
    background: linear-gradient(135deg, #7c3aed, #ec4899);
    color: white;
  }

  .modal-btn-save:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(124, 58, 237, 0.3);
  }

  .modal-btn-cancel {
    background: #e9d5ff;
    color: var(--accent-dark);
  }

  .modal-btn-cancel:hover {
    background: #e0c7ff;
  }

  .saved-budget-card {
    background: linear-gradient(135deg, #f3e8ff, #fce7f3);
    border: 1.5px solid #e9d5ff;
    border-radius: var(--radius-md);
    padding: 1.25rem;
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
  }

  .saved-budget-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 20px rgba(124, 58, 237, 0.2);
    border-color: var(--accent);
  }

  .budget-card-name {
    font-weight: 700;
    color: var(--ink);
    margin-bottom: 0.5rem;
    font-size: 15px;
  }

  .budget-card-date {
    font-size: 12px;
    color: var(--ink-faint);
    margin-bottom: 0.75rem;
  }

  .budget-card-stats {
    font-size: 12px;
    line-height: 1.6;
    color: var(--ink-soft);
    margin-bottom: 0.75rem;
  }

  .budget-card-stat {
    display: flex;
    justify-content: space-between;
    margin-bottom: 0.25rem;
  }

  .budget-card-stat-label {
    color: var(--ink-faint);
  }

  .budget-card-stat-value {
    font-weight: 600;
    color: var(--accent);
  }

  .budget-card-actions {
    display: flex;
    gap: 0.5rem;
    margin-top: 0.75rem;
  }

  .budget-card-action {
    flex: 1;
    padding: 6px 10px;
    border: none;
    border-radius: 6px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
  }

  .budget-card-load {
    background: linear-gradient(135deg, #7c3aed, #ec4899);
    color: white;
  }

  .budget-card-load:hover {
    transform: scale(1.05);
  }

  .budget-card-delete {
    background: #fee2e2;
    color: #ef4444;
  }

  .budget-card-delete:hover {
    background: #fecaca;
  }
</style>
</head>
<body>

<div class="container">
  <header>
    <div class="badge-icon">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/><path d="M12 3v18"/></svg>
    </div>
    <h1>Budget Calculator Pro</h1>
    <p>Smart budgeting with analytics, goals, and history tracking</p>
    <span class="storage-note">No account needed · saved on this device</span>
  </header>

  <div class="card">
    <p class="section-label">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 12h20M2 12a10 10 0 0 1 20 0M2 12a10 10 0 0 0 20 0"/></svg>
      Currency & Income
    </p>
    <div class="grid-2">
      <div>
        <label>Budget Currency</label>
        <select id="budgetCountry"></select>
      </div>
      <div>
        <label>Spend Currency</label>
        <select id="spendCountry"></select>
      </div>
    </div>
    <div class="grid-2">
      <div>
        <label>Exchange Rate</label>
        <div class="input-wrap">
          <div style="position:relative; flex:1;">
            <input type="number" id="exchangeRate" step="0.0001" min="0" onchange="updateReverseRate()">
            <span class="prefix-right" id="rateCurrencyTag">EUR</span>
          </div>
          <button type="button" onclick="refreshRate()" style="flex-shrink: 0; width: 42px; background: #f3e8ff; border: 1.5px solid #e9d5ff; border-radius: var(--radius-sm); cursor: pointer;">🔄</button>
        </div>
        <p id="reverseRate" style="font-size: 12px; color: var(--ink-soft); margin-top: 6px; text-align: center; background: #f8f5ff; padding: 8px; border-radius: 6px;"></p>
      </div>
      <div>
        <label>Monthly Income</label>
        <div style="position:relative;">
          <input type="number" id="income" placeholder="3000" step="0.01">
          <span class="prefix-right" id="incomeCurrencyTag">USD</span>
        </div>
      </div>
    </div>
  </div>

  <div class="card">
    <p class="section-label">Monthly Expenses</p>
    <div class="grid-2">
      <div>
        <label>Food</label>
        <input type="number" id="food" placeholder="400" step="0.01">
      </div>
      <div>
        <label>Housing</label>
        <input type="number" id="housing" placeholder="1200" step="0.01">
      </div>
      <div>
        <label>Rent</label>
        <input type="number" id="rent" placeholder="800" step="0.01">
      </div>
      <div>
        <label>Education</label>
        <input type="number" id="education" placeholder="300" step="0.01">
      </div>
      <div>
        <label>Electricity</label>
        <input type="number" id="electricity" placeholder="150" step="0.01">
      </div>
      <div>
        <label>Transportation</label>
        <input type="number" id="transportation" placeholder="200" step="0.01">
      </div>
      <div>
        <label>Internet</label>
        <input type="number" id="internet" placeholder="50" step="0.01">
      </div>
      <div>
        <label>Emergency</label>
        <input type="number" id="emergency" placeholder="200" step="0.01">
      </div>
    </div>
    <div>
      <label>Goal Amount (what you want to save for)</label>
      <input type="number" id="goal" placeholder="5000" step="0.01">
    </div>
  </div>

  <div class="button-group">
    <button class="btn-primary" onclick="calculateBudget()">
      <span>📊 Calculate Budget</span>
    </button>
    <button class="btn-primary btn-reset" onclick="resetExpenses()">
      <span>🔄 Reset Expenses</span>
    </button>
  </div>

  <div class="card" id="savedBudgetsSection">
    <p class="section-label">📁 My Saved Budgets</p>
    <div id="savedBudgetsList" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 1rem; margin-bottom: 1.5rem;"></div>
    <div id="noBudgetsMsg" style="text-align: center; padding: 2rem; color: var(--ink-soft);">
      <p style="font-size: 14px;">📊 No saved budgets yet. Calculate and save a budget to see it here!</p>
    </div>
  </div>

  <div class="results" id="results">
    <div class="card">
      <p class="section-label">Results</p>
      <div class="grid-2">
        <div class="metric-card">
          <div class="metric-label">Total Outflow</div>
          <div class="metric-value" id="totalOutflow">0</div>
        </div>
        <div class="metric-card">
          <div class="metric-label">Monthly Savings</div>
          <div class="metric-value" id="monthlySavings">0</div>
        </div>
        <div class="metric-card">
          <div class="metric-label">Savings Rate</div>
          <div class="metric-value" id="savingsRate">0%</div>
        </div>
        <div class="metric-card">
          <div class="metric-label">Months to Goal</div>
          <div class="metric-value" id="monthsToGoal">0</div>
        </div>
      </div>
    </div>

    <div class="card">
      <p class="section-label">📈 Tracking & Goals</p>
      <button class="add-btn" style="background: linear-gradient(135deg, #7c3aed, #ec4899); margin-bottom: 1rem; color: white;" onclick="openSaveBudgetModal()">💾 Save This Budget</button>
      
      <div class="tabs">
        <button class="tab-btn active" onclick="openTab(event, 'savings-tab')">Savings Progress</button>
        <button class="tab-btn" onclick="openTab(event, 'goals-tab')">My Goals</button>
        <button class="tab-btn" onclick="openTab(event, 'history-tab')">History</button>
      </div>

      <div id="savings-tab" class="tab-content active">
        <p style="font-weight: 600; margin-bottom: 0.5rem;">Goal Progress</p>
        <div class="progress-bar">
          <div class="progress-fill" id="goalProgressBar" style="width: 0%"></div>
        </div>
        <p id="goalProgress" style="font-size: 13px; color: var(--ink-soft); margin-top: 0.5rem;"></p>
        <button class="add-btn" style="background: #0ea5e9; margin-top: 1rem;" onclick="saveToHistory()">💾 Save to History</button>

        <p style="font-weight: 600; margin-top: 2rem; margin-bottom: 1rem;">📊 Monthly Savings Tracking</p>
        <div style="background: #f8f5ff; border-radius: var(--radius-md); padding: 1.5rem;">
          <canvas id="savingsChart" width="400" height="200" style="width: 100%; height: auto;"></canvas>
        </div>
        <div id="savingsStats" style="margin-top: 1rem; font-size: 13px; color: var(--ink-soft);"></div>
      </div>

      <div id="goals-tab" class="tab-content">
        <div id="goalsList"></div>
        <div class="add-goal-form">
          <p style="font-weight: 600; margin-bottom: 1rem;">Add New Goal</p>
          <div class="form-group">
            <input type="text" id="goalName" placeholder="Goal name (e.g., Vacation)">
          </div>
          <div class="form-group">
            <input type="number" id="goalAmount" placeholder="Target amount" step="0.01">
          </div>
          <button class="add-btn" onclick="addGoal()">+ Add Goal</button>
        </div>
      </div>

      <div id="history-tab" class="tab-content">
        <div id="historyList"></div>
      </div>
    </div>

    <div class="card" style="margin-top: 1.5rem;">
      <p class="section-label">📊 Expense Breakdown Analysis</p>
      <div class="chart-container">
        <div class="pie-canvas">
          <canvas id="expenseChart" width="250" height="250"></canvas>
        </div>
        <div class="pie-legend" id="expenseLegend"></div>
      </div>
    </div>
  </div>

  <div class="card" style="margin-top: 1.5rem;">
    <p class="section-label">📋 Budget Templates</p>
    <p style="font-size: 13px; color: var(--ink-soft); margin-bottom: 1.5rem;">Choose a template to get started quickly</p>
    <div class="templates-grid" id="templatesGrid"></div>
  </div>

  <div class="card" style="margin-top: 1.5rem;">
    <p class="section-label">💡 Financial Tips & Advice</p>
    <p style="font-size: 13px; color: var(--ink-soft); margin-bottom: 1.5rem;">Personalized insights based on your budget</p>
    <div class="advice-container" id="adviceContainer"></div>
  </div>
</div>

<!-- Save Budget Modal -->
<div id="saveBudgetModal" class="modal">
  <div class="modal-content">
    <div class="modal-header">💾 Save This Budget</div>
    <input type="text" id="budgetNameInput" class="modal-input" placeholder="e.g., November 2024, Monthly Plan, Emergency Budget" autofocus>
    <div class="modal-buttons">
      <button class="modal-btn modal-btn-save" onclick="confirmSaveBudget()">Save Budget</button>
      <button class="modal-btn modal-btn-cancel" onclick="closeSaveBudgetModal()">Cancel</button>
    </div>
  </div>
</div>

<script>
  const countries = [
    { code: 'us', name: 'United States', currency: 'USD', rate: 1.00 },
    { code: 'eg', name: 'Egypt', currency: 'EGP', rate: 50.25 },
    { code: 'sd', name: 'Sudan', currency: 'SDG', rate: 600.00 },
    { code: 'gb', name: 'United Kingdom', currency: 'GBP', rate: 0.7445 },
    { code: 'eu', name: 'Europe', currency: 'EUR', rate: 0.8600 },
    { code: 'de', name: 'Germany', currency: 'EUR', rate: 0.8600 },
    { code: 'jp', name: 'Japan', currency: 'JPY', rate: 156.76 },
    { code: 'ca', name: 'Canada', currency: 'CAD', rate: 1.4044 },
    { code: 'au', name: 'Australia', currency: 'AUD', rate: 1.4283 },
    { code: 'in', name: 'India', currency: 'INR', rate: 83.15 },
    { code: 'br', name: 'Brazil', currency: 'BRL', rate: 5.1200 },
    { code: 'mx', name: 'Mexico', currency: 'MXN', rate: 17.50 },
    { code: 'ch', name: 'Switzerland', currency: 'CHF', rate: 0.8101 },
    { code: 'se', name: 'Sweden', currency: 'SEK', rate: 9.5596 },
    { code: 'sg', name: 'Singapore', currency: 'SGD', rate: 1.3450 },
    { code: 'hk', name: 'Hong Kong', currency: 'HKD', rate: 7.8420 },
    { code: 'nz', name: 'New Zealand', currency: 'NZD', rate: 1.7033 },
    { code: 'kr', name: 'South Korea', currency: 'KRW', rate: 1429.50 },
    { code: 'cn', name: 'China', currency: 'CNY', rate: 6.7527 },
    { code: 'th', name: 'Thailand', currency: 'THB', rate: 33.42 },
    { code: 'id', name: 'Indonesia', currency: 'IDR', rate: 16285.00 },
    { code: 'ph', name: 'Philippines', currency: 'PHP', rate: 59.80 },
    { code: 'my', name: 'Malaysia', currency: 'MYR', rate: 4.7150 },
    { code: 'pk', name: 'Pakistan', currency: 'PKR', rate: 277.83 },
    { code: 'bd', name: 'Bangladesh', currency: 'BDT', rate: 123.50 },
    { code: 'ae', name: 'United Arab Emirates', currency: 'AED', rate: 3.6730 },
    { code: 'sa', name: 'Saudi Arabia', currency: 'SAR', rate: 3.7425 },
    { code: 'za', name: 'South Africa', currency: 'ZAR', rate: 18.50 },
    { code: 'ng', name: 'Nigeria', currency: 'NGN', rate: 1550.00 },
    { code: 'ke', name: 'Kenya', currency: 'KES', rate: 129.50 },
    { code: 'ar', name: 'Argentina', currency: 'ARS', rate: 1000.00 },
    { code: 'cl', name: 'Chile', currency: 'CLP', rate: 945.80 },
    { code: 'co', name: 'Colombia', currency: 'COP', rate: 4100.00 },
    { code: 'pe', name: 'Peru', currency: 'PEN', rate: 3.75 },
    { code: 'no', name: 'Norway', currency: 'NOK', rate: 10.80 },
    { code: 'dk', name: 'Denmark', currency: 'DKK', rate: 6.87 },
    { code: 'pl', name: 'Poland', currency: 'PLN', rate: 4.1850 },
    { code: 'cz', name: 'Czech Republic', currency: 'CZK', rate: 23.82 },
    { code: 'hu', name: 'Hungary', currency: 'HUF', rate: 380.00 },
    { code: 'tr', name: 'Turkey', currency: 'TRY', rate: 33.50 }
  ];

  let goals = [];
  let history = [];
  let currentBudget = null;
  let savedBudgets = [];

  const budgetTemplates = [
    {
      name: 'Student',
      icon: '🎓',
      desc: 'Budget for students',
      values: { food: 200, housing: 400, rent: 0, education: 300, electricity: 100, transportation: 100, internet: 50, emergency: 100 }
    },
    {
      name: 'Family',
      icon: '👨‍👩‍👧‍👦',
      desc: 'Complete family budget',
      values: { food: 800, housing: 2000, rent: 0, education: 600, electricity: 300, transportation: 400, internet: 100, emergency: 500 }
    },
    {
      name: 'Freelancer',
      icon: '💼',
      desc: 'Self-employed budget',
      values: { food: 400, housing: 1000, rent: 0, education: 200, electricity: 150, transportation: 300, internet: 100, emergency: 200 }
    },
    {
      name: 'Employee',
      icon: '💻',
      desc: 'Fixed salary budget',
      values: { food: 500, housing: 1500, rent: 0, education: 200, electricity: 200, transportation: 300, internet: 75, emergency: 300 }
    },
    {
      name: 'Retired',
      icon: '🏖️',
      desc: 'Fixed income budget',
      values: { food: 300, housing: 800, rent: 0, education: 0, electricity: 150, transportation: 150, internet: 50, emergency: 200 }
    },
    {
      name: 'Entrepreneur',
      icon: '🚀',
      desc: 'Startup/Business budget',
      values: { food: 600, housing: 1200, rent: 500, education: 400, electricity: 200, transportation: 400, internet: 150, emergency: 400 }
    }
  ];

  // Custom rates override for specific currency pairs
  const customRates = {
    'eg_sd': 116  // 1 EGP = 116 SDG
  };

  function populateCountries() {
    const budgetSelect = document.getElementById('budgetCountry');
    const spendSelect = document.getElementById('spendCountry');
    
    countries.forEach(c => {
      budgetSelect.innerHTML += `<option value="${c.code}">${c.name} (${c.currency})</option>`;
      spendSelect.innerHTML += `<option value="${c.code}">${c.name} (${c.currency})</option>`;
    });

    budgetSelect.value = 'us';
    spendSelect.value = 'eg';
    updateRate();
  }

  function getCountry(code) {
    return countries.find(c => c.code === code);
  }

  function updateRate() {
    const budget = getCountry(document.getElementById('budgetCountry').value);
    const spend = getCountry(document.getElementById('spendCountry').value);
    
    // Check for custom rate override - both directions
    const customKeyForward = `${budget.code}_${spend.code}`;
    const customKeyReverse = `${spend.code}_${budget.code}`;
    let rate;
    
    if (customRates[customKeyForward]) {
      // Forward custom rate exists (e.g., EGP -> SDG)
      rate = customRates[customKeyForward];
    } else if (customRates[customKeyReverse]) {
      // Reverse custom rate exists (e.g., SDG -> EGP, but we have EGP -> SDG)
      rate = 1 / customRates[customKeyReverse];
    } else {
      // No custom rate, calculate from base rates
      rate = spend.rate / budget.rate;
    }
    
    document.getElementById('exchangeRate').value = rate.toFixed(4);
    document.getElementById('rateCurrencyTag').textContent = spend.currency;
    document.getElementById('incomeCurrencyTag').textContent = budget.currency;
    updateReverseRate();
  }

  function updateReverseRate() {
    const budget = getCountry(document.getElementById('budgetCountry').value);
    const spend = getCountry(document.getElementById('spendCountry').value);
    const rate = parseFloat(document.getElementById('exchangeRate').value);

    if (!rate || rate <= 0) {
      document.getElementById('reverseRate').innerHTML = '';
      return;
    }

    const reverseRate = (1 / rate).toFixed(6);
    document.getElementById('reverseRate').innerHTML = `
      <strong>💱 1 ${spend.currency} = ${reverseRate} ${budget.currency}</strong>
    `;
  }

  function drawPieChart(expenses, currency) {
    const canvas = document.getElementById('expenseChart');
    if (!canvas) return;

    const ctx = canvas.getContext('2d');
    const centerX = canvas.width / 2;
    const centerY = canvas.height / 2;
    const radius = 80;

    const data = [
      { label: 'Food', value: expenses.food, color: '#f97316' },
      { label: 'Housing', value: expenses.housing, color: '#06b6d4' },
      { label: 'Rent', value: expenses.rent, color: '#8b5cf6' },
      { label: 'Education', value: expenses.education, color: '#ec4899' },
      { label: 'Electricity', value: expenses.electricity, color: '#eab308' },
      { label: 'Transportation', value: expenses.transportation, color: '#10b981' },
      { label: 'Internet', value: expenses.internet, color: '#f43f5e' },
      { label: 'Emergency', value: expenses.emergency, color: '#6366f1' }
    ].filter(item => item.value > 0);

    const total = data.reduce((sum, item) => sum + item.value, 0);

    // Clear canvas
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    if (total <= 0) {
      document.getElementById('expenseLegend').innerHTML = '';
      return;
    }

    // Draw pie slices
    let currentAngle = -Math.PI / 2;
    data.forEach(item => {
      const sliceAngle = (item.value / total) * Math.PI * 2;

      // Draw slice
      ctx.fillStyle = item.color;
      ctx.beginPath();
      ctx.moveTo(centerX, centerY);
      ctx.arc(centerX, centerY, radius, currentAngle, currentAngle + sliceAngle);
      ctx.closePath();
      ctx.fill();

      // Draw border
      ctx.strokeStyle = '#fff';
      ctx.lineWidth = 2;
      ctx.stroke();

      currentAngle += sliceAngle;
    });

    // Draw legend
    const legendHtml = data.map(item => {
      const percentage = ((item.value / total) * 100).toFixed(1);
      return `
        <div class="legend-item">
          <div class="legend-color" style="background-color: ${item.color};"></div>
          <div class="legend-text">${item.label}</div>
          <div class="legend-percent">${percentage}%</div>
        </div>
      `;
    }).join('');

    document.getElementById('expenseLegend').innerHTML = legendHtml;
  }

  function refreshRate() {
    alert('Live rates feature available soon! 🌐');
  }

  function resetExpenses() {
    document.getElementById('food').value = '';
    document.getElementById('housing').value = '';
    document.getElementById('rent').value = '';
    document.getElementById('education').value = '';
    document.getElementById('electricity').value = '';
    document.getElementById('transportation').value = '';
    document.getElementById('internet').value = '';
    document.getElementById('emergency').value = '';
    document.getElementById('goal').value = '';
  }

  function calculateBudget() {
    const budget = getCountry(document.getElementById('budgetCountry').value);
    const spend = getCountry(document.getElementById('spendCountry').value);
    const rate = parseFloat(document.getElementById('exchangeRate').value);
    const income = parseFloat(document.getElementById('income').value);
    const goal = parseFloat(document.getElementById('goal').value);

    const food = parseFloat(document.getElementById('food').value) || 0;
    const housing = parseFloat(document.getElementById('housing').value) || 0;
    const rent = parseFloat(document.getElementById('rent').value) || 0;
    const education = parseFloat(document.getElementById('education').value) || 0;
    const electricity = parseFloat(document.getElementById('electricity').value) || 0;
    const transportation = parseFloat(document.getElementById('transportation').value) || 0;
    const internet = parseFloat(document.getElementById('internet').value) || 0;
    const emergency = parseFloat(document.getElementById('emergency').value) || 0;

    if (!income || !goal) {
      alert('Please fill in income and goal amount');
      return;
    }

    const totalExpenses = food + housing + rent + education + electricity + transportation + internet + emergency;
    const incomeInSpend = income * rate;
    const savings = incomeInSpend - totalExpenses;
    const savingsRate = ((savings / incomeInSpend) * 100).toFixed(1);
    const monthsToGoal = savings > 0 ? Math.ceil(goal / savings) : 0;

    document.getElementById('totalOutflow').textContent = totalExpenses.toLocaleString(undefined, {maximumFractionDigits: 2}) + ' ' + spend.currency;
    document.getElementById('monthlySavings').textContent = savings.toLocaleString(undefined, {maximumFractionDigits: 2}) + ' ' + spend.currency;
    document.getElementById('savingsRate').textContent = savingsRate + '%';
    document.getElementById('monthsToGoal').textContent = monthsToGoal + ' months';

    const progress = Math.min((savings / goal * 100), 100);
    document.getElementById('goalProgressBar').style.width = progress + '%';
    document.getElementById('goalProgress').textContent = `Progress: ${progress.toFixed(1)}% complete. ${savings > 0 ? `Save ${savings.toLocaleString(undefined, {maximumFractionDigits: 2})} every month to reach your goal in ${monthsToGoal} months.` : 'Income below expenses!'}`;

    currentBudget = {
      date: new Date().toLocaleDateString(),
      budget: budget.currency,
      spend: spend.currency,
      income: income,
      expenses: totalExpenses,
      savings: savings,
      goal: goal
    };

    document.getElementById('results').classList.add('visible');
    displayGoals();
    displayHistory();
    
    // Draw expense pie chart
    drawPieChart({
      food, housing, rent, education, electricity, transportation, internet, emergency
    }, spend.currency);

    // Generate personalized advice
    generateAdvices(incomeInSpend, {
      food, housing, rent, education, electricity, transportation, internet, emergency
    }, savings, savingsRate, goal);
  }

  function addGoal() {
    const name = document.getElementById('goalName').value;
    const amount = parseFloat(document.getElementById('goalAmount').value);
    if (!name || !amount) {
      alert('Fill in goal name and amount');
      return;
    }
    goals.push({id: Date.now(), name, amount, current: 0});
    document.getElementById('goalName').value = '';
    document.getElementById('goalAmount').value = '';
    saveGoals();
    displayGoals();
  }

  function displayGoals() {
    const list = document.getElementById('goalsList');
    list.innerHTML = goals.length ? goals.map(g => `
      <div class="goal-card">
        <div>
          <strong>${g.name}</strong><br>
          <small>${(g.current / g.amount * 100).toFixed(1)}% - ${g.current.toLocaleString(undefined, {maximumFractionDigits: 2})} / ${g.amount.toLocaleString(undefined, {maximumFractionDigits: 2})}</small>
        </div>
        <button onclick="deleteGoal(${g.id})" style="background: #ef4444; color: white; border: none; padding: 6px 12px; border-radius: 4px; cursor: pointer;">Delete</button>
      </div>
    `).join('') : '<p style="color: var(--ink-soft);">No goals yet. Add one below!</p>';
  }

  function deleteGoal(id) {
    goals = goals.filter(g => g.id !== id);
    saveGoals();
    displayGoals();
  }

  function saveGoals() {
    localStorage.setItem('goals', JSON.stringify(goals));
  }

  function loadGoals() {
    goals = JSON.parse(localStorage.getItem('goals')) || [];
  }

  function saveToHistory() {
    if (!currentBudget) {
      alert('Calculate budget first');
      return;
    }
    history.unshift(currentBudget);
    if (history.length > 12) history.pop();
    localStorage.setItem('history', JSON.stringify(history));
    displayHistory();
  }

  function displayHistory() {
    history = JSON.parse(localStorage.getItem('history')) || [];
    const list = document.getElementById('historyList');
    list.innerHTML = history.length ? history.map((h, i) => `
      <div class="history-item">
        <div><strong>${h.date}</strong><br><small>Income: ${h.income.toLocaleString(undefined, {maximumFractionDigits: 2})} ${h.budget}</small></div>
        <div style="text-align: right;"><strong style="color: #10b981;">💰 ${h.savings.toLocaleString(undefined, {maximumFractionDigits: 2})}</strong><br><small>${h.spend}</small></div>
      </div>
    `).join('') : '<p style="color: var(--ink-soft);">No history yet</p>';
    
    displaySavingsChart();
  }

  function displaySavingsChart() {
    const canvas = document.getElementById('savingsChart');
    if (!canvas) return;
    
    const ctx = canvas.getContext('2d');
    const padding = 40;
    const width = canvas.width - padding * 2;
    const height = canvas.height - padding * 2;

    // Clear canvas
    ctx.fillStyle = '#fff';
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    if (history.length === 0) {
      ctx.fillStyle = '#a29fb5';
      ctx.font = '14px Inter';
      ctx.textAlign = 'center';
      ctx.fillText('No savings history yet. Start tracking by calculating your budget!', canvas.width / 2, canvas.height / 2);
      document.getElementById('savingsStats').innerHTML = '';
      return;
    }

    // Extract savings data (last 12 months)
    const chartHistory = history.slice(0, 12).reverse();
    const maxSavings = Math.max(...chartHistory.map(h => h.savings), 1);
    const barWidth = width / chartHistory.length;
    const barGap = 4;

    // Draw grid lines
    ctx.strokeStyle = '#e9d5ff';
    ctx.lineWidth = 1;
    for (let i = 0; i <= 4; i++) {
      const y = padding + (height / 4) * i;
      ctx.beginPath();
      ctx.moveTo(padding, y);
      ctx.lineTo(canvas.width - padding, y);
      ctx.stroke();
    }

    // Draw bars
    chartHistory.forEach((record, index) => {
      const barHeight = (record.savings / maxSavings) * height;
      const x = padding + (index * barWidth) + barGap;
      const y = padding + height - barHeight;

      // Gradient for bars
      const gradient = ctx.createLinearGradient(x, y, x, padding + height);
      gradient.addColorStop(0, '#7c3aed');
      gradient.addColorStop(1, '#ec4899');

      ctx.fillStyle = gradient;
      ctx.fillRect(x, y, barWidth - barGap * 2, barHeight);
    });

    // Draw axes
    ctx.strokeStyle = '#1c1b29';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(padding, padding);
    ctx.lineTo(padding, padding + height);
    ctx.lineTo(canvas.width - padding, padding + height);
    ctx.stroke();

    // Draw Y-axis labels
    ctx.fillStyle = '#6b6880';
    ctx.font = '12px Inter';
    ctx.textAlign = 'right';
    for (let i = 0; i <= 4; i++) {
      const value = (maxSavings / 4) * i;
      const y = padding + height - (height / 4) * i;
      ctx.fillText(value.toLocaleString(undefined, {maximumFractionDigits: 0}), padding - 10, y + 4);
    }

    // Draw X-axis labels
    ctx.textAlign = 'center';
    chartHistory.forEach((record, index) => {
      const x = padding + (index * barWidth) + barWidth / 2;
      const y = padding + height + 20;
      const date = new Date(record.date + ' 01').toLocaleDateString('en-US', { month: 'short' });
      ctx.fillText(date, x, y);
    });

    // Draw stats
    const avgSavings = (chartHistory.reduce((sum, h) => sum + h.savings, 0) / chartHistory.length).toLocaleString(undefined, {maximumFractionDigits: 2});
    const totalSavings = chartHistory.reduce((sum, h) => sum + h.savings, 0).toLocaleString(undefined, {maximumFractionDigits: 2});
    const maxSavingsMonth = chartHistory.reduce((max, h) => h.savings > max.savings ? h : max);

    const statsHtml = `
      <div style="display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 1rem; margin-top: 1rem;">
        <div style="background: #f3e8ff; padding: 1rem; border-radius: var(--radius-md);">
          <div style="font-size: 11px; color: #6b6880; text-transform: uppercase; margin-bottom: 0.5rem;">Average Monthly</div>
          <div style="font-size: 16px; font-weight: 700; color: #7c3aed;">${avgSavings}</div>
        </div>
        <div style="background: #f3e8ff; padding: 1rem; border-radius: var(--radius-md);">
          <div style="font-size: 11px; color: #6b6880; text-transform: uppercase; margin-bottom: 0.5rem;">Total Saved</div>
          <div style="font-size: 16px; font-weight: 700; color: #10b981;">${totalSavings}</div>
        </div>
        <div style="background: #f3e8ff; padding: 1rem; border-radius: var(--radius-md);">
          <div style="font-size: 11px; color: #6b6880; text-transform: uppercase; margin-bottom: 0.5rem;">Best Month</div>
          <div style="font-size: 16px; font-weight: 700; color: #ec4899;">${maxSavingsMonth.savings.toLocaleString(undefined, {maximumFractionDigits: 2})}</div>
        </div>
      </div>
    `;

    document.getElementById('savingsStats').innerHTML = statsHtml;
  }

  function generateAdvices(income, expenses, savings, savingsRate, goal) {
    const advices = [];

    // 1. Savings rate advice
    if (savingsRate >= 25) {
      advices.push({
        icon: '🎉',
        title: 'Excellent Savings Rate!',
        text: `You're saving ${savingsRate}% of your income - this is excellent! Keep up this great momentum.`,
        type: 'success'
      });
    } else if (savingsRate >= 15) {
      advices.push({
        icon: '👍',
        title: 'Good Savings Rate',
        text: `Your savings rate of ${savingsRate}% is solid. Try to increase it to 20% by cutting unnecessary expenses.`,
        type: 'info'
      });
    } else if (savingsRate >= 5) {
      advices.push({
        icon: '⚠️',
        title: 'Low Savings Rate',
        text: `Your savings rate of ${savingsRate}% is quite low. Focus on reducing expenses to improve your savings.`,
        type: 'warning'
      });
    } else if (savingsRate < 5 && savingsRate > 0) {
      advices.push({
        icon: '🚨',
        title: 'Critical Situation',
        text: `You're saving only ${savingsRate}% - this is insufficient for emergencies. Review your major expenses immediately.`,
        type: 'warning'
      });
    } else {
      advices.push({
        icon: '❌',
        title: 'Spending Exceeds Income',
        text: 'Your expenses exceed your income! You need to reduce spending urgently.',
        type: 'warning'
      });
    }

    // 2. Housing cost advice
    const housingPercent = (expenses.housing / income * 100).toFixed(1);
    if (housingPercent > 40) {
      advices.push({
        icon: '🏠',
        title: 'High Housing Costs',
        text: `Housing takes ${housingPercent}% of your income (ideal: 30%). Consider more affordable options.`,
        type: 'warning'
      });
    } else if (housingPercent > 30) {
      advices.push({
        icon: '🏠',
        title: 'Housing Costs OK',
        text: `Housing is ${housingPercent}% - near the ideal range. You could try to save more.`,
        type: 'info'
      });
    }

    // 3. Food spending advice
    const foodPercent = (expenses.food / income * 100).toFixed(1);
    if (foodPercent > 25) {
      advices.push({
        icon: '🍽️',
        title: 'High Food Spending',
        text: `You spend ${foodPercent}% on food (ideal: 15-20%). Try smart shopping and home cooking.`,
        type: 'warning'
      });
    } else if (foodPercent <= 15) {
      advices.push({
        icon: '✅',
        title: 'Good Food Budget',
        text: `${foodPercent}% on food - excellent! Keep maintaining this level.`,
        type: 'success'
      });
    }

    // 4. Education investment advice
    const educationPercent = (expenses.education / income * 100).toFixed(1);
    if (educationPercent > 0) {
      advices.push({
        icon: '📚',
        title: 'Investing in Education',
        text: `You're investing ${educationPercent}% in education - great investment in your future!`,
        type: 'success'
      });
    } else {
      advices.push({
        icon: '📚',
        title: 'Consider Education',
        text: 'No education budget allocated. Adding even a small amount for continuous learning is a smart investment.',
        type: 'info'
      });
    }

    // 5. Emergency fund advice
    if (expenses.emergency === 0) {
      advices.push({
        icon: '🆘',
        title: 'Build Emergency Fund',
        text: 'It\'s crucial to set aside monthly emergency savings. Start with 100-200 units of currency.',
        type: 'warning'
      });
    } else if (expenses.emergency < savings * 0.1) {
      advices.push({
        icon: '🆘',
        title: 'Increase Emergency Fund',
        text: `Your emergency fund of ${expenses.emergency} should be increased to 10% of your savings.`,
        type: 'info'
      });
    } else {
      advices.push({
        icon: '✅',
        title: 'Solid Emergency Fund',
        text: `You're saving ${expenses.emergency} for emergencies - very wise!`,
        type: 'success'
      });
    }

    // 6. Goal achievement advice
    if (goal > 0 && savings > 0) {
      const monthsToGoal = Math.ceil(goal / savings);
      if (monthsToGoal <= 3) {
        advices.push({
          icon: '🎯',
          title: 'Goal Within Reach!',
          text: `You'll achieve your goal in just ${monthsToGoal} months! Keep pushing - you're close!`,
          type: 'success'
        });
      } else if (monthsToGoal <= 12) {
        advices.push({
          icon: '🎯',
          title: 'Goal Tracking',
          text: `Your goal is ${monthsToGoal} months away. Try increasing savings to achieve it faster.`,
          type: 'info'
        });
      } else {
        advices.push({
          icon: '🎯',
          title: 'Long-term Goal',
          text: `Your goal requires ${monthsToGoal} months. Consider breaking it down or increasing savings.`,
          type: 'warning'
        });
      }
    }

    // 7. Transportation advice
    const transportPercent = (expenses.transportation / income * 100).toFixed(1);
    if (transportPercent > 15) {
      advices.push({
        icon: '🚗',
        title: 'High Transportation Costs',
        text: `You spend ${transportPercent}% on transportation. Use cheaper options or work from home.`,
        type: 'warning'
      });
    }

    // 8. General tip - The 50/30/20 Rule
    advices.push({
      icon: '💰',
      title: 'The 50/30/20 Golden Rule',
      text: 'Allocate: 50% for needs, 30% for wants, 20% for savings. Try to match this ratio.',
      type: 'info'
    });

    displayAdvices(advices);
  }

  function displayAdvices(advices) {
    const container = document.getElementById('adviceContainer');
    if (!container) return;

    container.innerHTML = advices.map(advice => `
      <div class="advice-card ${advice.type}">
        <div class="advice-header">
          <span class="advice-icon">${advice.icon}</span>
          <span class="advice-title">${advice.title}</span>
        </div>
        <div class="advice-text">${advice.text}</div>
      </div>
    `).join('');
  }

  function displayTemplates() {
    const grid = document.getElementById('templatesGrid');
    grid.innerHTML = budgetTemplates.map((template, index) => `
      <div class="template-card" onclick="applyTemplate(${index})">
        <div class="template-icon">${template.icon}</div>
        <div class="template-name">${template.name}</div>
        <div class="template-desc">${template.desc}</div>
      </div>
    `).join('');
  }

  function applyTemplate(templateIndex) {
    const template = budgetTemplates[templateIndex];
    document.getElementById('food').value = template.values.food;
    document.getElementById('housing').value = template.values.housing;
    document.getElementById('rent').value = template.values.rent;
    document.getElementById('education').value = template.values.education;
    document.getElementById('electricity').value = template.values.electricity;
    document.getElementById('transportation').value = template.values.transportation;
    document.getElementById('internet').value = template.values.internet;
    document.getElementById('emergency').value = template.values.emergency;
  }

  function openTab(evt, tabName) {
    document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
    document.getElementById(tabName).classList.add('active');
    evt.target.classList.add('active');
  }

  // ===== SAVED BUDGETS (local storage only) =====
  function loadSavedBudgets() {
    savedBudgets = JSON.parse(localStorage.getItem('savedBudgets')) || [];
  }

  function persistSavedBudgets() {
    localStorage.setItem('savedBudgets', JSON.stringify(savedBudgets));
  }

  function openSaveBudgetModal() {
    if (!currentBudget) {
      alert('Calculate a budget first before saving!');
      return;
    }
    document.getElementById('budgetNameInput').value = '';
    document.getElementById('saveBudgetModal').style.display = 'block';
    document.getElementById('budgetNameInput').focus();
  }

  function closeSaveBudgetModal() {
    document.getElementById('saveBudgetModal').style.display = 'none';
  }

  function confirmSaveBudget() {
    const budgetName = document.getElementById('budgetNameInput').value.trim();

    if (!budgetName) {
      alert('Please enter a name for this budget');
      return;
    }

    if (!currentBudget) {
      alert('No budget to save');
      return;
    }

    const fullBudget = {
      id: Date.now(),
      name: budgetName,
      savedDate: new Date().toLocaleDateString(),
      data: {
        budgetCountry: document.getElementById('budgetCountry').value,
        spendCountry: document.getElementById('spendCountry').value,
        exchangeRate: document.getElementById('exchangeRate').value,
        income: document.getElementById('income').value,
        food: document.getElementById('food').value,
        housing: document.getElementById('housing').value,
        rent: document.getElementById('rent').value,
        education: document.getElementById('education').value,
        electricity: document.getElementById('electricity').value,
        transportation: document.getElementById('transportation').value,
        internet: document.getElementById('internet').value,
        emergency: document.getElementById('emergency').value,
        goal: document.getElementById('goal').value
      },
      results: {
        totalOutflow: document.getElementById('totalOutflow').textContent,
        monthlySavings: document.getElementById('monthlySavings').textContent,
        savingsRate: document.getElementById('savingsRate').textContent,
        monthsToGoal: document.getElementById('monthsToGoal').textContent,
        goalProgress: document.getElementById('goalProgress').textContent
      }
    };

    savedBudgets.unshift(fullBudget);
    persistSavedBudgets();

    closeSaveBudgetModal();
    displaySavedBudgets();
  }

  function displaySavedBudgets() {
    const list = document.getElementById('savedBudgetsList');
    const noMsg = document.getElementById('noBudgetsMsg');

    if (savedBudgets.length === 0) {
      list.innerHTML = '';
      noMsg.style.display = 'block';
      return;
    }

    noMsg.style.display = 'none';

    list.innerHTML = savedBudgets.map(budget => {
      const budget_obj = getCountry(budget.data.budgetCountry);

      return `
        <div class="saved-budget-card">
          <div class="budget-card-name">💰 ${budget.name}</div>
          <div class="budget-card-date">📅 ${budget.savedDate}</div>
          <div class="budget-card-stats">
            <div class="budget-card-stat">
              <span class="budget-card-stat-label">Income:</span>
              <span class="budget-card-stat-value">${budget.data.income} ${budget_obj.currency}</span>
            </div>
            <div class="budget-card-stat">
              <span class="budget-card-stat-label">Expenses:</span>
              <span class="budget-card-stat-value">${budget.results.totalOutflow}</span>
            </div>
            <div class="budget-card-stat">
              <span class="budget-card-stat-label">Savings:</span>
              <span class="budget-card-stat-value">${budget.results.monthlySavings}</span>
            </div>
            <div class="budget-card-stat">
              <span class="budget-card-stat-label">Rate:</span>
              <span class="budget-card-stat-value">${budget.results.savingsRate}</span>
            </div>
          </div>
          <div class="budget-card-actions">
            <button class="budget-card-action budget-card-load" onclick="loadBudget(${budget.id})">📂 Load</button>
            <button class="budget-card-action budget-card-delete" onclick="deleteBudget(${budget.id})">🗑️ Delete</button>
          </div>
        </div>
      `;
    }).join('');
  }

  function loadBudget(budgetId) {
    const budget = savedBudgets.find(b => b.id === budgetId);
    if (!budget) return;

    // Load all form fields
    document.getElementById('budgetCountry').value = budget.data.budgetCountry;
    document.getElementById('spendCountry').value = budget.data.spendCountry;
    document.getElementById('exchangeRate').value = budget.data.exchangeRate;
    document.getElementById('income').value = budget.data.income;
    document.getElementById('food').value = budget.data.food;
    document.getElementById('housing').value = budget.data.housing;
    document.getElementById('rent').value = budget.data.rent;
    document.getElementById('education').value = budget.data.education;
    document.getElementById('electricity').value = budget.data.electricity;
    document.getElementById('transportation').value = budget.data.transportation;
    document.getElementById('internet').value = budget.data.internet;
    document.getElementById('emergency').value = budget.data.emergency;
    document.getElementById('goal').value = budget.data.goal;

    // Update currency displays
    updateRate();
    document.getElementById('exchangeRate').value = budget.data.exchangeRate;

    // Show results and recalculate fresh (also redraws charts/advice)
    document.getElementById('results').classList.add('visible');
    calculateBudget();

    // Scroll to results
    setTimeout(() => {
      document.getElementById('results').scrollIntoView({ behavior: 'smooth' });
    }, 100);
  }

  function deleteBudget(budgetId) {
    if (confirm('Are you sure you want to delete this budget?')) {
      savedBudgets = savedBudgets.filter(b => b.id !== budgetId);
      persistSavedBudgets();
      displaySavedBudgets();
    }
  }

  // Close modal when clicking outside
  window.onclick = function(event) {
    const modal = document.getElementById('saveBudgetModal');
    if (event.target == modal) {
      modal.style.display = 'none';
    }
  }

  // Initialize everything when DOM is ready
  document.addEventListener('DOMContentLoaded', function() {
    populateCountries();
    loadGoals();
    loadSavedBudgets();
    displayHistory();
    displayTemplates();
    displaySavedBudgets();

    // Add event listeners
    document.getElementById('budgetCountry').addEventListener('change', updateRate);
    document.getElementById('spendCountry').addEventListener('change', updateRate);

    // Allow Enter key to save budget in modal
    document.getElementById('budgetNameInput').addEventListener('keypress', function(e) {
      if (e.key === 'Enter') confirmSaveBudget();
    });
  });
</script>

</body>
</html>
