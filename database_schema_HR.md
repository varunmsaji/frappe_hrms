# Database Schema: HR

## Table of Contents
- [Appointment Letter](#table-appointment-letter)
- [Appointment Letter Template](#table-appointment-letter-template)
- [Appointment Letter content](#table-appointment-letter-content)
- [Appraisal](#table-appraisal)
- [Appraisal Cycle](#table-appraisal-cycle)
- [Appraisal Goal](#table-appraisal-goal)
- [Appraisal KRA](#table-appraisal-kra)
- [Appraisal Template](#table-appraisal-template)
- [Appraisal Template Goal](#table-appraisal-template-goal)
- [Appraisee](#table-appraisee)
- [Attendance](#table-attendance)
- [Attendance Request](#table-attendance-request)
- [Compensatory Leave Request](#table-compensatory-leave-request)
- [Daily Work Summary](#table-daily-work-summary)
- [Daily Work Summary Group](#table-daily-work-summary-group)
- [Daily Work Summary Group User](#table-daily-work-summary-group-user)
- [Department Approver](#table-department-approver)
- [Designation Skill](#table-designation-skill)
- [Earned Leave Schedule](#table-earned-leave-schedule)
- [Employee Advance](#table-employee-advance)
- [Employee Attendance Tool](#table-employee-attendance-tool)
- [Employee Boarding Activity](#table-employee-boarding-activity)
- [Employee Checkin](#table-employee-checkin)
- [Employee Feedback Criteria](#table-employee-feedback-criteria)
- [Employee Feedback Rating](#table-employee-feedback-rating)
- [Employee Grade](#table-employee-grade)
- [Employee Grievance](#table-employee-grievance)
- [Employee Health Insurance](#table-employee-health-insurance)
- [Employee Onboarding](#table-employee-onboarding)
- [Employee Onboarding Template](#table-employee-onboarding-template)
- [Employee Performance Feedback](#table-employee-performance-feedback)
- [Employee Promotion](#table-employee-promotion)
- [Employee Property History](#table-employee-property-history)
- [Employee Referral](#table-employee-referral)
- [Employee Separation](#table-employee-separation)
- [Employee Separation Template](#table-employee-separation-template)
- [Employee Skill](#table-employee-skill)
- [Employee Skill Map](#table-employee-skill-map)
- [Employee Training](#table-employee-training)
- [Employee Transfer](#table-employee-transfer)
- [Employment Type](#table-employment-type)
- [Exit Interview](#table-exit-interview)
- [Expected Skill Set](#table-expected-skill-set)
- [Expense Claim](#table-expense-claim)
- [Expense Claim Account](#table-expense-claim-account)
- [Expense Claim Advance](#table-expense-claim-advance)
- [Expense Claim Detail](#table-expense-claim-detail)
- [Expense Claim Type](#table-expense-claim-type)
- [Expense Taxes and Charges](#table-expense-taxes-and-charges)
- [Full and Final Asset](#table-full-and-final-asset)
- [Full and Final Outstanding Statement](#table-full-and-final-outstanding-statement)
- [Full and Final Statement](#table-full-and-final-statement)
- [Goal](#table-goal)
- [Grievance Type](#table-grievance-type)
- [HR Settings](#table-hr-settings)
- [Identification Document Type](#table-identification-document-type)
- [Interest](#table-interest)
- [Interview](#table-interview)
- [Interview Detail](#table-interview-detail)
- [Interview Feedback](#table-interview-feedback)
- [Interview Round](#table-interview-round)
- [Interview Type](#table-interview-type)
- [Interviewer](#table-interviewer)
- [Job Applicant](#table-job-applicant)
- [Job Applicant Source](#table-job-applicant-source)
- [Job Offer](#table-job-offer)
- [Job Offer Term](#table-job-offer-term)
- [Job Offer Term Template](#table-job-offer-term-template)
- [Job Opening](#table-job-opening)
- [Job Opening Template](#table-job-opening-template)
- [Job Requisition](#table-job-requisition)
- [KRA](#table-kra)
- [Leave Adjustment](#table-leave-adjustment)
- [Leave Allocation](#table-leave-allocation)
- [Leave Application](#table-leave-application)
- [Leave Block List](#table-leave-block-list)
- [Leave Block List Allow](#table-leave-block-list-allow)
- [Leave Block List Date](#table-leave-block-list-date)
- [Leave Control Panel](#table-leave-control-panel)
- [Leave Encashment](#table-leave-encashment)
- [Leave Ledger Entry](#table-leave-ledger-entry)
- [Leave Period](#table-leave-period)
- [Leave Policy](#table-leave-policy)
- [Leave Policy Assignment](#table-leave-policy-assignment)
- [Leave Policy Detail](#table-leave-policy-detail)
- [Leave Type](#table-leave-type)
- [Offer Term](#table-offer-term)
- [Overtime Details](#table-overtime-details)
- [Overtime Salary Component](#table-overtime-salary-component)
- [Overtime Slip](#table-overtime-slip)
- [Overtime Type](#table-overtime-type)
- [PWA Notification](#table-pwa-notification)
- [Purpose of Travel](#table-purpose-of-travel)
- [Shift Assignment](#table-shift-assignment)
- [Shift Assignment Tool](#table-shift-assignment-tool)
- [Shift Location](#table-shift-location)
- [Shift Request](#table-shift-request)
- [Shift Schedule](#table-shift-schedule)
- [Shift Schedule Assignment](#table-shift-schedule-assignment)
- [Shift Type](#table-shift-type)
- [Skill](#table-skill)
- [Skill Assessment](#table-skill-assessment)
- [Staffing Plan](#table-staffing-plan)
- [Staffing Plan Detail](#table-staffing-plan-detail)
- [Training Event](#table-training-event)
- [Training Event Employee](#table-training-event-employee)
- [Training Feedback](#table-training-feedback)
- [Training Program](#table-training-program)
- [Training Result](#table-training-result)
- [Training Result Employee](#table-training-result-employee)
- [Travel Itinerary](#table-travel-itinerary)
- [Travel Request](#table-travel-request)
- [Travel Request Costing](#table-travel-request-costing)
- [Upload Attendance](#table-upload-attendance)
- [Vehicle Log](#table-vehicle-log)
- [Vehicle Service](#table-vehicle-service)
- [Vehicle Service Item](#table-vehicle-service-item)

### Table: Appointment Letter
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| applicant_name | Data |  | Yes |  |
| appointment_date | Date |  | Yes |  |
| appointment_letter_template | Link | FK -> Appointment Letter Template | Yes |  |
| introduction | Long Text |  | Yes |  |
| job_applicant | Link | FK -> Job Applicant | Yes |  |
| company | Link | FK -> Company | Yes |  |
| closing_notes | Text |  | No |  |
| terms | Table | Child Table -> Appointment Letter content | Yes |  |

### Table: Appointment Letter Template
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| introduction | Long Text |  | Yes |  |
| closing_notes | Text |  | No |  |
| terms | Table | Child Table -> Appointment Letter content | Yes |  |
| template_name | Data |  | Yes |  |

### Table: Appointment Letter content
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | Yes |  |
| description | Long Text |  | Yes |  |

### Table: Appraisal
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select | HR-APR-.YYYY.- | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| company | Link | FK -> Company | Yes |  |
| designation | Link | FK -> Designation | No |  |
| appraisal_cycle | Link | FK -> Appraisal Cycle | Yes |  |
| appraisal_kra | Table | Child Table -> Appraisal KRA | No |  |
| total_score | Float |  | No |  |
| self_score | Float |  | No |  |
| avg_feedback_score | Float |  | No |  |
| employee_image | Attach Image |  | No |  |
| appraisal_template | Link | FK -> Appraisal Template | No |  |
| amended_from | Link | FK -> Appraisal | No |  |
| reflections | Text Editor |  | No |  |
| goals | Table | Child Table -> Appraisal Goal | No |  |
| remarks | Text |  | No |  |
| rate_goals_manually | Check |  | No | 0 |
| start_date | Date |  | No |  |
| end_date | Date |  | No |  |
| goal_score_percentage | Float |  | No |  |
| self_ratings | Table | Child Table -> Employee Feedback Rating | No |  |
| final_score | Float |  | No |  |

### Table: Appraisal Cycle
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| start_date | Date |  | Yes |  |
| end_date | Date |  | Yes |  |
| description | Text Editor |  | No |  |
| branch | Link | FK -> Branch | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| company | Link | FK -> Company | Yes |  |
| appraisees | Table | Child Table -> Appraisee | No |  |
| cycle_name | Data |  | Yes |  |
| kra_evaluation_method | Select | Automated Based on Goal Progress
Manual Rating | No | Automated Based on Goal Progress |
| status | Select | Not Started
In Progress
Completed | No | Not Started |
| final_score_formula | Code | PythonExpression | No |  |
| calculate_final_score_based_on_formula | Check |  | No | 0 |

### Table: Appraisal Goal
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| kra | Small Text |  | Yes |  |
| per_weightage | Float |  | Yes |  |
| score | Float |  | No |  |
| score_earned | Float |  | No |  |

### Table: Appraisal KRA
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| kra | Link | FK -> KRA | Yes |  |
| per_weightage | Percent |  | Yes |  |
| goal_completion | Percent |  | No |  |
| goal_score | Float |  | No |  |

### Table: Appraisal Template
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| description | Small Text |  | No |  |
| goals | Table | Child Table -> Appraisal Template Goal | Yes |  |
| rating_criteria | Table | Child Table -> Employee Feedback Rating | No |  |
| template_title | Data |  | Yes |  |

### Table: Appraisal Template Goal
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| per_weightage | Percent |  | Yes |  |
| key_result_area | Link | FK -> KRA | Yes |  |

### Table: Appraisee
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| designation | Data |  | No |  |
| branch | Link | FK -> Branch | No |  |
| appraisal_template | Link | FK -> Appraisal Template | No |  |

### Table: Attendance
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select | HR-ATT-.YYYY.- | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| working_hours | Float |  | No |  |
| status | Select |
Present
Absent
On Leave
Half Day
Work From Home | Yes | Present |
| leave_type | Link | FK -> Leave Type | No |  |
| leave_application | Link | FK -> Leave Application | No |  |
| attendance_date | Date |  | Yes |  |
| company | Link | FK -> Company | Yes |  |
| department | Link | FK -> Department | No |  |
| shift | Link | FK -> Shift Type | No |  |
| attendance_request | Link | FK -> Attendance Request | No |  |
| amended_from | Link | FK -> Attendance | No |  |
| late_entry | Check |  | No | 0 |
| early_exit | Check |  | No | 0 |
| in_time | Datetime |  | No |  |
| out_time | Datetime |  | No |  |
| half_day_status | Select |
Present
Absent | No |  |
| modify_half_day_status | Check |  | No | 0 |
| overtime_type | Link | FK -> Overtime Type | No |  |
| standard_working_hours | Float |  | No |  |
| actual_overtime_duration | Float |  | No |  |

### Table: Attendance Request
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| company | Link | FK -> Company | Yes |  |
| from_date | Date |  | Yes |  |
| to_date | Date |  | Yes |  |
| half_day | Check |  | No | 0 |
| half_day_date | Date |  | No |  |
| reason | Select | Work From Home
On Duty | Yes |  |
| explanation | Small Text |  | No |  |
| amended_from | Link | FK -> Attendance Request | No |  |
| shift | Link | FK -> Shift Type | No |  |
| include_holidays | Check |  | No | 0 |

### Table: Compensatory Leave Request
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| leave_type | Link | FK -> Leave Type | No |  |
| leave_allocation | Link | FK -> Leave Allocation | No |  |
| work_from_date | Date |  | Yes |  |
| work_end_date | Date |  | Yes |  |
| half_day | Check |  | No | 0 |
| half_day_date | Date |  | No |  |
| reason | Small Text |  | Yes |  |
| amended_from | Link | FK -> Compensatory Leave Request | No |  |

### Table: Daily Work Summary
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| daily_work_summary_group | Link | FK -> Daily Work Summary Group | No |  |
| status | Select | Open
Sent | No | Open |
| email_sent_to | Code |  | No |  |

### Table: Daily Work Summary Group
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| enabled | Check |  | No | 1 |
| users | Table | Child Table -> Daily Work Summary Group User | Yes |  |
| send_emails_at | Select | 00:00
01:00
02:00
03:00
04:00
05:00
06:00
07:00
08:00
09:00
10:00
11:00
12:00
13:00
14:00
15:00
16:00
17:00
18:00
19:00
20:00
21:00
22:00
23:00 | No |  |
| holiday_list | Link | FK -> Holiday List | No |  |
| subject | Data |  | No | What did you work on today? |
| message | Text Editor |  | No | <p>Please share what did you do today. If you reply by midnight, your response will be recorded!</p> |

### Table: Daily Work Summary Group User
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| user | Link | FK -> User | No |  |
| email | Read Only |  | No |  |

### Table: Department Approver
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| approver | Link | FK -> User | Yes |  |

### Table: Designation Skill
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill | Link | FK -> Skill | No |  |

### Table: Earned Leave Schedule
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| allocation_date | Date |  | No |  |
| number_of_leaves | Float |  | No |  |
| is_allocated | Check |  | No | 0 |
| failure_reason | Small Text |  | No |  |
| allocated_via | Select |
Scheduler
Leave Policy Assignment
Manually | No |  |
| attempted | Check |  | No | 0 |
| failed | Check |  | No | 0 |

### Table: Employee Advance
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select | HR-EAD-.YYYY.- | No |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Read Only |  | No |  |
| posting_date | Date |  | Yes | Today |
| department | Link | FK -> Department | No |  |
| purpose | Small Text |  | Yes |  |
| advance_amount | Currency | currency | Yes |  |
| claimed_amount | Currency | currency | No |  |
| status | Select | Draft
Paid
Unpaid
Claimed
Returned
Partly Claimed and Returned
Cancelled | No |  |
| company | Link | FK -> Company | Yes |  |
| amended_from | Link | FK -> Employee Advance | No |  |
| advance_account | Link | FK -> Account | No |  |
| mode_of_payment | Link | FK -> Mode of Payment | No |  |
| return_amount | Currency | currency | No |  |
| repay_unclaimed_amount_from_salary | Check |  | No | 0 |
| pending_amount | Currency | currency | No |  |
| currency | Link | FK -> Currency | Yes |  |
| base_paid_amount | Currency | Company:company:default_currency | No |  |
| paid_amount | Currency | currency | No |  |

### Table: Employee Attendance Tool
**Type**: Single DocType (One Row)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| date | Date |  | No | Today |
| department | Link | FK -> Department | No |  |
| branch | Link | FK -> Branch | No |  |
| company | Link | FK -> Company | No |  |
| status | Select |
Present
Absent
Half Day
Work From Home | No |  |
| late_entry | Check |  | No | 0 |
| early_exit | Check |  | No | 0 |
| shift | Link | FK -> Shift Type | No |  |
| employment_type | Link | FK -> Employment Type | No |  |
| designation | Link | FK -> Designation | No |  |
| employee_grade | Link | FK -> Employee Grade | No |  |
| half_day_status | Select | Present
Absent | No |  |
| filter_by_shift | Check |  | No | 0 |

### Table: Employee Boarding Activity
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| activity_name | Data |  | Yes |  |
| user | Link | FK -> User | No |  |
| role | Link | FK -> Role | No |  |
| task | Link | FK -> Task | No |  |
| task_weight | Float |  | No |  |
| required_for_employee_creation | Check |  | No | 0 |
| description | Text Editor |  | No |  |
| duration | Int |  | No |  |
| begin_on | Int |  | No |  |

### Table: Employee Checkin
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| log_type | Select |
IN
OUT | No |  |
| shift | Link | FK -> Shift Type | No |  |
| time | Datetime |  | Yes | Now |
| device_id | Data |  | No |  |
| skip_auto_attendance | Check |  | No | 0 |
| attendance | Link | FK -> Attendance | No |  |
| shift_start | Datetime |  | No |  |
| shift_end | Datetime |  | No |  |
| shift_actual_start | Datetime |  | No |  |
| shift_actual_end | Datetime |  | No |  |
| geolocation | Geolocation |  | No |  |
| latitude | Float |  | No |  |
| longitude | Float |  | No |  |
| offshift | Check |  | No | 0 |
| overtime_type | Link | FK -> Overtime Type | No |  |

### Table: Employee Feedback Criteria
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| criteria | Data |  | Yes |  |

### Table: Employee Feedback Rating
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| rating | Rating |  | No |  |
| criteria | Link | FK -> Employee Feedback Criteria | Yes |  |
| per_weightage | Percent |  | Yes |  |

### Table: Employee Grade
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| default_salary_structure | Link | FK -> Salary Structure | No |  |
| default_base_pay | Currency | currency | No |  |
| currency | Link | FK -> Currency | No |  |

### Table: Employee Grievance
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| grievance_type | Link | FK -> Grievance Type | Yes |  |
| date | Date |  | Yes |  |
| status | Select | Open
Investigated
Resolved
Invalid
Cancelled | Yes | Open |
| description | Text |  | Yes |  |
| cause_of_grievance | Text |  | No |  |
| resolved_by | Link | FK -> User | No |  |
| employee_responsible | Link | FK -> Employee | No |  |
| resolution_detail | Small Text |  | No |  |
| resolution_date | Date |  | No |  |
| grievance_against | Dynamic Link | Polymorphic FK (depends on grievance_against_party) | Yes |  |
| raised_by | Link | FK -> Employee | Yes |  |
| amended_from | Link | FK -> Employee Grievance | No |  |
| designation | Link | FK -> Designation | No |  |
| reports_to | Link | FK -> Employee | No |  |
| grievance_against_party | Link | FK -> DocType | Yes |  |
| associated_document_type | Link | FK -> DocType | No |  |
| associated_document | Dynamic Link | Polymorphic FK (depends on associated_document_type) | No |  |
| employee_name | Data |  | No |  |
| subject | Data |  | Yes |  |

### Table: Employee Health Insurance
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| health_insurance_name | Data |  | Yes |  |

### Table: Employee Onboarding
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| job_applicant | Link | FK -> Job Applicant | Yes |  |
| job_offer | Link | FK -> Job Offer | Yes |  |
| employee_name | Data |  | Yes |  |
| employee | Link | FK -> Employee | No |  |
| date_of_joining | Date |  | Yes |  |
| boarding_status | Select | Pending
In Process
Completed | No | Pending |
| notify_users_by_email | Check |  | No | 0 |
| employee_onboarding_template | Link | FK -> Employee Onboarding Template | No |  |
| company | Link | FK -> Company | Yes |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| employee_grade | Link | FK -> Employee Grade | No |  |
| project | Link | FK -> Project | No |  |
| activities | Table | Child Table -> Employee Boarding Activity | No |  |
| amended_from | Link | FK -> Employee Onboarding | No |  |
| boarding_begins_on | Date |  | Yes |  |
| holiday_list | Link | FK -> Holiday List | No |  |

### Table: Employee Onboarding Template
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | Yes |  |
| company | Link | FK -> Company | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| employee_grade | Link | FK -> Employee Grade | No |  |
| activities | Table | Child Table -> Employee Boarding Activity | No |  |

### Table: Employee Performance Feedback
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee_name | Data |  | No |  |
| total_score | Float |  | No |  |
| feedback | Text Editor |  | Yes |  |
| added_on | Datetime |  | Yes | Now |
| employee | Link | FK -> Employee | Yes |  |
| appraisal | Link | FK -> Appraisal | Yes |  |
| reviewer_designation | Link | FK -> Designation | No |  |
| reviewer | Link | FK -> Employee | Yes |  |
| reviewer_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| appraisal_cycle | Link | FK -> Appraisal Cycle | No |  |
| feedback_ratings | Table | Child Table -> Employee Feedback Rating | No |  |
| user | Link | FK -> User | No |  |
| amended_from | Link | FK -> Employee Performance Feedback | No |  |
| company | Link | FK -> Company | Yes |  |

### Table: Employee Promotion
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| promotion_date | Date |  | Yes |  |
| company | Link | FK -> Company | No |  |
| promotion_details | Table | Child Table -> Employee Property History | No |  |
| amended_from | Link | FK -> Employee Promotion | No |  |
| salary_currency | Link | FK -> Currency | No |  |
| current_ctc | Currency | salary_currency | No |  |
| revised_ctc | Currency | salary_currency | No |  |

### Table: Employee Property History
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| property | Data |  | No |  |
| current | Data |  | No |  |
| new | Data |  | No |  |
| fieldname | Data |  | No |  |

### Table: Employee Referral
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| first_name | Data |  | Yes |  |
| last_name | Data |  | Yes |  |
| full_name | Data |  | No |  |
| contact_no | Data | Phone | No |  |
| current_employer | Data |  | No |  |
| date | Date |  | Yes |  |
| status | Select | Pending
In Process
Accepted
Rejected
Cancelled | Yes |  |
| current_job_title | Data |  | No |  |
| resume | Attach |  | No |  |
| department | Link | FK -> Department | No |  |
| work_references | Text Editor |  | No |  |
| amended_from | Link | FK -> Employee Referral | No |  |
| for_designation | Link | FK -> Designation | Yes |  |
| email | Data | Email | Yes |  |
| is_applicable_for_referral_bonus | Check |  | No | 1 |
| qualification_reason | Text Editor |  | No |  |
| referrer | Link | FK -> Employee | Yes |  |
| referrer_name | Data |  | No |  |
| resume_link | Data |  | No |  |
| referral_payment_status | Select |
Unpaid
Paid | No |  |

### Table: Employee Separation
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| resignation_letter_date | Date |  | No |  |
| boarding_status | Select | Pending
In Process
Completed | No | Pending |
| notify_users_by_email | Check |  | No | 0 |
| employee_separation_template | Link | FK -> Employee Separation Template | No |  |
| company | Link | FK -> Company | Yes |  |
| project | Link | FK -> Project | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| employee_grade | Link | FK -> Employee Grade | No |  |
| activities | Table | Child Table -> Employee Boarding Activity | No |  |
| exit_interview | Text Editor |  | No |  |
| amended_from | Link | FK -> Employee Separation | No |  |
| boarding_begins_on | Date |  | Yes |  |

### Table: Employee Separation Template
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | Yes |  |
| company | Link | FK -> Company | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| employee_grade | Link | FK -> Employee Grade | No |  |
| activities | Table | Child Table -> Employee Boarding Activity | No |  |

### Table: Employee Skill
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill | Link | FK -> Skill | Yes |  |
| proficiency | Rating |  | Yes |  |
| evaluation_date | Date |  | No | Today |

### Table: Employee Skill Map
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No |  |
| employee_name | Read Only |  | No |  |
| designation | Read Only |  | No |  |
| employee_skills | Table | Child Table -> Employee Skill | No |  |
| trainings | Table | Child Table -> Employee Training | No |  |

### Table: Employee Training
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| training | Link | FK -> Training Event | No |  |
| training_date | Date |  | No |  |

### Table: Employee Transfer
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| transfer_date | Date |  | Yes |  |
| company | Link | FK -> Company | No |  |
| new_company | Link | FK -> Company | No |  |
| department | Link | FK -> Department | No |  |
| transfer_details | Table | Child Table -> Employee Property History | Yes |  |
| reallocate_leaves | Check |  | No | 0 |
| create_new_employee_id | Check |  | No | 0 |
| new_employee_id | Link | FK -> Employee | No |  |
| amended_from | Link | FK -> Employee Transfer | No |  |

### Table: Employment Type
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee_type_name | Data |  | Yes |  |

### Table: Exit Interview
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| relieving_date | Date |  | No |  |
| company | Link | FK -> Company | Yes |  |
| date | Date |  | No |  |
| ref_doctype | Link | FK -> DocType | No |  |
| reference_document_name | Dynamic Link | Polymorphic FK (depends on ref_doctype) | No |  |
| interviewers | Table MultiSelect | Interviewer | No |  |
| date_of_joining | Date |  | No |  |
| reports_to | Link | FK -> Employee | No |  |
| designation | Link | FK -> Designation | No |  |
| naming_series | Select | HR-EXIT-INT- | No |  |
| questionnaire_email_sent | Check |  | No | 0 |
| email | Data | Email | No |  |
| status | Select | Pending
Scheduled
Completed
Cancelled | Yes |  |
| employee_status | Select |
Employee Retained
Exit Confirmed | No |  |
| amended_from | Link | FK -> Exit Interview | No |  |
| interview_summary | Text Editor |  | No |  |

### Table: Expected Skill Set
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill | Link | FK -> Skill | Yes |  |
| description | Small Text |  | No |  |

### Table: Expense Claim
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select | HR-EXP-.YYYY.- | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| expense_approver | Link | FK -> User | No |  |
| approval_status | Select | Draft
Approved
Rejected
Cancelled | No | Draft |
| total_claimed_amount | Currency | currency | No |  |
| total_sanctioned_amount | Currency | currency | No |  |
| is_paid | Check |  | No | 0 |
| expenses | Table | Child Table -> Expense Claim Detail | Yes |  |
| posting_date | Date |  | Yes | Today |
| vehicle_log | Link | FK -> Vehicle Log | No |  |
| project | Link | FK -> Project | No |  |
| task | Link | FK -> Task | No |  |
| total_amount_reimbursed | Currency | currency | No |  |
| remark | Small Text |  | No |  |
| company | Link | FK -> Company | Yes |  |
| mode_of_payment | Link | FK -> Mode of Payment | No |  |
| clearance_date | Date |  | No |  |
| payable_account | Link | FK -> Account | No |  |
| cost_center | Link | FK -> Cost Center | No |  |
| status | Select | Draft
Paid
Unpaid
Rejected
Submitted
Cancelled | No | Draft |
| amended_from | Link | FK -> Expense Claim | No |  |
| advances | Table | Child Table -> Expense Claim Advance | No |  |
| total_advance_amount | Currency | currency | No |  |
| taxes | Table | Child Table -> Expense Taxes and Charges | No |  |
| grand_total | Currency | currency | No |  |
| total_taxes_and_charges | Currency | currency | No |  |
| delivery_trip | Link | FK -> Delivery Trip | No |  |
| currency | Link | FK -> Currency | Yes |  |
| exchange_rate | Float |  | Yes |  |
| base_total_sanctioned_amount | Currency | Company:company:default_currency | No |  |
| base_grand_total | Currency | Company:company:default_currency | No |  |
| base_total_advance_amount | Currency | Company:company:default_currency | No |  |
| base_total_taxes_and_charges | Currency | Company:company:default_currency | No |  |
| base_total_claimed_amount | Currency | Company:company:default_currency | No |  |
| bank_or_cash_account | Link | FK -> Account | No |  |
| gain_loss_account | Link | FK -> Account | No |  |
| total_exchange_gain_loss | Currency | Company:company:default_currency | No |  |

### Table: Expense Claim Account
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | No |  |
| default_account | Link | FK -> Account | Yes |  |

### Table: Expense Claim Advance
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee_advance | Link | FK -> Employee Advance | Yes |  |
| posting_date | Date |  | No |  |
| advance_paid | Currency | currency | No |  |
| unclaimed_amount | Currency | currency | Yes |  |
| allocated_amount | Currency | currency | No |  |
| advance_account | Link | FK -> Account | No |  |
| return_amount | Currency | currency | No |  |
| base_advance_paid | Currency | Company:company:default_currency | No |  |
| base_unclaimed_amount | Currency | Company:company:default_currency | No |  |
| base_allocated_amount | Currency | Company:company:default_currency | No |  |
| exchange_rate | Float |  | No |  |
| exchange_gain_loss | Currency | Company:company:default_currency | No |  |
| payment_entry | Link | FK -> Payment Entry | No |  |
| payment_entry_reference | Data |  | No |  |

### Table: Expense Claim Detail
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| expense_date | Date |  | No | Today |
| expense_type | Link | FK -> Expense Claim Type | Yes |  |
| default_account | Link | FK -> Account | No |  |
| description | Text Editor |  | No |  |
| amount | Currency | currency | Yes |  |
| sanctioned_amount | Currency | currency | No |  |
| cost_center | Link | FK -> Cost Center | No |  |
| project | Link | FK -> Project | No |  |
| base_amount | Currency | Company:company:default_currency | No |  |
| base_sanctioned_amount | Currency | Company:company:default_currency | No |  |

### Table: Expense Claim Type
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| expense_type | Data |  | Yes |  |
| description | Small Text |  | No |  |
| accounts | Table | Child Table -> Expense Claim Account | No |  |
| deferred_expense_account | Check |  | No | 0 |

### Table: Expense Taxes and Charges
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| account_head | Link | FK -> Account | Yes |  |
| cost_center | Link | FK -> Cost Center | No | :Company |
| description | Small Text |  | Yes |  |
| rate | Float |  | No |  |
| tax_amount | Currency | currency | No |  |
| total | Currency | currency | No |  |
| project | Link | FK -> Project | No |  |
| base_total | Currency | Company:company:default_currency | No |  |
| base_tax_amount | Currency | Company:company:default_currency | No |  |

### Table: Full and Final Asset
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| reference | Link | FK -> Asset Movement | Yes |  |
| status | Select | Owned
Returned | Yes |  |
| description | Small Text |  | No |  |
| asset_name | Data |  | No |  |
| date | Datetime |  | No |  |
| action | Select | Return
Recover Cost | Yes | Return |
| cost | Currency |  | No |  |
| account | Link | FK -> Account | No |  |
| actual_cost | Currency |  | No |  |

### Table: Full and Final Outstanding Statement
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| status | Select | Settled
Unsettled | No | Unsettled |
| remark | Small Text |  | No |  |
| reference_document | Dynamic Link | Polymorphic FK (depends on reference_document_type) | No |  |
| component | Data |  | Yes |  |
| account | Link | FK -> Account | No |  |
| amount | Currency |  | No |  |
| reference_document_type | Link | FK -> DocType | No |  |
| paid_via_salary_slip | Check |  | No | 0 |

### Table: Full and Final Statement
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| designation | Link | FK -> Designation | No |  |
| status | Select | Paid
Unpaid
Cancelled | No | Unpaid |
| department | Link | FK -> Department | No |  |
| amended_from | Link | FK -> Full and Final Statement | No |  |
| assets_allocated | Table | Child Table -> Full and Final Asset | No |  |
| relieving_date | Date |  | No |  |
| date_of_joining | Date |  | No |  |
| company | Link | FK -> Company | No |  |
| payables | Table | Child Table -> Full and Final Outstanding Statement | No |  |
| receivables | Table | Child Table -> Full and Final Outstanding Statement | No |  |
| transaction_date | Date |  | Yes |  |
| total_payable_amount | Currency |  | No |  |
| total_receivable_amount | Currency |  | No |  |
| total_asset_recovery_cost | Currency |  | No |  |

### Table: Goal
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| start_date | Date |  | Yes |  |
| progress | Percent |  | No |  |
| status | Select |
Pending
In Progress
Completed
Archived
Closed | No | Pending |
| description | Text Editor |  | No |  |
| lft | Int |  | No |  |
| rgt | Int |  | No |  |
| is_group | Check |  | No | 0 |
| old_parent | Link | FK -> Goal | No |  |
| parent_goal | Link | FK -> Goal | No |  |
| kra | Link | FK -> KRA | No |  |
| appraisal_cycle | Link | FK -> Appraisal Cycle | No |  |
| employee_name | Data |  | No |  |
| user | Data |  | No |  |
| end_date | Date |  | No |  |
| goal_name | Data |  | Yes |  |
| company | Link | FK -> Company | No |  |

### Table: Grievance Type
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| description | Text |  | No |  |

### Table: HR Settings
**Type**: Single DocType (One Row)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| retirement_age | Data |  | No |  |
| emp_created_by | Select | Naming Series
Employee Number
Full Name | No | Naming Series |
| expense_approver_mandatory_in_expense_claim | Check |  | No | 1 |
| leave_approver_mandatory_in_leave_application | Check |  | No | 1 |
| show_leaves_of_all_department_members_in_calendar | Check |  | No | 0 |
| auto_leave_encashment | Check |  | No | 0 |
| role_allowed_to_create_backdated_leave_application | Link | FK -> Role | No |  |
| send_leave_notification | Check |  | No | 1 |
| leave_approval_notification_template | Link | FK -> Email Template | No |  |
| leave_status_notification_template | Link | FK -> Email Template | No |  |
| standard_working_hours | Float |  | No |  |
| remind_before | Time |  | No | 00:15:00 |
| send_holiday_reminders | Check |  | No | 1 |
| send_work_anniversary_reminders | Check |  | No | 1 |
| frequency | Select | Weekly
Monthly | No | Weekly |
| send_birthday_reminders | Check |  | No | 1 |
| send_interview_reminder | Check |  | No | 0 |
| send_interview_feedback_reminder | Check |  | No | 0 |
| feedback_reminder_notification_template | Link | FK -> Email Template | No |  |
| interview_reminder_template | Link | FK -> Email Template | No |  |
| restrict_backdated_leave_application | Check |  | No | 0 |
| check_vacancies | Check |  | No | 0 |
| exit_questionnaire_web_form | Link | FK -> Web Form | No |  |
| exit_questionnaire_notification_template | Link | FK -> Email Template | No |  |
| sender | Link | FK -> Email Account | No |  |
| sender_email | Data |  | No |  |
| hiring_sender | Link | FK -> Email Account | No |  |
| hiring_sender_email | Data |  | No |  |
| allow_multiple_shift_assignments | Check |  | No | 0 |
| allow_employee_checkin_from_mobile_app | Check |  | No | 1 |
| allow_geolocation_tracking | Check |  | No | 0 |
| unlink_payment_on_cancellation_of_employee_advance | Check |  | No | 0 |
| prevent_self_leave_approval | Check |  | No | 0 |
| prevent_self_expense_approval | Check |  | No | 0 |

### Table: Identification Document Type
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| identification_document_type | Data |  | No |  |

### Table: Interest
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| interest | Data |  | Yes |  |

### Table: Interview
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| job_applicant | Link | FK -> Job Applicant | Yes |  |
| job_opening | Link | FK -> Job Opening | No |  |
| interview_round | Link | FK -> Interview Round | Yes |  |
| status | Select | Pending
Under Review
Cleared
Rejected
Cancelled | Yes | Pending |
| average_rating | Rating |  | No |  |
| interview_summary | Text |  | No |  |
| resume_link | Data |  | No |  |
| expected_average_rating | Rating |  | No |  |
| designation | Link | FK -> Designation | No |  |
| amended_from | Link | FK -> Interview | No |  |
| scheduled_on | Date |  | Yes |  |
| reminded | Check |  | No | 0 |
| from_time | Time |  | Yes |  |
| to_time | Time |  | Yes |  |
| interview_details | Table | Child Table -> Interview Detail | No |  |

### Table: Interview Detail
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| interviewer | Link | FK -> User | No |  |

### Table: Interview Feedback
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| interview | Link | FK -> Interview | Yes |  |
| interview_round | Link | FK -> Interview Round | Yes |  |
| interviewer | Link | FK -> User | Yes |  |
| skill_assessment | Table | Child Table -> Skill Assessment | Yes |  |
| average_rating | Rating |  | No |  |
| amended_from | Link | FK -> Interview Feedback | No |  |
| feedback | Text |  | No |  |
| result | Select |
Cleared
Rejected | Yes |  |
| job_applicant | Link | FK -> Job Applicant | No |  |

### Table: Interview Round
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| round_name | Data |  | Yes |  |
| designation | Link | FK -> Designation | No |  |
| expected_skill_set | Table | Child Table -> Expected Skill Set | Yes |  |
| expected_average_rating | Rating |  | No |  |
| interview_type | Link | FK -> Interview Type | No |  |
| interviewers | Table MultiSelect | Interviewer | No |  |

### Table: Interview Type
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| description | Text |  | No |  |

### Table: Interviewer
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| user | Link | FK -> User | No |  |

### Table: Job Applicant
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| applicant_name | Data |  | Yes |  |
| email_id | Data | Email | Yes |  |
| status | Select | Open
Replied
Rejected
Hold
Accepted | Yes |  |
| job_title | Link | FK -> Job Opening | No |  |
| source | Link | FK -> Job Applicant Source | No |  |
| source_name | Link | FK -> Employee | No |  |
| cover_letter | Text |  | No |  |
| resume_attachment | Attach |  | No |  |
| notes | Data |  | No |  |
| phone_number | Data | Phone | No |  |
| country | Link | FK -> Country | No |  |
| resume_link | Data |  | No |  |
| applicant_rating | Rating |  | No |  |
| lower_range | Currency | currency | No |  |
| upper_range | Currency | currency | No |  |
| currency | Link | FK -> Currency | No |  |
| employee_referral | Link | FK -> Employee Referral | No |  |
| designation | Link | FK -> Designation | No |  |

### Table: Job Applicant Source
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| source_name | Data |  | Yes |  |
| details | Text Editor |  | No |  |

### Table: Job Offer
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| job_applicant | Link | FK -> Job Applicant | Yes |  |
| applicant_name | Data |  | Yes |  |
| applicant_email | Data | Email | No |  |
| status | Select | Awaiting Response
Accepted
Rejected
Cancelled | No |  |
| offer_date | Date |  | Yes |  |
| designation | Link | FK -> Designation | Yes |  |
| company | Link | FK -> Company | Yes |  |
| offer_terms | Table | Child Table -> Job Offer Term | No |  |
| select_terms | Link | FK -> Terms and Conditions | No |  |
| terms | Text Editor |  | No |  |
| letter_head | Link | FK -> Letter Head | No |  |
| select_print_heading | Link | FK -> Print Heading | No |  |
| amended_from | Link | FK -> Job Offer | No |  |
| job_offer_term_template | Link | FK -> Job Offer Term Template | No |  |

### Table: Job Offer Term
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| offer_term | Link | FK -> Offer Term | Yes |  |
| value | Small Text |  | Yes |  |

### Table: Job Offer Term Template
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | No |  |
| offer_terms | Table | Child Table -> Job Offer Term | No |  |

### Table: Job Opening
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| job_title | Data |  | Yes |  |
| company | Link | FK -> Company | Yes |  |
| status | Select | Open
Closed | No |  |
| designation | Link | FK -> Designation | Yes |  |
| department | Link | FK -> Department | No |  |
| staffing_plan | Link | FK -> Staffing Plan | No |  |
| planned_vacancies | Int |  | No |  |
| publish | Check |  | No | 0 |
| route | Data |  | No |  |
| description | Text Editor |  | No |  |
| currency | Link | FK -> Currency | No |  |
| lower_range | Currency | currency | No |  |
| upper_range | Currency | currency | No |  |
| job_application_route | Data |  | No |  |
| publish_salary_range | Check |  | No | 0 |
| job_requisition | Link | FK -> Job Requisition | No |  |
| vacancies | Int |  | No |  |
| posted_on | Datetime |  | No | Now |
| closes_on | Date |  | No |  |
| employment_type | Link | FK -> Employment Type | No |  |
| location | Link | FK -> Branch | No |  |
| closed_on | Date |  | No |  |
| salary_per | Select | Month
Year | No | Month |
| publish_applications_received | Check |  | No | 1 |
| job_opening_template | Link | FK -> Job Opening Template | No |  |

### Table: Job Opening Template
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| department | Link | FK -> Department | No |  |
| employment_type | Link | FK -> Employment Type | No |  |
| location | Link | FK -> Branch | No |  |
| template_title | Data |  | Yes |  |
| description | Text Editor |  | No |  |

### Table: Job Requisition
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| designation | Link | FK -> Designation | Yes |  |
| no_of_positions | Int |  | Yes |  |
| expected_compensation | Currency | Company:company:default_currency | Yes |  |
| status | Select | Pending
Open & Approved
Rejected
Filled
On Hold
Cancelled | Yes |  |
| company | Link | FK -> Company | Yes |  |
| requested_by | Link | FK -> Employee | Yes |  |
| requested_by_name | Data |  | No |  |
| requested_by_dept | Link | FK -> Department | No |  |
| requested_by_designation | Link | FK -> Designation | No |  |
| posting_date | Date |  | Yes | Today |
| expected_by | Date |  | No |  |
| completed_on | Date |  | No |  |
| description | Text Editor |  | Yes |  |
| naming_series | Select | HR-HIREQ- | No |  |
| reason_for_requesting | Text |  | No |  |
| department | Link | FK -> Department | No |  |
| time_to_fill | Duration |  | No |  |

### Table: KRA
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | Yes |  |
| description | Small Text |  | No |  |

### Table: Leave Adjustment
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| amended_from | Link | FK -> Leave Adjustment | No |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| leave_type | Link | FK -> Leave Type | Yes |  |
| leave_allocation | Link | FK -> Leave Allocation | Yes |  |
| from_date | Date |  | No |  |
| naming_series | Select | HR-LAD-.YYYY.- | Yes |  |
| to_date | Date |  | No |  |
| allocated_leaves | Float |  | No |  |
| posting_date | Date |  | Yes | Today |
| leaves_to_adjust | Float |  | Yes |  |
| adjustment_type | Select |
Allocate
Reduce | Yes |  |
| leaves_after_adjustment | Float |  | No |  |
| reason_for_adjustment | Small Text |  | No |  |

### Table: Leave Allocation
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select | HR-LAL-.YYYY.- | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| leave_type | Link | FK -> Leave Type | Yes |  |
| from_date | Date |  | Yes |  |
| to_date | Date |  | Yes |  |
| new_leaves_allocated | Float |  | No |  |
| carry_forward | Check |  | No | 0 |
| unused_leaves | Float |  | No |  |
| total_leaves_allocated | Float |  | Yes |  |
| total_leaves_encashed | Float |  | No |  |
| compensatory_request | Link | FK -> Compensatory Leave Request | No |  |
| leave_period | Link | FK -> Leave Period | No |  |
| leave_policy | Link | FK -> Leave Policy | No |  |
| expired | Check |  | No | 0 |
| amended_from | Link | FK -> Leave Allocation | No |  |
| description | Small Text |  | No |  |
| carry_forwarded_leaves_count | Float |  | No |  |
| leave_policy_assignment | Link | FK -> Leave Policy Assignment | No |  |
| company | Link | FK -> Company | Yes |  |
| earned_leave_schedule | Table | Child Table -> Earned Leave Schedule | No |  |

### Table: Leave Application
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select | HR-LAP-.YYYY.- | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| leave_type | Link | FK -> Leave Type | Yes |  |
| department | Link | FK -> Department | No |  |
| leave_balance | Float |  | No |  |
| from_date | Date |  | Yes |  |
| to_date | Date |  | Yes |  |
| half_day | Check |  | No | 0 |
| half_day_date | Date |  | No |  |
| total_leave_days | Float |  | No |  |
| description | Small Text |  | No |  |
| leave_approver | Link | FK -> User | No |  |
| leave_approver_name | Data |  | No |  |
| status | Select | Open
Approved
Rejected
Cancelled | Yes | Open |
| posting_date | Date |  | Yes | Today |
| company | Link | FK -> Company | Yes |  |
| follow_via_email | Check |  | No | 1 |
| salary_slip | Link | FK -> Salary Slip | No |  |
| letter_head | Link | FK -> Letter Head | No |  |
| color | Color |  | No |  |
| amended_from | Link | FK -> Leave Application | No |  |

### Table: Leave Block List
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_block_list_name | Data |  | Yes |  |
| company | Link | FK -> Company | Yes |  |
| applies_to_all_departments | Check |  | No | 0 |
| leave_block_list_dates | Table | Child Table -> Leave Block List Date | Yes |  |
| leave_block_list_allowed | Table | Child Table -> Leave Block List Allow | No |  |
| leave_type | Link | FK -> Leave Type | No |  |

### Table: Leave Block List Allow
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| allow_user | Link | FK -> User | Yes |  |

### Table: Leave Block List Date
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| block_date | Date |  | Yes |  |
| reason | Text |  | Yes |  |

### Table: Leave Control Panel
**Type**: Single DocType (One Row)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | No |  |
| employment_type | Link | FK -> Employment Type | No |  |
| branch | Link | FK -> Branch | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| employee_grade | Link | FK -> Employee Grade | No |  |
| from_date | Date |  | No | Today |
| to_date | Date |  | No |  |
| leave_policy | Link | FK -> Leave Policy | No |  |
| leave_type | Link | FK -> Leave Type | No |  |
| carry_forward | Check |  | No | 1 |
| no_of_days | Float |  | No |  |
| dates_based_on | Select | Leave Period
Joining Date
Custom Range | No | Leave Period |
| leave_period | Link | FK -> Leave Period | No |  |
| allocate_based_on_leave_policy | Check |  | No | 1 |

### Table: Leave Encashment
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_period | Link | FK -> Leave Period | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| leave_type | Link | FK -> Leave Type | Yes |  |
| leave_allocation | Link | FK -> Leave Allocation | No |  |
| leave_balance | Float |  | No |  |
| amended_from | Link | FK -> Leave Encashment | No |  |
| encashment_amount | Currency | currency | No |  |
| encashment_date | Date |  | No | Today |
| additional_salary | Link | FK -> Additional Salary | No |  |
| currency | Link | FK -> Currency | Yes |  |
| company | Link | FK -> Company | Yes |  |
| encashment_days | Float |  | No |  |
| actual_encashable_days | Float |  | No |  |
| payable_account | Link | FK -> Account | No |  |
| pay_via_payment_entry | Check |  | No | 0 |
| paid_amount | Currency |  | No | 0.0 |
| status | Select | Draft
Unpaid
Paid
Submitted
Cancelled | No |  |
| posting_date | Date |  | No | Today |
| expense_account | Link | FK -> Account | No |  |
| cost_center | Link | FK -> Cost Center | No |  |

### Table: Leave Ledger Entry
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No |  |
| employee_name | Data |  | No |  |
| leave_type | Link | FK -> Leave Type | No |  |
| amended_from | Link | FK -> Leave Ledger Entry | No |  |
| transaction_type | Link | FK -> DocType | No |  |
| transaction_name | Dynamic Link | Polymorphic FK (depends on transaction_type) | No |  |
| leaves | Float |  | No |  |
| from_date | Date |  | No |  |
| to_date | Date |  | No |  |
| is_carry_forward | Check |  | No | 0 |
| is_expired | Check |  | No | 0 |
| is_lwp | Check |  | No | 0 |
| holiday_list | Link | FK -> Holiday List | No |  |
| company | Link | FK -> Company | Yes |  |

### Table: Leave Period
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| from_date | Date |  | Yes |  |
| to_date | Date |  | Yes |  |
| is_active | Check |  | No | 0 |
| company | Link | FK -> Company | Yes |  |
| optional_holiday_list | Link | FK -> Holiday List | No |  |

### Table: Leave Policy
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_policy_details | Table | Child Table -> Leave Policy Detail | Yes |  |
| amended_from | Link | FK -> Leave Policy | No |  |
| title | Data |  | Yes |  |

### Table: Leave Policy Assignment
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| leave_policy | Link | FK -> Leave Policy | Yes |  |
| assignment_based_on | Select |
Leave Period
Joining Date | No |  |
| leave_period | Link | FK -> Leave Period | No |  |
| effective_from | Date |  | Yes |  |
| effective_to | Date |  | Yes |  |
| company | Link | FK -> Company | No |  |
| amended_from | Link | FK -> Leave Policy Assignment | No |  |
| carry_forward | Check |  | No | 0 |
| leaves_allocated | Check |  | No | 0 |

### Table: Leave Policy Detail
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_type | Link | FK -> Leave Type | Yes |  |
| annual_allocation | Float |  | Yes |  |

### Table: Leave Type
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_type_name | Data |  | Yes |  |
| max_leaves_allowed | Float |  | No |  |
| applicable_after | Int |  | No |  |
| max_continuous_days_allowed | Int |  | No |  |
| is_carry_forward | Check |  | No | 0 |
| is_lwp | Check |  | No | 0 |
| is_optional_leave | Check |  | No | 0 |
| allow_negative | Check |  | No | 0 |
| include_holiday | Check |  | No | 0 |
| is_compensatory | Check |  | No | 0 |
| expire_carry_forwarded_leaves_after_days | Int |  | No |  |
| allow_encashment | Check |  | No | 0 |
| earning_component | Link | FK -> Salary Component | No |  |
| is_earned_leave | Check |  | No | 0 |
| earned_leave_frequency | Select | Monthly
Quarterly
Half-Yearly
Yearly | No |  |
| rounding | Select |
0.25
0.5
1.0 | No |  |
| maximum_carry_forwarded_leaves | Float |  | No |  |
| is_ppl | Check |  | No | 0 |
| fraction_of_daily_salary_per_leave | Float |  | No |  |
| allow_over_allocation | Check |  | No | 0 |
| allocate_on_day | Select | First Day
Last Day
Date of Joining | No | Last Day |
| max_encashable_leaves | Int |  | No |  |
| non_encashable_leaves | Int |  | No |  |

### Table: Offer Term
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| offer_term | Data |  | Yes |  |

### Table: Overtime Details
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| reference_document | Link | FK -> Attendance | No |  |
| date | Date |  | Yes |  |
| overtime_type | Link | FK -> Overtime Type | Yes |  |
| overtime_duration | Float |  | Yes |  |
| maximum_overtime_hours_allowed | Float |  | No |  |
| standard_working_hours | Float |  | Yes |  |

### Table: Overtime Salary Component
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes |  |

### Table: Overtime Slip
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| amended_from | Link | FK -> Overtime Slip | No |  |
| posting_date | Date |  | Yes | Today |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| company | Link | FK -> Company | Yes |  |
| overtime_details | Table | Child Table -> Overtime Details | Yes |  |
| total_overtime_duration | Float |  | No |  |
| salary_slip | Link | FK -> Salary Slip | No |  |
| start_date | Date |  | Yes |  |
| end_date | Date |  | Yes |  |
| payroll_entry | Link | FK -> Payroll Entry | No |  |
| submitted_via_payroll_entry | Check |  | No | 0 |

### Table: Overtime Type
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| overtime_salary_component | Link | FK -> Salary Component | Yes |  |
| applicable_salary_component | Table MultiSelect | Overtime Salary Component | No |  |
| maximum_overtime_hours_allowed | Float |  | No |  |
| standard_multiplier | Float |  | Yes |  |
| applicable_for_weekend | Check |  | Yes | 0 |
| weekend_multiplier | Float |  | No |  |
| applicable_for_public_holiday | Check |  | No | 0 |
| public_holiday_multiplier | Float |  | No |  |
| hourly_rate | Currency |  | No |  |
| overtime_calculation_method | Select | Salary Component Based
Fixed Hourly Rate | No | Salary Component Based |

### Table: PWA Notification
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| from_user | Link | FK -> User | No |  |
| to_user | Link | FK -> User | No |  |
| message | Text Editor |  | No |  |
| read | Check |  | No | 0 |
| reference_document_type | Link | FK -> DocType | No |  |
| reference_document_name | Data |  | No |  |

### Table: Purpose of Travel
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| purpose_of_travel | Data |  | No |  |

### Table: Shift Assignment
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| shift_type | Link | FK -> Shift Type | Yes |  |
| company | Link | FK -> Company | Yes |  |
| shift_request | Link | FK -> Shift Request | No |  |
| amended_from | Link | FK -> Shift Assignment | No |  |
| start_date | Date |  | Yes |  |
| end_date | Date |  | No |  |
| status | Select | Active
Inactive | No | Active |
| shift_location | Link | FK -> Shift Location | No |  |
| shift_schedule_assignment | Link | FK -> Shift Schedule Assignment | No |  |
| overtime_type | Link | FK -> Overtime Type | No |  |

### Table: Shift Assignment Tool
**Type**: Single DocType (One Row)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| action | Select | Assign Shift
Assign Shift Schedule
Process Shift Requests | Yes | Assign Shift |
| company | Link | FK -> Company | Yes |  |
| shift_type | Link | FK -> Shift Type | No |  |
| status | Select | Active
Inactive | No | Active |
| start_date | Date |  | No |  |
| end_date | Date |  | No |  |
| branch | Link | FK -> Branch | No |  |
| department | Link | FK -> Department | No |  |
| designation | Link | FK -> Designation | No |  |
| employment_type | Link | FK -> Employment Type | No |  |
| shift_type_filter | Link | FK -> Shift Type | No |  |
| approver | Link | FK -> User | No |  |
| from_date | Date |  | No |  |
| to_date | Date |  | No |  |
| grade | Link | FK -> Employee Grade | No |  |
| shift_location | Link | FK -> Shift Location | No |  |
| shift_schedule | Link | FK -> Shift Schedule | No |  |

### Table: Shift Location
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| location_name | Data |  | Yes |  |
| checkin_radius | Int |  | No |  |
| longitude | Float |  | No |  |
| geolocation | Geolocation |  | No |  |
| latitude | Float |  | No |  |

### Table: Shift Request
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| shift_type | Link | FK -> Shift Type | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| department | Link | FK -> Department | No |  |
| company | Link | FK -> Company | Yes |  |
| from_date | Date |  | Yes |  |
| to_date | Date |  | No |  |
| amended_from | Link | FK -> Shift Request | No |  |
| status | Select | Draft
Approved
Rejected | Yes | Draft |
| approver | Link | FK -> User | Yes |  |

### Table: Shift Schedule
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| frequency | Select | Every Week
Every 2 Weeks
Every 3 Weeks
Every 4 Weeks | Yes |  |
| repeat_on_days | Table | Child Table -> Assignment Rule Day | Yes |  |
| shift_type | Link | FK -> Shift Type | Yes |  |
| amended_from | Link | FK -> Shift Schedule | No |  |

### Table: Shift Schedule Assignment
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| enabled | Check |  | No | 1 |
| create_shifts_after | Date |  | No | Today |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| company | Link | FK -> Company | Yes |  |
| shift_status | Select | Active
Inactive | No | Active |
| shift_schedule | Link | FK -> Shift Schedule | Yes |  |
| shift_location | Link | FK -> Shift Location | No |  |

### Table: Shift Type
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| start_time | Time |  | Yes |  |
| end_time | Time |  | Yes |  |
| holiday_list | Link | FK -> Holiday List | No |  |
| determine_check_in_and_check_out | Select | Alternating entries as IN and OUT during the same shift
Strictly based on Log Type in Employee Checkin | No |  |
| working_hours_calculation_based_on | Select | First Check-in and Last Check-out
Every Valid Check-in and Check-out | No |  |
| working_hours_threshold_for_half_day | Float |  | No |  |
| working_hours_threshold_for_absent | Float |  | No |  |
| begin_check_in_before_shift_start_time | Int |  | No | 60 |
| late_entry_grace_period | Int |  | No |  |
| early_exit_grace_period | Int |  | No |  |
| allow_check_out_after_shift_end_time | Int |  | No | 60 |
| enable_auto_attendance | Check |  | No | 0 |
| process_attendance_after | Date |  | No | Today |
| last_sync_of_checkin | Datetime |  | No |  |
| mark_auto_attendance_on_holidays | Check |  | No | 0 |
| enable_late_entry_marking | Check |  | No | 0 |
| enable_early_exit_marking | Check |  | No | 0 |
| color | Select | Blue
Cyan
Fuchsia
Green
Lime
Orange
Pink
Red
Violet
Yellow | No | Blue |
| auto_update_last_sync | Check |  | No | 0 |
| allow_overtime | Check |  | No | 0 |
| overtime_type | Link | FK -> Overtime Type | No |  |

### Table: Skill
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill_name | Data |  | No |  |
| description | Text |  | No |  |

### Table: Skill Assessment
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill | Link | FK -> Skill | Yes |  |
| rating | Rating |  | Yes |  |

### Table: Staffing Plan
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | Yes |  |
| department | Link | FK -> Department | No |  |
| from_date | Date |  | Yes |  |
| to_date | Date |  | Yes |  |
| staffing_details | Table | Child Table -> Staffing Plan Detail | Yes |  |
| total_estimated_budget | Currency | Company:company:default_currency | No | 0.00 |
| amended_from | Link | FK -> Staffing Plan | No |  |

### Table: Staffing Plan Detail
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| designation | Link | FK -> Designation | Yes |  |
| number_of_positions | Int |  | No |  |
| estimated_cost_per_position | Currency | Company:company:default_currency | No |  |
| current_count | Int |  | No |  |
| current_openings | Int |  | No |  |
| vacancies | Int |  | No |  |
| total_estimated_cost | Currency | Company:company:default_currency | No |  |

### Table: Training Event
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| event_name | Data |  | Yes |  |
| training_program | Link | FK -> Training Program | No |  |
| event_status | Select | Scheduled
Completed
Cancelled | Yes |  |
| has_certificate | Check |  | No | 0 |
| type | Select | Seminar
Theory
Workshop
Conference
Exam
Internet
Self-Study | Yes |  |
| level | Select |
Beginner
Intermediate
Advance | No |  |
| company | Link | FK -> Company | No |  |
| trainer_name | Data |  | No |  |
| trainer_email | Data |  | No |  |
| supplier | Link | FK -> Supplier | No |  |
| contact_number | Data |  | No |  |
| course | Data |  | No |  |
| location | Data |  | Yes |  |
| start_time | Datetime |  | Yes |  |
| end_time | Datetime |  | Yes |  |
| introduction | Text Editor |  | Yes |  |
| employees | Table | Child Table -> Training Event Employee | No |  |
| amended_from | Link | FK -> Training Event | No |  |
| employee_emails | Small Text | Email | No |  |

### Table: Training Event Employee
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No |  |
| employee_name | Read Only |  | No |  |
| department | Link | FK -> Department | No |  |
| status | Select | Open
Invited
Completed
Feedback Submitted | No | Open |
| attendance | Select | Present
Absent | No |  |
| is_mandatory | Check |  | No | 1 |

### Table: Training Feedback
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Read Only |  | No |  |
| department | Link | FK -> Department | No |  |
| course | Data |  | No |  |
| training_event | Link | FK -> Training Event | Yes |  |
| event_name | Data |  | No |  |
| trainer_name | Data |  | No |  |
| feedback | Text |  | Yes |  |
| amended_from | Link | FK -> Training Feedback | No |  |

### Table: Training Program
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| training_program | Data |  | Yes |  |
| status | Select | Scheduled
Completed
Cancelled | No | Scheduled |
| company | Link | FK -> Company | Yes |  |
| trainer_name | Data |  | No |  |
| trainer_email | Data |  | No |  |
| supplier | Link | FK -> Supplier | No |  |
| contact_number | Data |  | No |  |
| description | Text Editor |  | Yes |  |
| amended_from | Link | FK -> Training Program | No |  |

### Table: Training Result
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| training_event | Link | FK -> Training Event | Yes |  |
| employees | Table | Child Table -> Training Result Employee | No |  |
| amended_from | Link | FK -> Training Result | No |  |
| employee_emails | Small Text | Email | No |  |

### Table: Training Result Employee
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No |  |
| employee_name | Read Only |  | No |  |
| department | Link | FK -> Department | No |  |
| hours | Float |  | No |  |
| grade | Data |  | No |  |
| comments | Text |  | No |  |

### Table: Travel Itinerary
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| travel_from | Data |  | No |  |
| travel_to | Data |  | No |  |
| mode_of_travel | Select |
Flight
Train
Taxi
Rented Car | No |  |
| meal_preference | Select |
Vegetarian
Non-Vegetarian
Gluten Free
Non Diary | No |  |
| travel_advance_required | Check |  | No | 0 |
| advance_amount | Data |  | No |  |
| departure_date | Datetime |  | No |  |
| arrival_date | Datetime |  | No |  |
| lodging_required | Check |  | No | 0 |
| preferred_area_for_lodging | Data |  | No |  |
| check_in_date | Date |  | No |  |
| check_out_date | Date |  | No |  |
| other_details | Small Text |  | No |  |

### Table: Travel Request
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| travel_type | Select |
Domestic
International | Yes |  |
| travel_funding | Select |
Require Full Funding
Fully Sponsored
Partially Sponsored, Require Partial Funding | No |  |
| travel_proof | Attach |  | No |  |
| purpose_of_travel | Link | FK -> Purpose of Travel | Yes |  |
| details_of_sponsor | Data |  | No |  |
| description | Small Text |  | No |  |
| employee | Link | FK -> Employee | Yes |  |
| employee_name | Data |  | No |  |
| cell_number | Data |  | No |  |
| prefered_email | Data |  | No |  |
| date_of_birth | Date |  | No |  |
| personal_id_type | Link | FK -> Identification Document Type | No |  |
| personal_id_number | Data |  | No |  |
| passport_number | Data |  | No |  |
| itinerary | Table | Child Table -> Travel Itinerary | No |  |
| cost_center | Link | FK -> Cost Center | No |  |
| costings | Table | Child Table -> Travel Request Costing | No |  |
| name_of_organizer | Data |  | No |  |
| address_of_organizer | Data |  | No |  |
| other_details | Text |  | No |  |
| amended_from | Link | FK -> Travel Request | No |  |
| company | Link | FK -> Company | No |  |

### Table: Travel Request Costing
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| expense_type | Link | FK -> Expense Claim Type | No |  |
| sponsored_amount | Currency | Company:company:default_currency | No |  |
| funded_amount | Currency | Company:company:default_currency | No |  |
| total_amount | Currency | Company:company:default_currency | No |  |
| comments | Small Text |  | No |  |

### Table: Upload Attendance
**Type**: Single DocType (One Row)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| att_fr_date | Date |  | Yes |  |
| att_to_date | Date |  | Yes |  |

### Table: Vehicle Log
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select | HR-VLOG-.YYYY.- | Yes |  |
| license_plate | Link | FK -> Vehicle | Yes |  |
| employee | Link | FK -> Employee | Yes |  |
| model | Read Only |  | No |  |
| make | Read Only |  | No |  |
| date | Date |  | Yes |  |
| odometer | Int |  | Yes |  |
| fuel_qty | Float |  | No |  |
| price | Currency |  | No |  |
| supplier | Link | FK -> Supplier | No |  |
| invoice | Data |  | No |  |
| service_detail | Table | Child Table -> Vehicle Service | No |  |
| amended_from | Link | FK -> Vehicle Log | No |  |
| last_odometer | Int |  | Yes |  |

### Table: Vehicle Service
**Type**: Child Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| service_item | Link | FK -> Vehicle Service Item | Yes |  |
| type | Select |
Inspection
Service
Change | Yes |  |
| frequency | Select |
Mileage
Monthly
Quarterly
Half Yearly
Yearly | Yes |  |
| expense_amount | Currency |  | Yes |  |

### Table: Vehicle Service Item
**Type**: Master/Transaction Table

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| service_item | Data |  | Yes |  |

---
*Generated automatically for module HR*
