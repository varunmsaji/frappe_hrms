# Database Schema: Payroll

## Table of Contents
- [Additional Salary](#table-additional-salary)
- [Arrear](#table-arrear)
- [Bulk Salary Structure Assignment](#table-bulk-salary-structure-assignment)
- [Employee Benefit Application](#table-employee-benefit-application)
- [Employee Benefit Application Detail](#table-employee-benefit-application-detail)
- [Employee Benefit Claim](#table-employee-benefit-claim)
- [Employee Benefit Detail](#table-employee-benefit-detail)
- [Employee Benefit Ledger](#table-employee-benefit-ledger)
- [Employee Cost Center](#table-employee-cost-center)
- [Employee Incentive](#table-employee-incentive)
- [Employee Other Income](#table-employee-other-income)
- [Employee Tax Exemption Category](#table-employee-tax-exemption-category)
- [Employee Tax Exemption Declaration](#table-employee-tax-exemption-declaration)
- [Employee Tax Exemption Declaration Category](#table-employee-tax-exemption-declaration-category)
- [Employee Tax Exemption Proof Submission](#table-employee-tax-exemption-proof-submission)
- [Employee Tax Exemption Proof Submission Detail](#table-employee-tax-exemption-proof-submission-detail)
- [Employee Tax Exemption Sub Category](#table-employee-tax-exemption-sub-category)
- [Gratuity](#table-gratuity)
- [Gratuity Applicable Component](#table-gratuity-applicable-component)
- [Gratuity Rule](#table-gratuity-rule)
- [Gratuity Rule Slab](#table-gratuity-rule-slab)
- [Income Tax Slab](#table-income-tax-slab)
- [Income Tax Slab Other Charges](#table-income-tax-slab-other-charges)
- [Payroll Correction](#table-payroll-correction)
- [Payroll Correction Child](#table-payroll-correction-child)
- [Payroll Employee Detail](#table-payroll-employee-detail)
- [Payroll Entry](#table-payroll-entry)
- [Payroll Period](#table-payroll-period)
- [Payroll Period Date](#table-payroll-period-date)
- [Payroll Settings](#table-payroll-settings)
- [Retention Bonus](#table-retention-bonus)
- [Salary Component](#table-salary-component)
- [Salary Component Account](#table-salary-component-account)
- [Salary Detail](#table-salary-detail)
- [Salary Slip](#table-salary-slip)
- [Salary Slip Leave](#table-salary-slip-leave)
- [Salary Slip Loan](#table-salary-slip-loan)
- [Salary Slip Timesheet](#table-salary-slip-timesheet)
- [Salary Structure](#table-salary-structure)
- [Salary Structure Assignment](#table-salary-structure-assignment)
- [Salary Withholding](#table-salary-withholding)
- [Salary Withholding Cycle](#table-salary-withholding-cycle)
- [Taxable Salary Slab](#table-taxable-salary-slab)

### Table: Additional Salary
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select | HR-ADS-.YY.-.MM.- | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| salary_component | Link | FK -> Salary Component | Yes |  |
| amount | Currency | currency | Yes |  |
| overwrite_salary_structure_amount | Check |  | No | 1 |
| deduct_full_tax_on_selected_payroll_date | Check |  | No | 0 |
| payroll_date | Date |  | No |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| company | Link | FK -> Company | Yes |  |
| type | Data |  | No |  |
| amended_from | Link | FK -> Additional Salary | No |  |
| is_recurring | Check |  | No | 0 |
| from_date | Date |  | No |  |
| to_date | Date |  | No |  |
| ref_doctype | Link | FK -> DocType | No |  |
| ref_docname | Dynamic Link | Polymorphic FK (depends on ref_doctype) | No |  |
| currency | Link | FK -> Currency | Yes |  |
| disabled | Check |  | No | 0 |

### Table: Arrear
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| amended_from | Link | FK -> Arrear | No |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| company | Link | FK -> Company | Yes |  |
| payroll_period | Link | FK -> Payroll Period | Yes |  |
| payroll_date | Date |  | Yes |  |
| arrear_start_date | Date |  | Yes |  |
| salary_structure | Link | FK -> Salary Structure | Yes |  |
| currency | Link | FK -> Currency | Yes |  |
| earning_arrears | Table | Child Table -> Payroll Correction Child | No |  |
| deduction_arrears | Table | Child Table -> Payroll Correction Child | No |  |
| accrual_arrears | Table | Child Table -> Payroll Correction Child | No |  |

### Table: Bulk Salary Structure Assignment
**Type**: Single DocType (One Row)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_structure | Link | FK -> Salary Structure | Yes |  |
| from_date | Date |  | Yes |  |
| income_tax_slab | Link | FK -> Income Tax Slab | No |  |
| payroll_payable_account | Link | FK -> Account | No |  |
| branch | Link | FK -> Branch | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| company | Link | FK -> Company | Yes |  |
| employment_type | Link | FK -> Employment Type | No |  |
| grade | Link | FK -> Employee Grade | No |  |
| currency | Link | FK -> Currency | No |  |

### Table: Employee Benefit Application
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| max_benefits | Currency | currency | No |  |
| remaining_benefit | Currency | currency | No |  |
| date | Date |  | Yes | Today |
| payroll_period | Link | FK -> Payroll Period | Yes |  |
| department | Link | FK -> Department | No |  |
| amended_from | Link | FK -> Employee Benefit Application | No |  |
| employee_benefits | Table | Child Table -> Employee Benefit Application Detail | Yes |  |
| total_amount | Currency | currency | No |  |
| currency | Link | FK -> Currency | Yes |  |
| company | Link | FK -> Company | Yes |  |

### Table: Employee Benefit Application Detail
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| max_benefit_amount | Currency | currency | Yes |  |
| amount | Currency | currency | Yes |  |
| salary_component | Link | FK -> Salary Component | Yes |  |

### Table: Employee Benefit Claim
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| earning_component | Link | FK -> Salary Component | Yes |  |
| max_amount_eligible | Currency | currency | No |  |
| claimed_amount | Currency | currency | Yes |  |
| amended_from | Link | FK -> Employee Benefit Claim | No |  |
| attachments | Attach |  | No |  |
| currency | Link | FK -> Currency | Yes |  |
| company | Link | FK -> Company | Yes |  |
| payroll_date | Date |  | Yes | Today |
| yearly_benefit | Currency |  | No |  |

### Table: Employee Benefit Detail
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes |  |
| amount | Currency |  | Yes |  |

### Table: Employee Benefit Ledger
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No |  |
| employee_name | Data |  | No |  |
| company | Data |  | No |  |
| transaction_type | Select | Accrual
Payout | No |  |
| posting_date | Date |  | No | Today |
| yearly_benefit | Currency |  | No |  |
| payroll_period | Link | FK -> Payroll Period | No |  |
| remarks | Data |  | No |  |
| amount | Currency |  | No |  |
| salary_component | Link | FK -> Salary Component | No |  |
| salary_slip | Link | FK -> Salary Slip | No |  |
| flexible_benefit | Check |  | No | 0 |
| reference_doctype | Link | FK -> DocType | No |  |
| reference_document | Dynamic Link | Polymorphic FK (depends on reference_doctype) | No |  |

### Table: Employee Cost Center
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| cost_center | Link | FK -> Cost Center | Yes |  |
| percentage | Int |  | Yes |  |

### Table: Employee Incentive
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| incentive_amount | Currency | currency | Yes |  |
| payroll_date | Date |  | Yes |  |
| amended_from | Link | FK -> Employee Incentive | No |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| salary_component | Link | FK -> Salary Component | Yes |  |
| currency | Link | FK -> Currency | Yes |  |
| company | Link | FK -> Company | Yes |  |

### Table: Employee Other Income
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| payroll_period | Link | FK -> Payroll Period | Yes |  |
| company | Link | FK -> Company | Yes |  |
| source | Data |  | No |  |
| amount | Currency | Company:company:default_currency | Yes |  |
| employee_name | Data |  | No |  |
| amended_from | Link | FK -> Employee Other Income | No |  |

### Table: Employee Tax Exemption Category
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| max_amount | Currency |  | No |  |
| is_active | Check |  | No | 1 |

### Table: Employee Tax Exemption Declaration
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| payroll_period | Link | FK -> Payroll Period | Yes |  |
| company | Link | FK -> Company | No |  |
| amended_from | Link | FK -> Employee Tax Exemption Declaration | No |  |
| declarations | Table | Child Table -> Employee Tax Exemption Declaration Category | No |  |
| total_declared_amount | Currency | currency | No |  |
| total_exemption_amount | Currency | currency | No |  |
| currency | Link | FK -> Currency | Yes |  |

### Table: Employee Tax Exemption Declaration Category
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| exemption_sub_category | Link | FK -> Employee Tax Exemption Sub Category | Yes |  |
| exemption_category | Link | FK -> Employee Tax Exemption Category | Yes |  |
| max_amount | Currency | currency | Yes |  |
| amount | Currency | currency | Yes |  |

### Table: Employee Tax Exemption Proof Submission
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| submission_date | Date |  | Yes | Today |
| payroll_period | Link | FK -> Payroll Period | Yes |  |
| company | Link | FK -> Company | Yes |  |
| tax_exemption_proofs | Table | Child Table -> Employee Tax Exemption Proof Submission Detail | No |  |
| total_actual_amount | Currency | currency | No |  |
| exemption_amount | Currency | currency | No |  |
| attachments | Attach |  | No |  |
| amended_from | Link | FK -> Employee Tax Exemption Proof Submission | No |  |
| currency | Link | FK -> Currency | Yes |  |

### Table: Employee Tax Exemption Proof Submission Detail
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| exemption_sub_category | Link | FK -> Employee Tax Exemption Sub Category | Yes |  |
| exemption_category | Read Only |  | Yes |  |
| max_amount | Currency | currency | Yes |  |
| type_of_proof | Data |  | Yes |  |
| amount | Currency | currency | No |  |
| attach_proof | Attach |  | No |  |

### Table: Employee Tax Exemption Sub Category
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| exemption_category | Link | FK -> Employee Tax Exemption Category | Yes |  |
| max_amount | Currency |  | No |  |
| is_active | Check |  | No | 1 |

### Table: Gratuity
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| company | Link | FK -> Company | Yes |  |
| posting_date | Date |  | Yes |  |
| current_work_experience | Float |  | No | 0 |
| amount | Currency |  | Yes | 0 |
| status | Select | Draft
Unpaid
Paid
Submitted
Cancelled | No | Draft |
| expense_account | Link | FK -> Account | No |  |
| mode_of_payment | Link | FK -> Mode of Payment | No |  |
| gratuity_rule | Link | FK -> Gratuity Rule | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| designation | Data |  | No |  |
| amended_from | Link | FK -> Gratuity | No |  |
| paid_amount | Currency |  | No | 0 |
| payable_account | Link | FK -> Account | No |  |
| cost_center | Link | FK -> Cost Center | No |  |
| pay_via_salary_slip | Check |  | No | 1 |
| payroll_date | Date |  | No |  |
| salary_component | Link | FK -> Salary Component | No |  |

### Table: Gratuity Applicable Component
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes |  |

### Table: Gratuity Rule
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| disable | Check |  | No | 0 |
| calculate_gratuity_amount_based_on | Select | Current Slab
Sum of all previous slabs | Yes |  |
| applicable_earnings_component | Table MultiSelect | Gratuity Applicable Component | Yes |  |
| gratuity_rule_slabs | Table | Child Table -> Gratuity Rule Slab | Yes |  |
| work_experience_calculation_function | Select | Round off Work Experience
Take Exact Completed Years
Manual | No | Round off Work Experience |
| total_working_days_per_year | Float |  | No | 365 |
| minimum_year_for_gratuity | Int |  | No |  |

### Table: Gratuity Rule Slab
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| fraction_of_applicable_earnings | Float |  | Yes |  |
| from_year | Int |  | Yes | 0 |
| to_year | Int |  | Yes | 0 |

### Table: Income Tax Slab
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| effective_from | Date |  | Yes |  |
| allow_tax_exemption | Check |  | No | 0 |
| amended_from | Link | FK -> Income Tax Slab | No |  |
| slabs | Table | Child Table -> Taxable Salary Slab | Yes |  |
| disabled | Check |  | No | 0 |
| standard_tax_exemption_amount | Currency | currency | No |  |
| company | Link | FK -> Company | No |  |
| other_taxes_and_charges | Table | Child Table -> Income Tax Slab Other Charges | No |  |
| currency | Link | FK -> Currency | Yes |  |
| tax_relief_limit | Currency |  | No |  |

### Table: Income Tax Slab Other Charges
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| description | Data |  | Yes |  |
| percent | Percent |  | Yes |  |
| min_taxable_income | Currency | currency | No |  |
| max_taxable_income | Currency | currency | No |  |

### Table: Payroll Correction
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| amended_from | Link | FK -> Payroll Correction | No |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| company | Link | FK -> Company | Yes |  |
| currency | Link | FK -> Currency | No |  |
| payroll_period | Link | FK -> Payroll Period | Yes |  |
| month_for_lwp_reversal | Select |  | Yes |  |
| salary_slip_reference | Link | FK -> Salary Slip | Yes |  |
| working_days | Float |  | No |  |
| lwp_days | Float |  | No |  |
| days_to_reverse | Float |  | Yes |  |
| earning_arrears | Table | Child Table -> Payroll Correction Child | No |  |
| deduction_arrears | Table | Child Table -> Payroll Correction Child | No |  |
| payroll_date | Date |  | Yes |  |
| accrual_arrears | Table | Child Table -> Payroll Correction Child | No |  |
| payment_days | Float |  | No |  |

### Table: Payroll Correction Child
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes |  |
| amount | Float |  | Yes |  |

### Table: Payroll Employee Detail
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| designation | Data |  | No |  |
| is_salary_withheld | Check |  | No | 0 |

### Table: Payroll Entry
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| posting_date | Date |  | Yes | Today |
| payroll_frequency | Select |
Monthly
Fortnightly
Bimonthly
Weekly
Daily | No |  |
| company | Link | FK -> Company | Yes |  |
| branch | Link | FK -> Branch | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| number_of_employees | Int |  | No |  |
| employees | Table | Child Table -> Payroll Employee Detail | No |  |
| validate_attendance | Check |  | No | 0 |
| salary_slip_based_on_timesheet | Check |  | No | 0 |
| start_date | Date |  | Yes |  |
| end_date | Date |  | Yes |  |
| deduct_tax_for_unsubmitted_tax_exemption_proof | Check |  | No | 0 |
| cost_center | Link | FK -> Cost Center | Yes | :Company |
| project | Link | FK -> Project | No |  |
| payment_account | Link | FK -> Account | No |  |
| amended_from | Link | FK -> Payroll Entry | No |  |
| salary_slips_created | Check |  | No | 0 |
| salary_slips_submitted | Check |  | No | 0 |
| bank_account | Link | FK -> Bank Account | No |  |
| currency | Link | FK -> Currency | Yes |  |
| exchange_rate | Float |  | Yes |  |
| payroll_payable_account | Link | FK -> Account | Yes |  |
| error_message | Small Text |  | No |  |
| status | Select | Draft
Submitted
Cancelled
Queued
Failed | No |  |
| grade | Link | FK -> Employee Grade | No |  |
| overtime_step | Select |
Create
Submit | No |  |

### Table: Payroll Period
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | Yes |  |
| start_date | Date |  | Yes |  |
| end_date | Date |  | Yes |  |
| periods | Table | Child Table -> Payroll Period Date | No |  |

### Table: Payroll Period Date
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| start_date | Date |  | Yes |  |
| end_date | Date |  | Yes |  |

### Table: Payroll Settings
**Type**: Single DocType (One Row)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| payroll_based_on | Select | Leave
Attendance | No | Leave |
| max_working_hours_against_timesheet | Float |  | No |  |
| include_holidays_in_total_working_days | Check |  | No | 0 |
| disable_rounded_total | Check |  | No | 0 |
| daily_wages_fraction_for_half_day | Float |  | No | 0.5 |
| email_salary_slip_to_employee | Check |  | No | 1 |
| encrypt_salary_slips_in_emails | Check |  | No | 0 |
| password_policy | Data |  | No |  |
| consider_unmarked_attendance_as | Select | Present
Absent | No |  |
| show_leave_balances_in_salary_slip | Check |  | No | 0 |
| process_payroll_accounting_entry_based_on_employee | Check |  | No | 0 |
| consider_marked_attendance_on_holidays | Check |  | No | 0 |
| sender | Link | FK -> Email Account | No |  |
| sender_email | Data |  | No |  |
| email_template | Link | FK -> Email Template | No |  |
| create_overtime_slip | Check |  | No | 0 |
| sender_copy | Link | FK -> Email Account | No |  |
| mandatory_benefit_application | Check |  | No | 0 |

### Table: Retention Bonus
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| bonus_payment_date | Date |  | Yes |  |
| bonus_amount | Currency | currency | Yes |  |
| amended_from | Link | FK -> Retention Bonus | No |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| date_of_joining | Data |  | No |  |
| salary_component | Link | FK -> Salary Component | Yes |  |
| currency | Link | FK -> Currency | Yes |  |

### Table: Salary Component
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Data |  | Yes |  |
| salary_component_abbr | Data |  | Yes |  |
| type | Select | Earning
Deduction | Yes |  |
| is_tax_applicable | Check |  | No | 1 |
| depends_on_payment_days | Check |  | No | 1 |
| do_not_include_in_total | Check |  | No | 0 |
| deduct_full_tax_on_selected_payroll_date | Check |  | No | 0 |
| disabled | Check |  | No | 0 |
| description | Small Text |  | No |  |
| statistical_component | Check |  | No | 0 |
| is_flexible_benefit | Check |  | No | 0 |
| max_benefit_amount | Currency |  | No |  |
| variable_based_on_taxable_salary | Check |  | No | 0 |
| accounts | Table | Child Table -> Salary Component Account | No |  |
| condition | Code | PythonExpression | No |  |
| amount_based_on_formula | Check |  | No | 0 |
| formula | Code | PythonExpression | No |  |
| amount | Currency |  | No |  |
| round_to_the_nearest_integer | Check |  | No | 0 |
| exempted_from_income_tax | Check |  | No | 0 |
| is_income_tax_component | Check |  | No | 0 |
| remove_if_zero_valued | Check |  | No | 1 |
| do_not_include_in_accounts | Check |  | No | 0 |
| arrear_component | Check |  | No | 0 |
| accrual_component | Check |  | No | 0 |
| payout_method | Select |
Accrue and payout at end of payroll period
Accrue per cycle, pay only on claim
Allow claim for full benefit amount | No |  |
| final_cycle_accrual_payout | Check |  | No | 0 |

### Table: Salary Component Account
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | No |  |
| account | Link | FK -> Account | No |  |

### Table: Salary Detail
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes |  |
| abbr | Data |  | No |  |
| statistical_component | Check |  | No | 0 |
| is_tax_applicable | Check |  | No | 0 |
| is_flexible_benefit | Check |  | No | 0 |
| variable_based_on_taxable_salary | Check |  | No | 0 |
| depends_on_payment_days | Check |  | No | 0 |
| deduct_full_tax_on_selected_payroll_date | Check |  | No | 0 |
| condition | Code | PythonExpression | No |  |
| amount_based_on_formula | Check |  | No | 0 |
| formula | Code | PythonExpression | No |  |
| amount | Currency | currency | No |  |
| do_not_include_in_total | Check |  | No | 0 |
| default_amount | Currency | currency | No |  |
| additional_amount | Currency | currency | No |  |
| tax_on_flexible_benefit | Currency | currency | No |  |
| tax_on_additional_salary | Currency | currency | No |  |
| additional_salary | Link | FK -> Additional Salary | No |  |
| exempted_from_income_tax | Check |  | No | 0 |
| year_to_date | Currency | currency | No |  |
| is_recurring_additional_salary | Check |  | No | 0 |
| do_not_include_in_accounts | Check |  | No | 0 |
| accrual_component | Check |  | No | 0 |

### Table: Salary Slip
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| posting_date | Date |  | Yes | Today |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Read Only |  | Yes |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| branch | Link | FK -> Branch | No |  |
| status | Select | Draft
Submitted
Cancelled
Withheld | No |  |
| journal_entry | Link | FK -> Journal Entry | No |  |
| payroll_entry | Link | FK -> Payroll Entry | No |  |
| company | Link | FK -> Company | Yes |  |
| letter_head | Link | FK -> Letter Head | No |  |
| salary_slip_based_on_timesheet | Check |  | No | 0 |
| start_date | Date |  | No |  |
| end_date | Date |  | No |  |
| salary_structure | Link | FK -> Salary Structure | Yes |  |
| payroll_frequency | Select |
Monthly
Fortnightly
Bimonthly
Weekly
Daily | No |  |
| total_working_days | Float |  | Yes |  |
| leave_without_pay | Float |  | No |  |
| payment_days | Float |  | Yes |  |
| timesheets | Table | Child Table -> Salary Slip Timesheet | No |  |
| total_working_hours | Float |  | No |  |
| hour_rate | Currency | currency | No |  |
| bank_name | Data |  | No |  |
| bank_account_no | Data |  | No |  |
| deduct_tax_for_unsubmitted_tax_exemption_proof | Check |  | No | 0 |
| earnings | Table | Child Table -> Salary Detail | No |  |
| deductions | Table | Child Table -> Salary Detail | No |  |
| gross_pay | Currency | currency | No |  |
| net_pay | Currency | currency | No |  |
| rounded_total | Currency | currency | No |  |
| amended_from | Link | FK -> Salary Slip | No |  |
| mode_of_payment | Select |  | No |  |
| absent_days | Float |  | No |  |
| unmarked_days | Float |  | No |  |
| currency | Link | FK -> Currency | Yes |  |
| total_deduction | Currency | currency | No |  |
| total_in_words | Data |  | No |  |
| base_hour_rate | Currency | Company:company:default_currency | No |  |
| base_gross_pay | Currency | Company:company:default_currency | No |  |
| exchange_rate | Float |  | Yes | 1.0 |
| base_total_deduction | Currency | Company:company:default_currency | No |  |
| base_net_pay | Currency | Company:company:default_currency | No |  |
| base_rounded_total | Currency | Company:company:default_currency | No |  |
| base_total_in_words | Data |  | No |  |
| year_to_date | Currency | currency | No |  |
| month_to_date | Currency | currency | No |  |
| base_year_to_date | Currency | Company:company:default_currency | No |  |
| base_month_to_date | Currency | Company:company:default_currency | No |  |
| leave_details | Table | Child Table -> Salary Slip Leave | No |  |
| gross_year_to_date | Currency | currency | No |  |
| base_gross_year_to_date | Currency | Company:company:default_currency | No |  |
| ctc | Currency | currency | No |  |
| income_from_other_sources | Currency | currency | No |  |
| total_earnings | Currency | currency | No |  |
| non_taxable_earnings | Currency | currency | No |  |
| deductions_before_tax_calculation | Currency | currency | No |  |
| tax_exemption_declaration | Currency | currency | No |  |
| standard_tax_exemption_amount | Currency | currency | No |  |
| annual_taxable_amount | Currency | currency | No |  |
| income_tax_deducted_till_date | Currency | currency | No |  |
| future_income_tax_deductions | Currency | currency | No |  |
| current_month_income_tax | Currency | currency | No |  |
| total_income_tax | Currency | currency | No |  |
| salary_withholding | Link | FK -> Salary Withholding | No |  |
| salary_withholding_cycle | Data |  | No |  |
| current_payroll_period | Link | FK -> Payroll Period | No |  |
| accrued_benefits | Table | Child Table -> Employee Benefit Detail | No |  |

### Table: Salary Slip Leave
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_type | Link | FK -> Leave Type | No |  |
| total_allocated_leaves | Float |  | No |  |
| expired_leaves | Float |  | No |  |
| used_leaves | Float |  | No |  |
| pending_leaves | Float |  | No |  |
| available_leaves | Float |  | No |  |

### Table: Salary Slip Loan
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| loan | Link | FK -> Loan | Yes |  |
| loan_account | Link | FK -> Account | No |  |
| interest_income_account | Link | FK -> Account | No |  |
| principal_amount | Currency | Company:company:default_currency | No |  |
| interest_amount | Currency | Company:company:default_currency | No |  |
| total_payment | Currency | Company:company:default_currency | No |  |
| loan_repayment_entry | Link | FK -> Loan Repayment | No |  |
| loan_product | Link | FK -> Loan Product | No |  |

### Table: Salary Slip Timesheet
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| time_sheet | Link | FK -> Timesheet | Yes |  |
| working_hours | Float |  | No |  |

### Table: Salary Structure
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | Yes |  |
| letter_head | Link | FK -> Letter Head | No |  |
| is_active | Select |
Yes
No | Yes | Yes |
| payroll_frequency | Select |
Monthly
Fortnightly
Bimonthly
Weekly
Daily | No | Monthly |
| is_default | Select | Yes
No | No | No |
| salary_slip_based_on_timesheet | Check |  | No | 0 |
| salary_component | Link | FK -> Salary Component | No |  |
| hour_rate | Currency | currency | No |  |
| leave_encashment_amount_per_day | Currency | currency | No |  |
| max_benefits | Currency | currency | No |  |
| earnings | Table | Child Table -> Salary Detail | No |  |
| deductions | Table | Child Table -> Salary Detail | No |  |
| total_earning | Currency | currency | No |  |
| total_deduction | Currency | currency | No |  |
| net_pay | Currency | currency | No |  |
| mode_of_payment | Link | FK -> Mode of Payment | No |  |
| payment_account | Link | FK -> Account | No |  |
| amended_from | Link | FK -> Salary Structure | No |  |
| currency | Link | FK -> Currency | Yes |  |
| employee_benefits | Table | Child Table -> Employee Benefit Detail | No |  |

### Table: Salary Structure Assignment
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| salary_structure | Link | FK -> Salary Structure | Yes |  |
| from_date | Date |  | Yes |  |
| company | Link | FK -> Company | Yes |  |
| base | Currency | currency | No |  |
| variable | Currency | currency | No |  |
| amended_from | Link | FK -> Salary Structure Assignment | No |  |
| income_tax_slab | Link | FK -> Income Tax Slab | No |  |
| currency | Link | FK -> Currency | Yes |  |
| payroll_payable_account | Link | FK -> Account | No |  |
| payroll_cost_centers | Table | Child Table -> Employee Cost Center | No |  |
| grade | Link | FK -> Employee Grade | No |  |
| tax_deducted_till_date | Currency | currency | No |  |
| taxable_earnings_till_date | Currency | currency | No |  |
| employee_benefits | Table | Child Table -> Employee Benefit Detail | No |  |
| max_benefits | Currency |  | No |  |

### Table: Salary Withholding
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| company | Link | FK -> Company | No |  |
| payroll_frequency | Select |
Monthly
Fortnightly
Bimonthly
Weekly
Daily | No |  |
| number_of_withholding_cycles | Int |  | Yes |  |
| posting_date | Date |  | Yes | Today |
| from_date | Date |  | Yes |  |
| to_date | Date |  | Yes |  |
| date_of_joining | Date |  | No |  |
| relieving_date | Date |  | No |  |
| reason_for_withholding_salary | Small Text |  | No |  |
| cycles | Table | Child Table -> Salary Withholding Cycle | No |  |
| amended_from | Link | FK -> Salary Withholding | No |  |
| status | Select |
Draft
Withheld
Released
Cancelled | No | Draft |

### Table: Salary Withholding Cycle
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| from_date | Date |  | Yes |  |
| to_date | Date |  | Yes |  |
| is_salary_released | Check |  | No | 0 |
| journal_entry | Link | FK -> Journal Entry | No |  |

### Table: Taxable Salary Slab
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| from_amount | Currency | currency | Yes | 0 |
| to_amount | Currency | currency | No |  |
| percent_deduction | Percent |  | Yes | 0 |
| condition | Code |  | No |  |

---
*Generated automatically for module Payroll*
