# Product Requirements Document: Loan Calculator Application

## Document Information
**Version:** 1.0
**Date:** October 23, 2025
**Product:** CRED-Style Loan Calculator
**Author:** Product Team

---

## 1. Executive Summary

### 1.1 Product Overview
A comprehensive, mobile-first loan calculator application that empowers users to make informed borrowing decisions through real-time EMI calculations, eligibility assessments, foreclosure analysis, and loan comparisons. The application provides a CRED-inspired dark theme UI with intuitive visualizations and persistent data storage.

### 1.2 Product Vision
To democratize financial planning by providing users with professional-grade loan calculation tools that are accessible, intuitive, and actionable - enabling better financial decisions through transparency and education.

### 1.3 Target Audience
- **Primary:** Individual borrowers (ages 25-45) seeking personal, home, car, education, or business loans
- **Secondary:** Financial advisors and loan officers who need quick calculation tools
- **Tertiary:** Students and first-time borrowers learning about loan mechanics

---

## 2. Business Objectives

### 2.1 Primary Objectives
1. **User Engagement:** Enable users to calculate and compare loan scenarios in <30 seconds
2. **Financial Literacy:** Educate users about EMI components, foreclosure options, and eligibility factors
3. **Decision Support:** Provide actionable insights through visualizations and comparisons
4. **Data Persistence:** Allow users to save and revisit up to 20 loan configurations

### 2.2 Success Metrics
- **Calculation Accuracy:** 100% mathematical precision for all loan calculations
- **Performance:** < 300ms response time for all calculations
- **User Retention:** Support for saved loans and configuration persistence
- **Sharing:** Enable loan scenario sharing via URL parameters or image export

---

## 3. Core Features & Requirements

## 3.1 EMI Calculator (Priority: P0 - Must Have)

### Feature Description
Real-time loan EMI calculation with configurable loan parameters and automatic updates.

### Functional Requirements

#### FR-3.1.1 Loan Amount Configuration
- **Input Type:** Slider with numeric input field
- **Range:** ₹10,000 to ₹1,00,00,000 (₹1 Crore)
- **Step Size:** ₹10,000
- **Quick Presets:** ₹5L, ₹10L, ₹20L, ₹50L buttons
- **Default Value:** ₹5,00,000
- **Validation:** Must be within min-max range

#### FR-3.1.2 Tenure Configuration
- **Input Type:** Slider with numeric input and unit toggle
- **Units Supported:** Months or Years
- **Month Range:** 1-360 months
- **Year Range:** 1-30 years
- **Default Value:** 24 months (2 years)
- **Behavior:** Dynamic conversion between months/years on toggle

#### FR-3.1.3 Interest Rate Configuration
- **Input Type:** Slider with numeric input
- **Range:** 0% to 30% per annum
- **Step Size:** 0.5%
- **Default Value:** 10.5% p.a.
- **Display:** Show "% p.a." suffix

### Calculation Logic

#### FR-3.1.4 EMI Formula
```
EMI = (P × r × (1 + r)^n) / ((1 + r)^n - 1)

Where:
- P = Principal loan amount
- r = Monthly interest rate (Annual Rate / 12 / 100)
- n = Tenure in months

Special Case: If r = 0, then EMI = P / n
```

#### FR-3.1.5 Derived Calculations
1. **Total Payable Amount:** EMI × n
2. **Total Interest Paid:** Total Payable - Principal
3. **Monthly Interest Rate:** Annual ROI / 12 / 100

### Output Display Requirements

#### FR-3.1.6 Hero Metrics (Always Visible)
- **Monthly EMI:** Large, prominent display with ₹ symbol
- **Total Payable:** Secondary display
- **Total Interest:** Secondary display
- **Styling:** Gradient accent with cyan-to-purple color scheme

#### FR-3.1.7 Calculation Performance
- **Debounce Delay:** 300ms on input changes
- **Update Behavior:** Automatic recalculation on any parameter change
- **Responsiveness:** < 100ms calculation time

---

## 3.2 Visualizations & Charts (Priority: P0)

### FR-3.2.1 Pie Chart - Payment Breakdown
**Purpose:** Show principal vs. interest proportion

