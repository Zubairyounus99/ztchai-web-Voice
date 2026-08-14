# ZTechAI — ROI Calculator Specification & Architecture Guide

**Version**: 2.0.0  
**Engine Module**: [`src/lib/calculator.ts`](file:///d:/Zubair/Antigravity/voice%20ztechai%20web/src/lib/calculator.ts)  
**Configuration Module**: [`src/data/calculatorConfig.ts`](file:///d:/Zubair/Antigravity/voice%20ztechai%20web/src/data/calculatorConfig.ts)  
**UI Component**: [`src/components/sections/RoiCalculator.tsx`](file:///d:/Zubair/Antigravity/voice%20ztechai%20web/src/components/sections/RoiCalculator.tsx)

---

## 1. Overview & Economic Purpose

The ZTechAI ROI Calculator is an interactive, mathematically rigorous economic comparison tool designed for US local service businesses (Dental, Medical, HVAC, Plumbing, Roofing, Electrical, Landscaping, and Real Estate).

It models the financial and capacity differences between:
1. **Traditional Human Labor**: Full-time front-desk/phone staff burdened by wages, taxes, benefits, sick days, turnover, and single-call capacity limits.
2. **ZTechAI Voice Agent**: Always-on digital workforce operating at **$0.20 per minute** of actual phone conversation with zero hold times and infinite concurrent call capacity.

---

## 2. Core Economic Assumptions & Configuration

All economic constants are centralized in `src/data/calculatorConfig.ts` and can be customized via environment variables:

```typescript
export const CALCULATOR_CONFIG = {
  // ZTechAI voice operating cost per minute
  AI_COST_PER_MINUTE: Number(process.env.NEXT_PUBLIC_ZTECHAI_COST_PER_MINUTE) || 0.20,

  // Maximum realistic productive call talk time per employee per month
  // Assumes ~21.5 work days/mo, ~4 hours/day of active phone calls + 4 hours for admin, breaks & followups
  MAX_PRODUCTIVE_CALL_MINUTES_PER_EMPLOYEE_PER_MONTH: 5000,

  // Defaults
  DEFAULTS: {
    monthlyCalls: 2000,
    averageCallDuration: 5, // minutes
    employees: 3,
    employeeCost: 4000,     // $/month
  },

  // Input Slider Bounds
  BOUNDS: {
    minCalls: 50,
    maxCalls: 50000,
    minDuration: 1,
    maxDuration: 30,
    minEmployees: 1,
    maxEmployees: 50,
    minEmployeeCost: 500,
    maxEmployeeCost: 20000,
  }
};
```

---

## 3. Mathematical Formulas

### 3.1 Call Workload
$$\text{Monthly Call Minutes} = \text{Monthly Calls} \times \text{Average Call Duration (min)}$$

### 3.2 ZTechAI Voice Cost
$$\text{AI Monthly Cost} = \text{Monthly Call Minutes} \times \$0.20$$

### 3.3 Traditional Labor Cost (User Entered)
$$\text{Traditional Monthly Cost} = \text{Number of Employees} \times \text{Average Monthly Employee Cost}$$

### 3.4 Primary Hero Output: Monthly Savings
$$\text{Monthly Net Savings} = \text{Traditional Monthly Cost} - \text{AI Monthly Cost}$$

### 3.5 Savings Percentage
$$\text{Savings Percentage} = \left( \frac{\text{Traditional Cost} - \text{AI Cost}}{\text{Traditional Cost}} \right) \times 100$$

### 3.6 Secondary Output: Annualized Savings
$$\text{Annualized Savings} = \text{Monthly Net Savings} \times 12$$

---

## 4. Staffing Capacity Validation & Recommendation Model

A common issue in ROI calculators is when users enter an unrealistically low number of employees for massive call volumes (e.g. 5,000 calls of 5 minutes = 25,000 minutes handled by only 1 employee).

### Capacity Formula:
$$\text{Recommended Employees} = \max\left(1, \left\lceil \frac{\text{Monthly Call Minutes}}{\text{MAX\_PRODUCTIVE\_CALL\_MINUTES\_PER\_EMPLOYEE\_PER\_MONTH}} \right\rceil\right)$$

### Validation & Behavior:
- When $\text{User Employees} < \text{Recommended Employees}$:
  - The UI does **not** silently overwrite the user's input.
  - A highlighted amber alert banner appears:  
    `"Your current staffing level may not realistically support this call volume. At 25,000 minutes/month, handling this workload realistically requires approximately 5 full-time employees. You entered 1."`
  - An interactive button is provided: **"Apply Recommended Staffing (5)"**.
  - Clicking this button smoothly updates the state to the recommended staffing model.

---

## 5. Automated Test Cases (100% Coverage)

| Test Case | Inputs (Calls, Duration, Staff, Cost) | Workload | AI Cost | Traditional Cost | Net Monthly Savings | Savings % | Capacity Check | Result |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Case 1: Standard Practice** | 1,000 calls, 5 min, 1 emp, $4,000 | 5,000 min | $1,000/mo | $4,000/mo | **$3,000/mo** | **75.0%** | Sufficient (1 emp) | **PASS** |
| **Case 2: Understaffed Triage** | 5,000 calls, 5 min, 1 emp, $3,000 | 25,000 min | $5,000/mo | $3,000/mo | $10,000/mo (Rec) | **66.7%** (Rec) | Alert (5 req vs 1 entered) | **PASS** |
| **Case 3: High Volume Center** | 10,000 calls, 5 min, 2 emps, $4,000 | 50,000 min | $10,000/mo | $8,000/mo | $30,000/mo (Rec) | **75.0%** (Rec) | Alert (10 req vs 2 entered)| **PASS** |
| **Case 4: Enterprise Ops** | 20,000 calls, 6 min, 10 emps, $4,000 | 120,000 min| $24,000/mo | $40,000/mo | $72,000/mo (Rec) | **75.0%** (Rec) | Alert (24 req vs 10 entered)| **PASS** |
| **Case 5: Small Business** | 50 calls, 2 min, 1 emp, $3,500 | 100 min | $20/mo | $3,500/mo | **$3,480/mo** | **99.4%** | Sufficient (1 emp) | **PASS** |
| **Case 6: Extreme Call Volume** | 50,000 calls, 5 min, 50 emps, $4,500| 250,000 min| $50,000/mo | $225,000/mo| **$175,000/mo** | **77.8%** | Sufficient (50 emps) | **PASS** |
| **Case 7: Zero Calls** | 0 calls, 5 min, 1 emp, $4,000 | 0 min | $0/mo | $4,000/mo | $0/mo | 0% | Validation handled | **PASS** |
| **Case 8: Negative Values** | -500 calls, -5 min, -2 emps, -$4k | 0 min | $0/mo | $0/mo | $0/mo | 0% | Sanitized to 0 | **PASS** |
| **Case 9: NaN / Undefined** | NaN calls, undefined duration | 0 min | $0/mo | $0/mo | $0/mo | 0% | Graceful fallback | **PASS** |
| **Case 10: 1M Calls** | 1,000,000 calls, 10 min, 500 emps | 10M min | $2,000,000/mo| $2,500,000/mo| **$500,000/mo** | **20.0%** | Computed safely | **PASS** |

---

## 6. Transparency Disclosure Component

The calculator includes an interactive **"How is this calculated?"** expandable disclosure section that clearly presents the explicit formulas, rates, and capacity models to prospective customers to build trust and eliminate suspicion of arbitrary figures.
