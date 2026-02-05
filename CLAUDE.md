# CLAUDE.md - Debt Analysis Tool

## Project Overview

This is a **debt self-assessment analysis tool** (债务自查分析工具), a single-page web application designed to help users analyze their personal debt situation, calculate financial metrics, and receive personalized debt management suggestions. The interface is entirely in Chinese.

**Primary Purpose**: Help users understand their debt burden, match relevant bank negotiation policies, and provide actionable advice for debt resolution.

## Repository Structure

```
debt-analysis-tool/
├── index.html      # Main application (HTML + CSS + JavaScript)
├── README.md       # Project description
└── CLAUDE.md       # This file
```

## Technical Stack

- **Frontend**: Pure HTML5, CSS3, and vanilla JavaScript (no frameworks or build tools)
- **Architecture**: Single-page application with all code in one file
- **Styling**: Embedded CSS with responsive design (mobile-friendly)
- **No Backend**: Entirely client-side; no data is sent to servers

## Key Application Features

### 1. User Input Sections
- **Basic Information** (基本信息): User name, main debt concerns
- **Income/Expense** (收支情况): Monthly income, expenses, available repayment capacity
- **Debt List** (债务清单): Multiple debt items with details

### 2. Debt Item Fields
Each debt entry tracks:
- Creditor type (信用卡, 网贷, 银行贷款, etc.)
- Specific institution name (具体机构名称)
- Total amount owed (欠款总额)
- Annual interest rate (年利率) - auto-calculated
- Monthly payment (月供)
- Overdue status (逾期状态)
- Negotiation difficulty (协商难度) - auto-evaluated
- Priority (优先级) - auto-evaluated

### 3. Analysis Output
- Total debt amount
- Monthly payment total
- Debt severity rating
- Average interest rate
- Payment pressure index
- Risk level assessment
- Bank policy matching
- Personalized suggestions

## Code Architecture

### JavaScript Data Structures

**Standard Interest Rates** (`standardRates` object, line 538):
```javascript
const standardRates = {
    'credit-card': 18.5,    // 信用卡
    'online-loan': 24.0,    // 网贷平台
    'bank-loan': 12.0,      // 银行贷款
    'housing-loan': 4.9,    // 房贷
    // ...
};
```

**Bank Policies Database** (`bankPolicies` object, line 550):
Contains negotiation policies for major Chinese banks (工行, 建行, 招行, etc.) and loan platforms (蚂蚁借呗, 微粒贷, etc.).

### Core Functions

| Function | Line | Purpose |
|----------|------|---------|
| `calculateAvailableIncome()` | 664 | Auto-calculates disposable income |
| `addDebtItem()` | 672 | Dynamically adds debt entry form |
| `updateRate()` | 750 | Updates interest rate and evaluations based on debt type |
| `removeDebtItem()` | 782 | Removes a debt entry |
| `matchBankPolicies()` | 790 | Matches user's debts to relevant bank policies |
| `analyzeDebts()` | 877 | Main analysis function - calculates all metrics |
| `generateSuggestions()` | 1028 | Creates personalized advice based on analysis |

### CSS Structure (lines 7-339)
- Responsive grid layouts using CSS Grid
- Color-coded risk levels (low/medium/high)
- Gradient backgrounds for visual appeal
- Mobile breakpoint at 768px

## Development Guidelines

### Making Changes

1. **All code is in `index.html`** - HTML structure, CSS styles, and JavaScript are all embedded
2. **CSS is in `<style>` tags** (lines 7-339)
3. **JavaScript is in `<script>` tags** (lines 534-1125)
4. **No build process** - Changes take effect immediately when file is opened in browser

### Testing Changes

Simply open `index.html` in a web browser to test. No server required.

```bash
# On Linux/Mac
xdg-open index.html  # or open index.html on Mac

# Or use Python's built-in server
python -m http.server 8000
# Then visit http://localhost:8000
```

### Code Conventions

1. **Language**: All user-facing text is in Chinese
2. **Comments**: Code has minimal comments; function names are self-descriptive
3. **DOM Access**: Direct `document.getElementById()` and `querySelector()` usage
4. **Event Handling**: Mix of inline handlers (`onclick`) and `addEventListener`
5. **Styling**: Use existing CSS classes; maintain consistent visual language

### Adding New Bank Policies

To add a new bank to the policy database, add an entry to `bankPolicies`:

```javascript
'新银行': {
    name: '银行全称',
    policy: '协商政策描述',
    condition: '申请条件',
    tips: '实用提示'
}
```

### Adding New Debt Types

1. Add entry to `standardRates` object with appropriate interest rate
2. Add option to the select element in `addDebtItem()` function
3. Update `updateRate()` function if special handling needed
4. Add policy matching logic in `matchBankPolicies()` if applicable

## Important Considerations

### Data Privacy
- All calculations are client-side
- No user data is transmitted or stored
- Users should be reminded their data stays in their browser

### Regulatory Notes
- Interest rate references follow Chinese regulations (24% annual cap for legal protection)
- Bank policy information is for reference only and may change
- Tool is educational, not legal or financial advice

## Quick Reference

| Task | Location |
|------|----------|
| Modify input fields | HTML section lines 353-398 |
| Add/change debt types | `standardRates` object (line 538) |
| Update bank policies | `bankPolicies` object (line 550) |
| Change risk thresholds | `analyzeDebts()` function (lines 990-998) |
| Modify suggestions | `generateSuggestions()` function (line 1028) |
| Adjust styling | CSS section (lines 7-339) |
| Change mobile breakpoint | Media query at line 326 |

## Commands

No build commands needed. This is a static HTML file.

```bash
# View the application
# Simply open index.html in any modern web browser
```