**Requirements:**
- Display principal amount (Cyan #23f0c7)
- Display interest amount (Pink #f093fb)
- Show percentage labels for each segment
- Interactive tooltip with formatted currency values
- Minimum size: 200px diameter on mobile

**Data Source:** Final calculated EMI, total payable, total interest

### FR-3.2.2 Line Chart - Principal vs Interest Trend
**Purpose:** Show how EMI composition changes over first 36 months

**Requirements:**
- X-axis: Month number (1-36 or tenure if < 36)
- Y-axis: Amount in ₹
- Two lines:
  - Principal portion per month (Cyan)
  - Interest portion per month (Pink)
- Interactive tooltips with formatted values
- Responsive grid lines
- Legend display

**Data Source:** Month-by-month amortization schedule

**Expected Behavior:**
- Interest line should decrease over time
- Principal line should increase over time
- Both lines should sum to EMI amount

---

## 3.3 Repayment Schedule (Priority: P0)

### FR-3.3.1 Month-by-Month Breakdown Table
**Purpose:** Provide detailed payment schedule for entire loan tenure

**Column Requirements:**
1. **Month:** Sequential number (1 to n)
2. **EMI:** Fixed monthly payment
3. **Principal:** Principal portion of EMI
4. **Interest:** Interest portion of EMI
5. **Balance:** Remaining loan balance

**Display Requirements:**
- Scrollable container (max height: 400px on mobile)
- All amounts formatted as Indian currency (₹X,XX,XXX)
- Alternating row colors for readability
- Compact mobile view
- Column headers sticky on scroll

### FR-3.3.2 Schedule Calculation Logic
```
For each month i from 1 to n:
  Opening Balance = Previous month's closing balance (or P for month 1)
  Interest for Month = Opening Balance × r
  Principal for Month = EMI - Interest for Month
  Closing Balance = Opening Balance - Principal for Month
```

---

## 3.4 Eligibility Checker (Priority: P0)

### Feature Description
Assess user's loan eligibility based on income, expenses, existing commitments, and credit score category.

### FR-3.4.1 Input Parameters

#### Monthly Salary
- **Range:** ₹10,000 to ₹5,00,000
- **Default:** ₹50,000
- **Step:** ₹1,000

#### Existing EMIs / Commitments
- **Range:** ₹0 to ₹1,00,000
- **Default:** ₹0
- **Step:** ₹1,000

#### Monthly Expenses
- **Range:** ₹5,000 to ₹2,00,000
- **Default:** ₹15,000
- **Step:** ₹1,000

#### Credit Score Category
- **Options:** Excellent / Good / Fair / Poor
- **Default:** Good
- **Display:** Dropdown or segmented control

### FR-3.4.2 Eligibility Calculation

**Step 1: Calculate Disposable Income**
```
Disposable Income = Monthly Salary - Existing EMIs - Monthly Expenses
```

**Step 2: Apply Credit Score Multiplier**
```
Credit Score Multipliers:
- Excellent: 50% of disposable income
- Good: 40% of disposable income
- Fair: 30% of disposable income
- Poor: 20% of disposable income

Max Affordable EMI = Disposable Income × Multiplier
```

**Step 3: Calculate Maximum Loan Amount**
```
Assumptions:
- Interest Rate: 10% p.a. (fixed)
- Tenure: 36 months (fixed)

Max Loan Amount = Max EMI × ((1 + r)^n - 1) / (r × (1 + r)^n)
Where r = 0.10 / 12 / 100, n = 36
```

### FR-3.4.3 Eligibility Rating System

| Rating | Loan Amount Range | Color | Action |
|--------|------------------|-------|--------|
| EXCELLENT | ≥ ₹5,00,000 | Green | Highly eligible |
| GOOD | ₹2,00,000 - ₹4,99,999 | Blue | Good eligibility |
| FAIR | ₹50,000 - ₹1,99,999 | Yellow | Limited eligibility |
| POOR | < ₹50,000 | Red | Low eligibility |

### FR-3.4.4 Output Display
1. **Eligibility Rating:** Large badge with color-coded category
2. **Maximum Loan Amount:** Prominent display
3. **Disposable Income:** Supporting metric
4. **Max Affordable EMI:** Supporting metric
5. **EMI to Income Ratio:** Percentage display
6. **Recommendations:** Personalized text based on rating
7. **Action Button:** "Apply to Calculator" - auto-populates main calculator

---

## 3.5 Foreclosure Calculator (Priority: P1)

### Feature Description
Calculate costs and savings of closing a loan before the scheduled tenure ends.

### FR-3.5.1 Input Parameters

#### Foreclosure Month
- **Type:** Dropdown or slider
- **Range:** Month 1 to (n-1)
- **Validation:** Cannot select the last month or beyond tenure

#### Foreclosure Charges
- **Type:** Slider with numeric input
- **Range:** 0% to 10%
- **Default:** 3%
- **Step:** 0.5%
- **Description:** Penalty as percentage of remaining principal

### FR-3.5.2 Foreclosure Calculations

**Step 1: Determine Remaining Principal**
```
Remaining Principal = Outstanding Balance at selected foreclosure month
(From amortization schedule)
```

**Step 2: Calculate Foreclosure Charge**
```
Foreclosure Charge = Remaining Principal × (Charge Percentage / 100)
```

**Step 3: Calculate Total Foreclosure Amount**
```
Total Foreclosure Amount = Remaining Principal + Foreclosure Charge
```

**Step 4: Calculate Savings/Loss**
```
Remaining EMI Payments = EMI × (Total Tenure - Foreclosure Month)
Savings = Remaining EMI Payments - Total Foreclosure Amount

If Savings > 0: User saves money by foreclosing
If Savings < 0: User pays extra by foreclosing
```

### FR-3.5.3 Output Display

**Primary Metrics:**
- Total foreclosure amount required
- Breakdown: Remaining Principal + Charges

**Comparison View (Side-by-Side):**

| If You Continue | If You Foreclose |
|----------------|------------------|
| Remaining months | Immediate closure |
| Remaining EMIs total | Foreclosure amount |
| Remaining interest | Foreclosure charge |

**Savings Display:**
- If savings > 0: "You will save ₹X by foreclosing"
- If savings < 0: "Foreclosing will cost you an additional ₹X"
- Color coding: Green for savings, Red for loss

---

## 3.6 Loan Comparison Tool (Priority: P1)

### Feature Description
Compare two different loan scenarios side-by-side to determine the better option.

### FR-3.6.1 Comparison Parameters

**Loan A & Loan B (Independent Configurations):**
- Custom name for each loan (default: "Loan A", "Loan B")
- Loan amount (same range as main calculator)
- Tenure in months (1-360)
- Interest rate (0%-30%)

**Visual Differentiation:**
- Loan A: Blue theme/accent
- Loan B: Pink theme/accent

### FR-3.6.2 Comparison Calculations

For each loan, calculate:
1. Monthly EMI
2. Total payable amount
3. Total interest

### FR-3.6.3 Comparison Results Display

**Difference Metrics:**
1. **EMI Difference:** ₹X higher/lower
2. **Interest Difference:** ₹X more/less interest
3. **Total Payable Difference:** ₹X more/less overall

**Recommendation Engine:**
- Determine "Better Option" based on total interest (lower is better)
- Display recommended loan with checkmark or badge
- Show total savings: "Loan A saves you ₹X compared to Loan B"

**Edge Cases:**
- If loans are identical: Display "Both loans are equal"
- If differences are < ₹100: Display "Loans are nearly identical"

---

## 3.7 Saved Loans Management (Priority: P1)

### Feature Description
Allow users to save, load, and manage multiple loan configurations for future reference.

### FR-3.7.1 Save Loan Functionality

**Save Modal Requirements:**
- **Loan Name:** Text input (required, max 50 characters)
- **Loan Type:** Dropdown selection
  - Options: Personal / Home / Car / Education / Business / Other
  - Default: Personal
- **Auto-captured Data:**
  - Loan amount
  - Tenure (months)
  - Interest rate
  - Timestamp
  - Unique ID (timestamp-based)

**Storage Constraints:**
- Maximum 20 saved loans per device
- Show storage quota: "X / 20 loans saved"
- If quota full: Prompt user to delete a loan before saving new one

### FR-3.7.2 Saved Loans Display

**List View:**
- Loan name (primary)
- Loan type badge
- Quick info: Amount, Tenure, ROI
- Calculated EMI display
- Save date/time

**Actions per Loan:**
- **Load:** Populate main calculator with saved parameters
- **Delete:** Remove from storage (with hover confirmation)

### FR-3.7.3 Export Functionality

**Export All Loans:**
- Format: JSON file
- Filename: `saved-loans-[timestamp].json`
- Include all loan data
- Enable import in future versions

### FR-3.7.4 Storage Mechanism
- **Technology:** Browser localStorage
- **Key:** `savedLoans`
- **Data Structure:**
```json
[
  {
    "id": "1729677123456",
    "name": "Home Loan - Option 1",
    "type": "Home",
    "amount": 5000000,
    "tenure": 240,
    "roi": 8.5,
    "savedAt": "2025-10-23T10:30:00Z"
  }
]
```

---

## 3.8 Export & Sharing (Priority: P1)

### FR-3.8.1 Export as Image

**Requirements:**
- **Technology:** html-to-image library
- **Format:** PNG
- **Filename:** `loan-calculation-[timestamp].png`
- **Content Captured:**
  - Current loan parameters
  - EMI and total payable metrics
  - Pie chart visualization
  - Branding/watermark (optional)

**User Flow:**
1. User clicks "Download" button
2. System generates PNG from current calculator view
3. File automatically downloads to device
4. Success toast notification

### FR-3.8.2 Share via Link

**URL Parameter Schema:**
```
/?amount=500000&tenure=24&roi=10.5
```

**Parameters:**
- `amount`: Loan amount (number)
- `tenure`: Tenure in months (number)
- `roi`: Interest rate (number)

**Share Methods:**
1. **Native Share API** (if supported):
   - Title: "Loan Calculation"
   - Text: "Check out this loan calculation"
   - URL: Full calculator URL with parameters
2. **Fallback - Copy to Clipboard:**
   - Copy URL to clipboard
   - Show success toast: "Link copied!"

**URL Loading:**
- On page load, read URL parameters
- Auto-populate calculator if valid parameters found
- Maintain default values if parameters invalid/missing

---

## 3.9 Additional Components (Priority: P2)

### FR-3.9.1 Loan Disbursal Flow (Mock UI)

**Purpose:** Demonstrate loan approval and disbursal flow for educational/demo purposes

**Flow Steps:**
1. **Permission Grant:**
   - Mock SMS read permission request
   - Mock Account Aggregator consent
2. **Loan Configuration:**
   - Display pre-approved limit (randomly generated ₹1L-₹6L)
   - Allow amount selection within limit
   - Tenure selection (6-60 months)
3. **Summary & Confirmation:**
   - Show selected amount, tenure, approx EMI
   - Validate amount ≤ approved limit
   - Success screen

**Important:** Clearly mark as "Demo/Mock" - no real disbursal

### FR-3.9.2 Credit Score Checker (Mock)

**Purpose:** Educational tool showing credit score impact on loan eligibility

**Inputs:**
- Phone number (10 digits, validation only)
- PAN number (10 characters, validation only)

**Mock Score Generation:**
- Random score between 600-800
- 12-month historical trend (random fluctuation ±20 points)

**Score Categories:**
- **Excellent:** ≥750 (Cyan badge)
- **Good:** 700-749 (Green badge)
- **Fair:** 650-699 (Yellow badge)
- **Needs Improvement:** <650 (Red badge)

**Educational Content:**
- Score factors breakdown:
  - Payment History: 35%
  - Credit Utilization: 30%
  - Credit History Length: 15%
  - Credit Mix: 10%
  - New Credit: 10%
- Tips for improvement
- Impact on loan eligibility

**Visualization:**
- Line chart showing 12-month score history
- Color-coded current score display

---

## 4. Non-Functional Requirements

### 4.1 Performance

**NFR-4.1.1 Calculation Speed**
- All EMI calculations must complete in < 100ms
- Amortization schedule generation: < 200ms for 360 months
- Chart rendering: < 300ms

**NFR-4.1.2 Debouncing**
- Input changes debounced at 300ms
- Prevents excessive recalculation
- Smooth slider experience

**NFR-4.1.3 Load Time**
- Initial page load: < 2 seconds on 3G connection
- Subsequent calculations: < 300ms

### 4.2 Usability

**NFR-4.2.1 Mobile-First Design**
- Primary target: Mobile devices (320px-428px width)
- Touch-friendly controls (minimum 44×44px tap targets)
- Thumb-friendly navigation

**NFR-4.2.2 Accessibility**
- Semantic HTML structure
- Keyboard navigation support
- Screen reader compatible
- Sufficient color contrast (WCAG AA minimum)
- Focus indicators on interactive elements

**NFR-4.2.3 Responsive Breakpoints**
- Mobile: < 640px
- Tablet: 640px - 1023px
- Desktop: ≥ 1024px (device frame preview)

### 4.3 Data Persistence

**NFR-4.3.1 LocalStorage Requirements**
- Store current loan parameters
- Store saved loans array (max 20)
- Graceful handling of storage quota exceeded
- JSON serialization with error handling

**NFR-4.3.2 Data Recovery**
- Auto-load last calculation on page refresh
- Restore saved loans from localStorage
- Default values if storage empty/corrupted

### 4.4 Browser Compatibility

**Supported Browsers:**
- Chrome/Edge: Last 2 versions
- Safari: Last 2 versions
- Firefox: Last 2 versions
- Mobile Safari (iOS): iOS 14+
- Chrome Mobile (Android): Android 8+

**Required APIs:**
- localStorage
- URL/URLSearchParams
- Web Share API (with fallback)

### 4.5 Internationalization

**NFR-4.5.1 Currency Formatting**
- Indian Rupee (₹) symbol
- Indian number formatting: ₹X,XX,XXX
- Crore/Lakh notation support

**NFR-4.5.2 Language**
- Primary: English
- Future: Support for Hindi, regional languages

---

## 5. User Stories & Use Cases

### US-5.1 As a home loan seeker
"I want to calculate my EMI for different loan amounts and tenures so I can find a monthly payment that fits my budget."

**Acceptance Criteria:**
- User can adjust loan amount, tenure, and ROI using sliders
- EMI updates in real-time
- User can see total interest and total payable amount
- User can save this configuration for comparison

### US-5.2 As a first-time borrower
"I want to check if I'm eligible for a loan based on my salary and expenses so I know what amount I can realistically borrow."

**Acceptance Criteria:**
- User inputs salary, existing EMIs, and monthly expenses
- User selects credit score category
- System calculates maximum eligible loan amount
- System shows max affordable EMI
- User can apply this amount directly to calculator

### US-5.3 As a financially-savvy borrower
"I want to compare two different loan offers from banks so I can choose the option that saves me the most money."

**Acceptance Criteria:**
- User can input two different loan scenarios
- System shows EMI, interest, and total payable for each
- System highlights which loan is better
- System calculates total savings

### US-5.4 As someone planning to repay early
"I want to calculate if foreclosing my loan after X months will save me money after considering foreclosure charges."

**Acceptance Criteria:**
- User selects foreclosure month
- User inputs foreclosure charge percentage
- System calculates total foreclosure amount
- System compares with remaining EMIs
- System shows net savings or additional cost

### US-5.5 As a user researching multiple loan options
"I want to save different loan configurations so I can revisit and compare them later."

**Acceptance Criteria:**
- User can save up to 20 loan configurations with names
- User can load saved loans into calculator
- User can delete unwanted loans
- User can export all saved loans
- Data persists across sessions

### US-5.6 As a user consulting with family
"I want to share my loan calculation with my spouse via WhatsApp/email so we can discuss together."

**Acceptance Criteria:**
- User can export calculation as PNG image
- User can share via native share sheet
- User can copy shareable link
- Link loads calculator with same parameters
- Image contains all key metrics

---

## 6. User Interface Requirements

### 6.1 Design System

**Color Palette:**
- **Primary Dark:** #0b0b0f
- **Secondary Dark:** #121318
- **Accent (Cyan):** #23f0c7
- **Accent Light (Lime):** #7cffb2
- **Accent Alt (Pink):** #f093fb
- **Accent Alt 2 (Purple):** #a855f7
- **Text Primary:** #ffffff
- **Text Secondary:** #94a3b8
- **Text Muted:** #64748b

**Typography:**
- **Font Family:** Inter, system-ui, sans-serif
- **Scale:** 10px (xs) to 72px (7xl)
- **Weights:** 400 (normal), 500 (medium), 600 (semibold), 700 (bold), 800 (extrabold), 900 (black)

### 6.2 Component Specifications

**Buttons:**
- Primary: Gradient background (cyan to purple), white text
- Secondary: Dark background, accent border, accent text
- Disabled: 50% opacity, no hover state
- Height: 44px minimum (touch-friendly)
- Border radius: 12px

**Input Fields:**
- Dark background (#1e293b)
- Accent border on focus
- Placeholder: Muted text color
- Height: 44px minimum

**Sliders:**
- Track: Dark background
- Filled track: Gradient (cyan to purple)
- Thumb: Accent color, 20px diameter
- Show value label above thumb on drag

**Cards/Containers:**
- Background: Secondary dark (#121318)
- Border: 1px solid rgba(148, 163, 184, 0.1)
- Border radius: 16px
- Padding: 16px mobile, 24px desktop

### 6.3 Layout Structure

**Tab Navigation:**
- Three tabs: Calculator | Loan | Score
- Active tab: Accent color underline
- Smooth transitions between tabs

**Collapsible Sections:**
- Expandable/collapsible with chevron icon
- 300ms transition animation
- Default states configurable
- Badge indicators (e.g., "New", count)

**Device Frame (Desktop ≥1024px):**
- iPhone-style frame with notch
- Centered on screen
- Max width: 428px
- Shadow and rounded corners

---

## 7. Technical Architecture

### 7.1 Technology Stack

**Frontend Framework:**
- **Library:** React 19.1.1
- **Build Tool:** Vite 7.1.7
- **Language:** JavaScript (ES6+)

**Styling:**
- **Framework:** Tailwind CSS 3.4.18
- **Custom Config:** Extended colors, fonts, utilities
- **Approach:** Utility-first, component-based

**Charts & Visualizations:**
- **Library:** Recharts 3.2.1
- **Chart Types:** Line, Pie

**Image Export:**
- **Library:** html-to-image 1.11.13
- **Format:** PNG

**Mobile Integration:**
- **Framework:** Capacitor 7.4.3
- **Plugins:** Share API, Clipboard

### 7.2 Component Architecture

**Component Hierarchy:**
```
App.jsx
├── MobileFrame.jsx (wrapper for desktop)
├── TabNavigation.jsx
├── Calculator Tab
│   ├── LoanCalculator.jsx (main container)
│   ├── LoanInputs.jsx
│   ├── ChartsSection.jsx
│   │   ├── PieChart (Recharts)
│   │   └── LineChart (Recharts)
│   ├── ScheduleTable.jsx
│   ├── EligibilityChecker.jsx
│   ├── ForeclosureCalculator.jsx
│   ├── LoanComparison.jsx
│   └── SavedLoans.jsx
├── Loan Disbursal Tab
│   └── LoanDisbursal.jsx
└── Score Tab
    └── CreditScore.jsx

Shared Components:
├── CollapsibleSection.jsx
├── Slider.jsx
├── Modal.jsx
└── Toast.jsx (notifications)
```

### 7.3 Custom Hooks

**useLocalStorage:**
- Syncs state with browser localStorage
- JSON serialization/deserialization
- Error handling with fallbacks

**useDebouncedValue:**
- Debounces rapid value changes
- Default 300ms delay
- Optimizes calculation performance

**useDeviceDetect:**
- Detects device type (mobile/tablet/desktop)
- Responsive layout switching
- Resize handling

### 7.4 State Management

**Local Component State:**
- Form inputs: useState
- UI states: useState (modals, tabs, expand/collapse)

**Persistent State:**
- useLocalStorage for:
  - Current loan parameters
  - Saved loans array

**Derived State:**
- Calculations performed on-the-fly
- No caching of calculated results
- Recalculate on parameter change

### 7.5 Data Flow

**Input → Debounce → Calculate → Render:**
1. User adjusts slider/input
2. Value debounced at 300ms
3. Calculation triggered
4. Results update in UI
5. Charts re-render with new data

---

## 8. Calculation Specifications

### 8.1 Core EMI Formula

**Standard EMI Calculation:**
```javascript
function calculateEMI(principal, annualRate, months) {
  if (annualRate === 0) {
    return principal / months;
  }

  const monthlyRate = annualRate / 12 / 100;
  const emi = (principal * monthlyRate * Math.pow(1 + monthlyRate, months))
              / (Math.pow(1 + monthlyRate, months) - 1);

  return Math.round(emi); // Round to nearest rupee
}
```

### 8.2 Amortization Schedule

**Monthly Breakdown:**
```javascript
function generateSchedule(principal, annualRate, months) {
  const schedule = [];
  let balance = principal;
  const monthlyRate = annualRate / 12 / 100;
  const emi = calculateEMI(principal, annualRate, months);

  for (let month = 1; month <= months; month++) {
    const interest = balance * monthlyRate;
    const principalPart = emi - interest;
    balance -= principalPart;

    schedule.push({
      month,
      emi: Math.round(emi),
      principal: Math.round(principalPart),
      interest: Math.round(interest),
      balance: Math.round(Math.max(0, balance)) // Avoid negative due to rounding
    });
  }

  return schedule;
}
```

### 8.3 Eligibility Calculation

**Maximum Loan Amount:**
```javascript
function calculateMaxLoan(salary, existingEMIs, expenses, creditScore) {
  const disposableIncome = salary - existingEMIs - expenses;

  const multipliers = {
    'Excellent': 0.5,
    'Good': 0.4,
    'Fair': 0.3,
    'Poor': 0.2
  };

  const maxAffordableEMI = disposableIncome * multipliers[creditScore];

  // Assume 10% p.a. for 36 months
  const rate = 0.10 / 12 / 100;
  const tenure = 36;

  const maxLoan = (maxAffordableEMI * (Math.pow(1 + rate, tenure) - 1))
                  / (rate * Math.pow(1 + rate, tenure));

  return Math.round(maxLoan);
}
```

### 8.4 Rounding & Precision

**Rules:**
- All currency amounts: Round to nearest rupee (no decimals)
- Interest rates: Display up to 2 decimal places (e.g., 10.50%)
- Percentages: Display up to 2 decimal places
- Balance: Ensure final balance ≈ 0 (account for rounding errors)

---

## 9. Constraints & Assumptions

### 9.1 Technical Constraints

**Browser Storage:**
- localStorage max 5-10 MB (browser-dependent)
- 20 saved loans ≈ 10 KB (well within limits)
- No server-side storage

**Performance:**
- Max loan tenure: 360 months (manageable calculations)
- Chart display: First 36 months only (performance optimization)
- No pagination on schedule table (scroll-based)

**Offline Functionality:**
- No offline capability (requires initial page load)
- All data client-side (no API calls)

### 9.2 Business Constraints

**Calculation Assumptions:**
- Fixed-rate loans only (no variable rates)
- Monthly compounding (not daily)
- No grace periods or moratorium
- No step-up/step-down EMIs
- Foreclosure available anytime (not just after certain months)

**Limitations:**
- Mock disbursal flow (no real loan processing)
- Mock credit score (no real credit bureau integration)
- Educational purposes (not financial advice)

### 9.3 Scope Exclusions (Out of Scope)

**Not Included in Current Version:**
- User authentication/accounts
- Server-side data persistence
- Real credit bureau integration
- Real loan disbursal
- Variable interest rate loans
- Floating rate to fixed rate conversion
- EMI moratorium/holiday calculations
- Pre-EMI interest calculations
- Processing fee inclusion
- Insurance premium inclusion
- Multi-currency support
- Loan refinancing calculator
- Tax benefit calculations (Section 80C, 24)

---

## 10. Validation & Error Handling

### 10.1 Input Validation

**Loan Amount:**
- Min: ₹10,000 → Show error if below
- Max: ₹1 Crore → Show error if above
- Type: Numeric only → Reject non-numeric input

**Tenure:**
- Min: 1 month/year → Show error if 0
- Max: 360 months/30 years → Show error if exceeded
- Type: Integer only → Round to nearest integer

**Interest Rate:**
- Min: 0% → Show error if negative
- Max: 30% → Show error if above
- Type: Numeric (allow decimals)

### 10.2 Calculation Edge Cases

**Zero Interest Rate:**
- EMI = Principal / Months
- No interest charged
- Total payable = Principal

**Very Short Tenure (1 month):**
- EMI ≈ Principal + 1 month interest
- Minimal amortization schedule

**Very Long Tenure (360 months):**
- Total interest may exceed principal significantly
- Performance testing required

**Foreclosure on Month 1:**
- Should work but warn user
- Very minimal savings (or loss due to charges)

### 10.3 Error Messages

**User-Facing Errors:**
- "Loan amount must be between ₹10,000 and ₹1 Crore"
- "Tenure must be between 1 and 360 months"
- "Interest rate must be between 0% and 30%"
- "Cannot save more than 20 loans. Please delete some loans first."
- "Requested loan amount exceeds eligible limit"

**Technical Errors:**
- localStorage quota exceeded → "Unable to save. Browser storage is full."
- Calculation error → "Unable to calculate. Please check your inputs."
- Export failure → "Unable to export image. Please try again."

---

## 11. Testing Requirements

### 11.1 Unit Testing

**Calculator Functions:**
- Test EMI calculation accuracy (compare with Excel)
- Test amortization schedule correctness
- Test edge cases (0% interest, 1 month tenure, etc.)
- Test eligibility calculations
- Test foreclosure calculations

**Component Testing:**
- Test input validation
- Test state updates
- Test localStorage read/write
- Test URL parameter parsing

### 11.2 Integration Testing

**User Flows:**
- Complete loan calculation flow
- Save and load loan flow
- Eligibility check → Apply to calculator flow
- Export as image flow
- Share link flow
- Loan comparison flow
- Foreclosure analysis flow

### 11.3 Performance Testing

**Benchmarks:**
- EMI calculation: < 100ms
- Schedule generation (360 months): < 200ms
- Chart rendering: < 300ms
- Page load: < 2s on 3G
- localStorage read/write: < 50ms

### 11.4 Compatibility Testing

**Browsers:**
- Chrome (Windows, Mac, Android)
- Safari (Mac, iOS)
- Firefox (Windows, Mac)
- Edge (Windows)

**Devices:**
- iPhone 12/13/14 (Safari)
- Samsung Galaxy S21/S22 (Chrome)
- iPad (Safari)
- Desktop 1920×1080 (various browsers)

### 11.5 Usability Testing

**Key Scenarios:**
- First-time user can calculate EMI within 30 seconds
- User can understand what each metric means
- User can save and retrieve loans without confusion
- Charts are readable and informative
- Mobile experience is smooth (no accidental taps)

---

## 12. Success Metrics & KPIs

### 12.1 Product Metrics

**Engagement:**
- Average calculations per session: Target > 3
- Saved loans per user: Target > 2
- Return visits within 7 days: Target > 30%

**Feature Adoption:**
- % of users who check eligibility: Target > 40%
- % of users who use loan comparison: Target > 25%
- % of users who save loans: Target > 35%
- % of users who share/export: Target > 15%

**Performance:**
- Average calculation time: < 100ms
- Page load time (p95): < 2 seconds
- Error rate: < 0.1%

### 12.2 Quality Metrics

**Accuracy:**
- Calculation accuracy: 100% (validated against Excel)
- Rounding errors: < ₹1 in final balance
- Formula correctness: Audited by finance team

**Reliability:**
- App crash rate: < 0.01%
- localStorage failure rate: < 0.5%
- Export failure rate: < 1%

---

## 13. Launch Plan

### 13.1 Phase 1: MVP (Weeks 1-4)
- Core EMI calculator with inputs
- Basic output display (EMI, total payable, interest)
- Pie chart for principal vs interest
- Repayment schedule table
- LocalStorage persistence
- Mobile-responsive UI

### 13.2 Phase 2: Enhanced Features (Weeks 5-8)
- Eligibility checker
- Saved loans management
- Export as image
- Share via link
- Line chart for 36-month trend
- Foreclosure calculator

### 13.3 Phase 3: Advanced Features (Weeks 9-12)
- Loan comparison tool
- Credit score module (mock)
- Loan disbursal flow (mock)
- Collapsible sections
- Desktop device frame
- Performance optimizations

### 13.4 Phase 4: Polish & Launch (Weeks 13-16)
- Comprehensive testing
- Bug fixes
- Performance optimization
- Documentation
- User feedback incorporation
- Public launch

---

## 14. Dependencies

### 14.1 Technical Dependencies
- React 19.1.1
- Vite 7.1.7
- Tailwind CSS 3.4.18
- Recharts 3.2.1
- html-to-image 1.11.13
- Capacitor 7.4.3

### 14.2 External Dependencies
- Browser support for:
  - localStorage API
  - Web Share API (with fallback)
  - Modern CSS (Grid, Flexbox)
  - ES6+ JavaScript

### 14.3 Design Dependencies
- CRED-inspired design system
- Inter font family (Google Fonts)
- Color palette finalization
- Icon set (if custom icons needed)

---

## 15. Risks & Mitigation

### 15.1 Technical Risks

**Risk: Browser Compatibility Issues**
- Mitigation: Extensive cross-browser testing, fallbacks for unsupported features

**Risk: Performance Degradation on Low-End Devices**
- Mitigation: Code splitting, debouncing, limit chart data points

**Risk: LocalStorage Quota Exceeded**
- Mitigation: Limit to 20 saved loans, show storage warning, handle errors gracefully

### 15.2 Business Risks

**Risk: Calculation Inaccuracy**
- Mitigation: Rigorous testing against Excel/financial calculators, finance team review

**Risk: User Misinterpretation of Results**
- Mitigation: Clear labels, tooltips, disclaimer that this is for educational purposes

**Risk: Legal/Compliance Issues**
- Mitigation: Clear disclaimer that app doesn't provide financial advice, mock flows clearly marked

### 15.3 User Experience Risks

**Risk: Complex UI Overwhelming Users**
- Mitigation: Collapsible sections, progressive disclosure, clear hierarchy

**Risk: Mobile Experience Issues**
- Mitigation: Mobile-first design, extensive mobile testing, touch-friendly controls

---

## 16. Future Enhancements

### 16.1 Short-Term (Next 3-6 Months)
- User accounts with cloud sync
- Unlimited saved loans with server storage
- Email/SMS sharing options
- PDF export with detailed breakdown
- Tax benefit calculator (Section 80C, 24)
- Processing fee and insurance inclusion

### 16.2 Medium-Term (6-12 Months)
- Real credit bureau integration (CIBIL, Experian)
- Variable/floating rate loan support
- EMI moratorium/holiday calculator
- Step-up/step-down EMI options
- Multi-currency support
- Loan refinancing calculator

### 16.3 Long-Term (12+ Months)
- AI-powered loan recommendations
- Integration with bank APIs for pre-approved offers
- Financial literacy content/blog
- Community features (compare with peers)
- Mobile app (iOS/Android) via Capacitor
- WhatsApp chatbot for calculations

---

## 17. Glossary

**EMI:** Equated Monthly Installment - Fixed monthly payment for a loan
**ROI:** Rate of Interest - Annual interest rate charged on the loan
**Principal:** The original loan amount borrowed
**Tenure:** Duration of the loan (in months or years)
**Amortization:** The gradual reduction of loan balance through scheduled payments
**Foreclosure:** Closing a loan before the scheduled tenure ends
**Disposable Income:** Income remaining after subtracting all expenses and commitments
**Credit Score:** Numeric representation of creditworthiness (300-900 range in India)
**p.a.:** Per annum (per year)
**Lakh:** 100,000 (Indian numbering system)
**Crore:** 10,000,000 (Indian numbering system)

---

## 18. Appendix

### 18.1 Sample Calculations

**Example 1: Home Loan**
- Amount: ₹50,00,000
- Tenure: 20 years (240 months)
- ROI: 8.5% p.a.

Results:
- EMI: ₹43,391
- Total Payable: ₹1,04,13,840
- Total Interest: ₹54,13,840

**Example 2: Personal Loan**
- Amount: ₹5,00,000
- Tenure: 3 years (36 months)
- ROI: 14% p.a.

Results:
- EMI: ₹17,102
- Total Payable: ₹6,15,672
- Total Interest: ₹1,15,672

### 18.2 Competitive Analysis

**Key Competitors:**
- BankBazaar Loan Calculator
- ETMoney EMI Calculator
- Paisabazaar Loan Calculator
- HDFC Bank EMI Calculator

**Differentiators:**
- CRED-inspired modern UI
- Eligibility checker integrated
- Foreclosure calculator
- Loan comparison side-by-side
- Save up to 20 loan configurations
- Export & share capabilities
- Mobile-first experience

### 18.3 References

**Financial Formulas:**
- [EMI Formula - Investopedia](https://www.investopedia.com/terms/e/equated-monthly-installment.asp)
- [Loan Amortization - Wikipedia](https://en.wikipedia.org/wiki/Amortization_calculator)

**Design Inspiration:**
- CRED App (UI/UX patterns)
- Modern fintech applications

---

## Document Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-23 | Product Team | Initial PRD creation based on codebase analysis |

---

**Document Status:** ✅ Approved for Development
**Next Review Date:** 2025-11-23
**Owner:** Product Manager - Loan Calculator
**Stakeholders:** Engineering, Design, Finance, Compliance

---

*This PRD is a living document and will be updated as features evolve and new requirements emerge.*
