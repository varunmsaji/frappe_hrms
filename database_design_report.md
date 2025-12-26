# Database Design Analysis

## Database Overview

- **Database System**: MariaDB / PostgreSQL (Frappe default)
- **Naming Convention**: Tables are prefixed with `tab` (e.g., `tabEmployee`).
- **Primary Key**: All tables have a primary key column named `name` (VARCHAR).
- **Standard Columns**: Most tables include standard Frappe columns: `creation`, `modified`, `modified_by`, `owner`, `docstatus`, `parent`, `parentfield`, `parenttype`, `idx`.

## Module: HR

### Table: Appointment Letter (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| applicant_name | Data |  | Yes | None |
| appointment_date | Date |  | Yes | None |
| appointment_letter_template | Link | FK -> Appointment Letter Template | Yes | None |
| introduction | Long Text |  | Yes | None |
| body_section | Section Break |  | No | None |
| column_break_3 | Column Break |  | No | None |
| job_applicant | Link | FK -> Job Applicant | Yes | None |
| company | Link | FK -> Company | Yes | None |
| closing_notes | Text |  | No | None |
| terms | Table | Child Table -> Appointment Letter content | Yes | None |


### Table: Appointment Letter Template (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| introduction | Long Text |  | Yes | None |
| closing_notes | Text |  | No | None |
| terms | Table | Child Table -> Appointment Letter content | Yes | None |
| template_name | Data |  | Yes | None |


### Table: Appointment Letter content (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | Yes | None |
| description | Long Text |  | Yes | None |


### Table: Appraisal (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select |  | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| column_break0 | Column Break |  | No | None |
| department | Link | FK -> Department | No | None |
| company | Link | FK -> Company | Yes | None |
| designation | Link | FK -> Designation | No | None |
| appraisal_cycle | Link | FK -> Appraisal Cycle | Yes | None |
| appraisal_kra | Table | Child Table -> Appraisal KRA | No | None |
| total_section | Section Break |  | No | None |
| total_score | Float |  | No | None |
| feedback_html | HTML |  | No | None |
| self_appraisal_tab | Tab Break |  | No | None |
| reflections_section | Section Break |  | No | None |
| self_score | Float |  | No | None |
| avg_feedback_score | Float |  | No | None |
| section_break_20 | Section Break |  | No | None |
| employee_image | Attach Image |  | No | None |
| feedback_tab | Tab Break |  | No | None |
| appraisal_template | Link | FK -> Appraisal Template | No | None |
| amended_from | Link | FK -> Appraisal | No | None |
| employee_details_tab | Tab Break |  | No | None |
| section_break_23 | Section Break |  | No | None |
| reflections | Text Editor |  | No | None |
| goals | Table | Child Table -> Appraisal Goal | No | None |
| remarks | Text |  | No | None |
| section_break_kras | Section Break |  | No | None |
| section_break_goals | Section Break |  | No | None |
| rate_goals_manually | Check |  | No | 0 |
| start_date | Date |  | No | None |
| end_date | Date |  | No | None |
| kra_tab | Tab Break |  | No | None |
| goal_score_percentage | Float |  | No | None |
| self_ratings | Table | Child Table -> Employee Feedback Rating | No | None |
| section_break_aeb0 | Section Break |  | No | None |
| final_score | Float |  | No | None |


### Table: Appraisal Cycle (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| start_date | Date |  | Yes | None |
| end_date | Date |  | Yes | None |
| section_break_4 | Section Break |  | No | None |
| description | Text Editor |  | No | None |
| column_break_3 | Column Break |  | No | None |
| applicable_for_tab | Tab Break |  | No | None |
| filters_section | Section Break |  | No | None |
| branch | Link | FK -> Branch | No | None |
| department | Link | FK -> Department | No | None |
| column_break_11 | Column Break |  | No | None |
| designation | Link | FK -> Designation | No | None |
| get_employees | Button |  | No | None |
| company | Link | FK -> Company | Yes | None |
| employees_section | Section Break |  | No | None |
| appraisees | Table | Child Table -> Appraisee | No | None |
| cycle_name | Data |  | Yes | None |
| overview_tab | Tab Break |  | No | None |
| settings_section | Section Break |  | No | None |
| kra_evaluation_method | Select |  | No | Automated Based on Goal Progress |
| status | Select |  | No | Not Started |
| final_score_formula | Code |  | No | None |
| calculate_final_score_based_on_formula | Check |  | No | 0 |
| column_break_vhzx | Column Break |  | No | None |
| section_break_zykh | Section Break |  | No | None |


### Table: Appraisal Goal (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| kra | Small Text |  | Yes | None |
| section_break_2 | Section Break |  | No | None |
| per_weightage | Float |  | Yes | None |
| column_break_4 | Column Break |  | No | None |
| score | Float |  | No | None |
| section_break_6 | Section Break |  | No | None |
| score_earned | Float |  | No | None |


### Table: Appraisal KRA (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| kra | Link | FK -> KRA | Yes | None |
| per_weightage | Percent |  | Yes | None |
| column_break_3 | Column Break |  | No | None |
| goal_completion | Percent |  | No | None |
| goal_score | Float |  | No | None |


### Table: Appraisal Template (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| description | Small Text |  | No | None |
| goals | Table | Child Table -> Appraisal Template Goal | Yes | None |
| section_break_5 | Section Break |  | No | None |
| section_break_7 | Section Break |  | No | None |
| rating_criteria | Table | Child Table -> Employee Feedback Rating | No | None |
| template_title | Data |  | Yes | None |


### Table: Appraisal Template Goal (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| per_weightage | Percent |  | Yes | None |
| key_result_area | Link | FK -> KRA | Yes | None |


### Table: Appraisee (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| column_break_3 | Column Break |  | No | None |
| department | Link | FK -> Department | No | None |
| designation | Data |  | No | None |
| branch | Link | FK -> Branch | No | None |
| appraisal_template | Link | FK -> Appraisal Template | No | None |


### Table: Attendance (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| attendance_details | Section Break |  | No | None |
| naming_series | Select |  | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| working_hours | Float |  | No | None |
| status | Select |  | Yes | Present |
| leave_type | Link | FK -> Leave Type | No | None |
| leave_application | Link | FK -> Leave Application | No | None |
| column_break0 | Column Break |  | No | None |
| attendance_date | Date |  | Yes | None |
| company | Link | FK -> Company | Yes | None |
| department | Link | FK -> Department | No | None |
| shift | Link | FK -> Shift Type | No | None |
| attendance_request | Link | FK -> Attendance Request | No | None |
| amended_from | Link | FK -> Attendance | No | None |
| late_entry | Check |  | No | 0 |
| early_exit | Check |  | No | 0 |
| details_section | Section Break |  | No | None |
| in_time | Datetime |  | No | None |
| out_time | Datetime |  | No | None |
| column_break_18 | Column Break |  | No | None |
| half_day_status | Select |  | No | None |
| modify_half_day_status | Check |  | No | 0 |
| overtime_section | Section Break |  | No | None |
| overtime_type | Link | FK -> Overtime Type | No | None |
| column_break_idku | Column Break |  | No | None |
| standard_working_hours | Float |  | No | None |
| actual_overtime_duration | Float |  | No | None |


### Table: Attendance Request (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| company | Link | FK -> Company | Yes | None |
| column_break_5 | Column Break |  | No | None |
| from_date | Date |  | Yes | None |
| to_date | Date |  | Yes | None |
| half_day | Check |  | No | 0 |
| half_day_date | Date |  | No | None |
| reason_section | Section Break |  | No | None |
| reason | Select |  | Yes | None |
| column_break_4 | Column Break |  | No | None |
| explanation | Small Text |  | No | None |
| amended_from | Link | FK -> Attendance Request | No | None |
| shift | Link | FK -> Shift Type | No | None |
| include_holidays | Check |  | No | 0 |


### Table: Compensatory Leave Request (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| column_break_2 | Column Break |  | No | None |
| leave_type | Link | FK -> Leave Type | No | None |
| leave_allocation | Link | FK -> Leave Allocation | No | None |
| worked_on | Section Break |  | No | None |
| work_from_date | Date |  | Yes | None |
| work_end_date | Date |  | Yes | None |
| half_day | Check |  | No | 0 |
| half_day_date | Date |  | No | None |
| column_break_4 | Column Break |  | No | None |
| reason | Small Text |  | Yes | None |
| amended_from | Link | FK -> Compensatory Leave Request | No | None |


### Table: Daily Work Summary (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| daily_work_summary_group | Link | FK -> Daily Work Summary Group | No | None |
| status | Select |  | No | Open |
| email_sent_to | Code |  | No | None |


### Table: Daily Work Summary Group (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| enabled | Check |  | No | 1 |
| select_users | Section Break |  | No | None |
| users | Table | Child Table -> Daily Work Summary Group User | Yes | None |
| send_emails_at | Select |  | No | None |
| holiday_list | Link | FK -> Holiday List | No | None |
| mail_details | Section Break |  | No | None |
| subject | Data |  | No | What did you work on today? |
| message | Text Editor |  | No | <p>Please share what did you do today. If you reply by midnight, your response will be recorded!</p> |


### Table: Daily Work Summary Group User (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| user | Link | FK -> User | No | None |
| email | Read Only |  | No | None |


### Table: Department Approver (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| approver | Link | FK -> User | Yes | None |


### Table: Designation Skill (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill | Link | FK -> Skill | No | None |


### Table: Earned Leave Schedule (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| allocation_date | Date |  | No | None |
| number_of_leaves | Float |  | No | None |
| is_allocated | Check |  | No | 0 |
| column_break_dmml | Column Break |  | No | None |
| column_break_pzdq | Column Break |  | No | None |
| failure_reason | Small Text |  | No | None |
| allocated_via | Select |  | No | None |
| section_break_amtg | Section Break |  | No | None |
| attempted | Check |  | No | 0 |
| failed | Check |  | No | 0 |


### Table: Employee Advance (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select |  | No | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Read Only |  | No | None |
| column_break_4 | Column Break |  | No | None |
| posting_date | Date |  | Yes | Today |
| department | Link | FK -> Department | No | None |
| section_break_8 | Section Break |  | No | None |
| purpose | Small Text |  | Yes | None |
| column_break_11 | Column Break |  | No | None |
| advance_amount | Currency |  | Yes | None |
| claimed_amount | Currency |  | No | None |
| section_break_7 | Section Break |  | No | None |
| status | Select |  | No | None |
| company | Link | FK -> Company | Yes | None |
| amended_from | Link | FK -> Employee Advance | No | None |
| column_break_18 | Column Break |  | No | None |
| advance_account | Link | FK -> Account | No | None |
| mode_of_payment | Link | FK -> Mode of Payment | No | None |
| return_amount | Currency |  | No | None |
| repay_unclaimed_amount_from_salary | Check |  | No | 0 |
| pending_amount | Currency |  | No | None |
| currency | Link | FK -> Currency | Yes | None |
| column_break_nhlv | Column Break |  | No | None |
| more_info_section | Section Break |  | No | None |
| column_break_kimx | Column Break |  | No | None |
| currency_section | Section Break |  | No | None |
| column_break_crso | Column Break |  | No | None |
| base_paid_amount | Currency |  | No | None |
| paid_amount | Currency |  | No | None |


### Table: Employee Attendance Tool (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| date | Date |  | No | Today |
| department | Link | FK -> Department | No | None |
| branch | Link | FK -> Branch | No | None |
| company | Link | FK -> Company | No | None |
| marked_attendance_section | Section Break |  | No | None |
| marked_attendance_html | HTML |  | No | None |
| status | Select |  | No | None |
| section_break_ackd | Section Break |  | No | None |
| column_break_bhny | Column Break |  | No | None |
| late_entry | Check |  | No | 0 |
| early_exit | Check |  | No | 0 |
| shift | Link | FK -> Shift Type | No | None |
| employment_type | Link | FK -> Employment Type | No | None |
| designation | Link | FK -> Designation | No | None |
| employee_grade | Link | FK -> Employee Grade | No | None |
| unmarked_employees_html | HTML |  | No | None |
| half_marked_employees_html | HTML |  | No | None |
| half_day_status | Select |  | No | None |
| column_break_gmhs | Column Break |  | No | None |
| get_employees | Button |  | No | None |
| select_employees_section | Section Break |  | No | None |
| unmarked_employee_header | HTML |  | No | None |
| half_day_marked_employee_header | HTML |  | No | None |
| horizontal_break | HTML |  | No | None |
| filter_by_shift | Check |  | No | 0 |


### Table: Employee Boarding Activity (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| activity_name | Data |  | Yes | None |
| user | Link | FK -> User | No | None |
| role | Link | FK -> Role | No | None |
| column_break_3 | Column Break |  | No | None |
| task | Link | FK -> Task | No | None |
| task_weight | Float |  | No | None |
| required_for_employee_creation | Check |  | No | 0 |
| section_break_6 | Section Break |  | No | None |
| description | Text Editor |  | No | None |
| duration | Int |  | No | None |
| begin_on | Int |  | No | None |


### Table: Employee Checkin (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| log_type | Select |  | No | None |
| shift | Link | FK -> Shift Type | No | None |
| column_break_4 | Column Break |  | No | None |
| time | Datetime |  | Yes | Now |
| device_id | Data |  | No | None |
| skip_auto_attendance | Check |  | No | 0 |
| attendance | Link | FK -> Attendance | No | None |
| shift_start | Datetime |  | No | None |
| shift_end | Datetime |  | No | None |
| shift_actual_start | Datetime |  | No | None |
| shift_actual_end | Datetime |  | No | None |
| location_section | Section Break |  | No | None |
| geolocation | Geolocation |  | No | None |
| shift_timings_section | Section Break |  | No | None |
| column_break_vyyt | Column Break |  | No | None |
| latitude | Float |  | No | None |
| longitude | Float |  | No | None |
| column_break_yqpi | Column Break |  | No | None |
| section_break_ksbo | Section Break |  | No | None |
| fetch_geolocation | Button |  | No | None |
| offshift | Check |  | No | 0 |
| overtime_type | Link | FK -> Overtime Type | No | None |


### Table: Employee Feedback Criteria (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| criteria | Data |  | Yes | None |


### Table: Employee Feedback Rating (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| rating | Rating |  | No | None |
| criteria | Link | FK -> Employee Feedback Criteria | Yes | None |
| per_weightage | Percent |  | Yes | None |


### Table: Employee Grade (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| default_salary_structure | Link | FK -> Salary Structure | No | None |
| default_base_pay | Currency |  | No | None |
| currency | Link | FK -> Currency | No | None |


### Table: Employee Grievance (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| grievance_type | Link | FK -> Grievance Type | Yes | None |
| column_break_3 | Column Break |  | No | None |
| date | Date |  | Yes | None |
| status | Select |  | Yes | Open |
| description | Text |  | Yes | None |
| cause_of_grievance | Text |  | No | None |
| resolution_details_section | Section Break |  | No | None |
| resolved_by | Link | FK -> User | No | None |
| employee_responsible | Link | FK -> Employee | No | None |
| resolution_detail | Small Text |  | No | None |
| column_break_16 | Column Break |  | No | None |
| resolution_date | Date |  | No | None |
| grievance_against | Dynamic Link | Polymorphic FK (depends on grievance_against_party) | Yes | None |
| raised_by | Link | FK -> Employee | Yes | None |
| amended_from | Link | FK -> Employee Grievance | No | None |
| designation | Link | FK -> Designation | No | None |
| reports_to | Link | FK -> Employee | No | None |
| grievance_details_section | Section Break |  | No | None |
| column_break_11 | Column Break |  | No | None |
| section_break_14 | Section Break |  | No | None |
| grievance_against_party | Link | FK -> DocType | Yes | None |
| associated_document_type | Link | FK -> DocType | No | None |
| associated_document | Dynamic Link | Polymorphic FK (depends on associated_document_type) | No | None |
| investigation_details_section | Section Break |  | No | None |
| employee_name | Data |  | No | None |
| subject | Data |  | Yes | None |


### Table: Employee Health Insurance (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| health_insurance_name | Data |  | Yes | None |


### Table: Employee Onboarding (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| job_applicant | Link | FK -> Job Applicant | Yes | None |
| job_offer | Link | FK -> Job Offer | Yes | None |
| employee_name | Data |  | Yes | None |
| employee | Link | FK -> Employee | No | None |
| date_of_joining | Date |  | Yes | None |
| boarding_status | Select |  | No | Pending |
| notify_users_by_email | Check |  | No | 0 |
| column_break_7 | Column Break |  | No | None |
| employee_onboarding_template | Link | FK -> Employee Onboarding Template | No | None |
| company | Link | FK -> Company | Yes | None |
| department | Link | FK -> Department | No | None |
| designation | Link | FK -> Designation | No | None |
| employee_grade | Link | FK -> Employee Grade | No | None |
| project | Link | FK -> Project | No | None |
| table_for_activity | Section Break |  | No | None |
| activities | Table | Child Table -> Employee Boarding Activity | No | None |
| amended_from | Link | FK -> Employee Onboarding | No | None |
| details_section | Section Break |  | No | None |
| column_break_13 | Column Break |  | No | None |
| boarding_begins_on | Date |  | Yes | None |
| holiday_list | Link | FK -> Holiday List | No | None |


### Table: Employee Onboarding Template (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | Yes | None |
| company | Link | FK -> Company | No | None |
| department | Link | FK -> Department | No | None |
| column_break_7 | Column Break |  | No | None |
| designation | Link | FK -> Designation | No | None |
| employee_grade | Link | FK -> Employee Grade | No | None |
| section_break_7 | Section Break |  | No | None |
| activities | Table | Child Table -> Employee Boarding Activity | No | None |


### Table: Employee Performance Feedback (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee_name | Data |  | No | None |
| section_break_3 | Section Break |  | No | None |
| total_score | Float |  | No | None |
| feedback_tab | Tab Break |  | No | None |
| column_break_3 | Column Break |  | No | None |
| feedback | Text Editor |  | Yes | None |
| added_on | Datetime |  | Yes | Now |
| employee | Link | FK -> Employee | Yes | None |
| appraisal | Link | FK -> Appraisal | Yes | None |
| reviewer_designation | Link | FK -> Designation | No | None |
| reviewer | Link | FK -> Employee | Yes | None |
| reviewer_name | Data |  | No | None |
| employee_details_tab | Tab Break |  | No | None |
| department | Link | FK -> Department | No | None |
| designation | Link | FK -> Designation | No | None |
| column_break_f0bz | Column Break |  | No | None |
| appraisal_cycle | Link | FK -> Appraisal Cycle | No | None |
| feedback_ratings | Table | Child Table -> Employee Feedback Rating | No | None |
| user | Link | FK -> User | No | None |
| amended_from | Link | FK -> Employee Performance Feedback | No | None |
| company | Link | FK -> Company | Yes | None |


### Table: Employee Promotion (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| column_break_3 | Column Break |  | No | None |
| promotion_date | Date |  | Yes | None |
| company | Link | FK -> Company | No | None |
| details_section | Section Break |  | No | None |
| promotion_details | Table | Child Table -> Employee Property History | No | None |
| amended_from | Link | FK -> Employee Promotion | No | None |
| salary_details_section | Section Break |  | No | None |
| column_break_12 | Column Break |  | No | None |
| salary_currency | Link | FK -> Currency | No | None |
| current_ctc | Currency |  | No | None |
| revised_ctc | Currency |  | No | None |


### Table: Employee Property History (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| property | Data |  | No | None |
| current | Data |  | No | None |
| new | Data |  | No | None |
| fieldname | Data |  | No | None |


### Table: Employee Referral (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| first_name | Data |  | Yes | None |
| last_name | Data |  | Yes | None |
| full_name | Data |  | No | None |
| contact_no | Data |  | No | None |
| current_employer | Data |  | No | None |
| column_break_6 | Column Break |  | No | None |
| date | Date |  | Yes | None |
| status | Select |  | Yes | None |
| current_job_title | Data |  | No | None |
| resume | Attach |  | No | None |
| referrer_details_section | Section Break |  | No | None |
| department | Link | FK -> Department | No | None |
| additional_information_section | Section Break |  | No | None |
| work_references | Text Editor |  | No | None |
| amended_from | Link | FK -> Employee Referral | No | None |
| column_break_14 | Column Break |  | No | None |
| for_designation | Link | FK -> Designation | Yes | None |
| email | Data |  | Yes | None |
| is_applicable_for_referral_bonus | Check |  | No | 1 |
| qualification_reason | Text Editor |  | No | None |
| referrer | Link | FK -> Employee | Yes | None |
| referrer_name | Data |  | No | None |
| resume_link | Data |  | No | None |
| referral_payment_status | Select |  | No | None |
| referral_details_section | Section Break |  | No | None |
| column_break_12 | Column Break |  | No | None |


### Table: Employee Separation (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| resignation_letter_date | Date |  | No | None |
| boarding_status | Select |  | No | Pending |
| notify_users_by_email | Check |  | No | 0 |
| column_break_7 | Column Break |  | No | None |
| employee_separation_template | Link | FK -> Employee Separation Template | No | None |
| company | Link | FK -> Company | Yes | None |
| project | Link | FK -> Project | No | None |
| department | Link | FK -> Department | No | None |
| designation | Link | FK -> Designation | No | None |
| employee_grade | Link | FK -> Employee Grade | No | None |
| table_for_activity | Section Break |  | No | None |
| activities | Table | Child Table -> Employee Boarding Activity | No | None |
| section_break_14 | Section Break |  | No | None |
| exit_interview | Text Editor |  | No | None |
| amended_from | Link | FK -> Employee Separation | No | None |
| boarding_begins_on | Date |  | Yes | None |


### Table: Employee Separation Template (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | Yes | None |
| company | Link | FK -> Company | No | None |
| department | Link | FK -> Department | No | None |
| column_break_7 | Column Break |  | No | None |
| designation | Link | FK -> Designation | No | None |
| employee_grade | Link | FK -> Employee Grade | No | None |
| section_break_7 | Section Break |  | No | None |
| activities | Table | Child Table -> Employee Boarding Activity | No | None |


### Table: Employee Skill (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill | Link | FK -> Skill | Yes | None |
| proficiency | Rating |  | Yes | None |
| evaluation_date | Date |  | No | Today |


### Table: Employee Skill Map (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No | None |
| employee_name | Read Only |  | No | None |
| designation | Read Only |  | No | None |
| skills_section | Section Break |  | No | None |
| employee_skills | Table | Child Table -> Employee Skill | No | None |
| trainings_section | Section Break |  | No | None |
| trainings | Table | Child Table -> Employee Training | No | None |
| column_break_3 | Column Break |  | No | None |


### Table: Employee Training (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| training | Link | FK -> Training Event | No | None |
| training_date | Date |  | No | None |


### Table: Employee Transfer (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| transfer_date | Date |  | Yes | None |
| column_break_3 | Column Break |  | No | None |
| company | Link | FK -> Company | No | None |
| new_company | Link | FK -> Company | No | None |
| department | Link | FK -> Department | No | None |
| details_section | Section Break |  | No | None |
| transfer_details | Table | Child Table -> Employee Property History | Yes | None |
| reallocate_leaves | Check |  | No | 0 |
| create_new_employee_id | Check |  | No | 0 |
| new_employee_id | Link | FK -> Employee | No | None |
| amended_from | Link | FK -> Employee Transfer | No | None |


### Table: Employment Type (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee_type_name | Data |  | Yes | None |


### Table: Exit Interview (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| relieving_date | Date |  | No | None |
| column_break_5 | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| date | Date |  | No | None |
| exit_questionnaire_section | Section Break |  | No | None |
| ref_doctype | Link | FK -> DocType | No | None |
| reference_document_name | Dynamic Link | Polymorphic FK (depends on ref_doctype) | No | None |
| interview_summary_section | Section Break |  | No | None |
| column_break_10 | Column Break |  | No | None |
| interviewers | Table MultiSelect |  | No | None |
| date_of_joining | Date |  | No | None |
| reports_to | Link | FK -> Employee | No | None |
| employee_details_section | Section Break |  | No | None |
| designation | Link | FK -> Designation | No | None |
| column_break_9 | Column Break |  | No | None |
| naming_series | Select |  | No | None |
| questionnaire_email_sent | Check |  | No | 0 |
| email | Data |  | No | None |
| status | Select |  | Yes | None |
| employee_status_section | Section Break |  | No | None |
| employee_status | Select |  | No | None |
| amended_from | Link | FK -> Exit Interview | No | None |
| interview_summary | Text Editor |  | No | None |


### Table: Expected Skill Set (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill | Link | FK -> Skill | Yes | None |
| description | Small Text |  | No | None |


### Table: Expense Claim (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select |  | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| column_break_5 | Column Break |  | No | None |
| expense_approver | Link | FK -> User | No | None |
| approval_status | Select |  | No | Draft |
| total_claimed_amount | Currency |  | No | None |
| total_sanctioned_amount | Currency |  | No | None |
| is_paid | Check |  | No | 0 |
| expense_details | Section Break |  | No | None |
| expenses | Table | Child Table -> Expense Claim Detail | Yes | None |
| posting_date | Date |  | Yes | Today |
| vehicle_log | Link | FK -> Vehicle Log | No | None |
| project | Link | FK -> Project | No | None |
| task | Link | FK -> Task | No | None |
| total_amount_reimbursed | Currency |  | No | None |
| remark | Small Text |  | No | None |
| accounting_details | Section Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| mode_of_payment | Link | FK -> Mode of Payment | No | None |
| clearance_date | Date |  | No | None |
| column_break_24 | Column Break |  | No | None |
| payable_account | Link | FK -> Account | No | None |
| cost_center | Link | FK -> Cost Center | No | None |
| more_details | Section Break |  | No | None |
| status | Select |  | No | Draft |
| amended_from | Link | FK -> Expense Claim | No | None |
| advance_payments_sb | Section Break |  | No | None |
| advances | Table | Child Table -> Expense Claim Advance | No | None |
| total_advance_amount | Currency |  | No | None |
| accounting_dimensions_section | Section Break |  | No | None |
| dimension_col_break | Column Break |  | No | None |
| taxes | Table | Child Table -> Expense Taxes and Charges | No | None |
| transactions_section | Section Break |  | No | None |
| grand_total | Currency |  | No | None |
| total_taxes_and_charges | Currency |  | No | None |
| delivery_trip | Link | FK -> Delivery Trip | No | None |
| column_break_xdzn | Column Break |  | No | None |
| accounting_details_tab | Tab Break |  | No | None |
| more_info_tab | Tab Break |  | No | None |
| dashboard_tab | Tab Break |  | No | None |
| expenses_and_advances_tab | Tab Break |  | No | None |
| taxes_and_charges_sb | Section Break |  | No | None |
| currency_section | Section Break |  | No | None |
| currency | Link | FK -> Currency | Yes | None |
| column_break_imlz | Column Break |  | No | None |
| exchange_rate | Float |  | Yes | None |
| base_total_sanctioned_amount | Currency |  | No | None |
| base_grand_total | Currency |  | No | None |
| column_break_nexp | Column Break |  | No | None |
| base_total_advance_amount | Currency |  | No | None |
| base_total_taxes_and_charges | Currency |  | No | None |
| base_total_claimed_amount | Currency |  | No | None |
| column_break_quih | Column Break |  | No | None |
| bank_or_cash_account | Link | FK -> Account | No | None |
| gain_loss_section | Section Break |  | No | None |
| gain_loss_account | Link | FK -> Account | No | None |
| total_exchange_gain_loss | Currency |  | No | None |


### Table: Expense Claim Account (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | No | None |
| default_account | Link | FK -> Account | Yes | None |


### Table: Expense Claim Advance (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee_advance | Link | FK -> Employee Advance | Yes | None |
| posting_date | Date |  | No | None |
| advance_paid | Currency |  | No | None |
| unclaimed_amount | Currency |  | Yes | None |
| allocated_amount | Currency |  | No | None |
| advance_account | Link | FK -> Account | No | None |
| column_break_4 | Column Break |  | No | None |
| return_amount | Currency |  | No | None |
| base_advance_paid | Currency |  | No | None |
| base_unclaimed_amount | Currency |  | No | None |
| base_allocated_amount | Currency |  | No | None |
| exchange_rate | Float |  | No | None |
| exchange_gain_loss | Currency |  | No | None |
| payment_entry | Link | FK -> Payment Entry | No | None |
| payment_entry_reference | Data |  | No | None |


### Table: Expense Claim Detail (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| expense_date | Date |  | No | Today |
| column_break_2 | Column Break |  | No | None |
| expense_type | Link | FK -> Expense Claim Type | Yes | None |
| default_account | Link | FK -> Account | No | None |
| description | Text Editor |  | No | None |
| amount | Currency |  | Yes | None |
| column_break_8 | Column Break |  | No | None |
| sanctioned_amount | Currency |  | No | None |
| cost_center | Link | FK -> Cost Center | No | None |
| accounting_dimensions_section | Section Break |  | No | None |
| dimension_col_break | Column Break |  | No | None |
| project | Link | FK -> Project | No | None |
| description_sb | Section Break |  | No | None |
| amounts_sb | Section Break |  | No | None |
| base_amount | Currency |  | No | None |
| base_sanctioned_amount | Currency |  | No | None |


### Table: Expense Claim Type (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| expense_type | Data |  | Yes | None |
| description | Small Text |  | No | None |
| accounts | Table | Child Table -> Expense Claim Account | No | None |
| deferred_expense_account | Check |  | No | 0 |


### Table: Expense Taxes and Charges (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| col_break1 | Column Break |  | No | None |
| account_head | Link | FK -> Account | Yes | None |
| cost_center | Link | FK -> Cost Center | No | :Company |
| description | Small Text |  | Yes | None |
| rate | Float |  | No | None |
| tax_amount | Currency |  | No | None |
| total | Currency |  | No | None |
| column_break_8 | Column Break |  | No | None |
| accounting_dimensions_section | Section Break |  | No | None |
| dimension_col_break | Column Break |  | No | None |
| project | Link | FK -> Project | No | None |
| description_sb | Section Break |  | No | None |
| base_total | Currency |  | No | None |
| base_tax_amount | Currency |  | No | None |


### Table: Full and Final Asset (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| reference | Link | FK -> Asset Movement | Yes | None |
| status | Select |  | Yes | None |
| description | Small Text |  | No | None |
| asset_name | Data |  | No | None |
| date | Datetime |  | No | None |
| column_break_xezj | Column Break |  | No | None |
| action | Select |  | Yes | Return |
| section_break_hudu | Section Break |  | No | None |
| cost | Currency |  | No | None |
| account | Link | FK -> Account | No | None |
| actual_cost | Currency |  | No | None |


### Table: Full and Final Outstanding Statement (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| column_break_4 | Column Break |  | No | None |
| status | Select |  | No | Unsettled |
| remark | Small Text |  | No | None |
| reference_document | Dynamic Link | Polymorphic FK (depends on reference_document_type) | No | None |
| component | Data |  | Yes | None |
| account | Link | FK -> Account | No | None |
| amount | Currency |  | No | None |
| reference_document_type | Link | FK -> DocType | No | None |
| paid_via_salary_slip | Check |  | No | 0 |


### Table: Full and Final Statement (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| designation | Link | FK -> Designation | No | None |
| column_break_4 | Column Break |  | No | None |
| status | Select |  | No | Unpaid |
| department | Link | FK -> Department | No | None |
| amended_from | Link | FK -> Full and Final Statement | No | None |
| section_break_8 | Section Break |  | No | None |
| section_break_10 | Section Break |  | No | None |
| assets_allocated | Table | Child Table -> Full and Final Asset | No | None |
| relieving_date | Date |  | No | None |
| date_of_joining | Date |  | No | None |
| section_break_15 | Section Break |  | No | None |
| company | Link | FK -> Company | No | None |
| column_break_12 | Column Break |  | No | None |
| payables | Table | Child Table -> Full and Final Outstanding Statement | No | None |
| receivables | Table | Child Table -> Full and Final Outstanding Statement | No | None |
| employee_details_section | Section Break |  | No | None |
| transaction_date | Date |  | Yes | None |
| totals_section | Section Break |  | No | None |
| total_payable_amount | Currency |  | No | None |
| column_break_21 | Column Break |  | No | None |
| total_receivable_amount | Currency |  | No | None |
| total_asset_recovery_cost | Currency |  | No | None |


### Table: Goal (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| column_break_4 | Column Break |  | No | None |
| start_date | Date |  | Yes | None |
| progress | Percent |  | No | None |
| status | Select |  | No | Pending |
| section_break_12 | Section Break |  | No | None |
| description | Text Editor |  | No | None |
| lft | Int |  | No | None |
| rgt | Int |  | No | None |
| is_group | Check |  | No | 0 |
| old_parent | Link | FK -> Goal | No | None |
| parent_goal | Link | FK -> Goal | No | None |
| kra | Link | FK -> KRA | No | None |
| appraisal_cycle | Link | FK -> Appraisal Cycle | No | None |
| employee_name | Data |  | No | None |
| user | Data |  | No | None |
| end_date | Date |  | No | None |
| column_break_tyox | Column Break |  | No | None |
| section_break_nf0j | Section Break |  | No | None |
| goal_name | Data |  | Yes | None |
| section_break_cycle | Section Break |  | No | None |
| column_break_ahxr | Column Break |  | No | None |
| company | Link | FK -> Company | No | None |


### Table: Grievance Type (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| section_break_5 | Section Break |  | No | None |
| description | Text |  | No | None |


### Table: HR Settings (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee_settings | Section Break |  | No | None |
| retirement_age | Data |  | No | None |
| emp_created_by | Select |  | No | Naming Series |
| column_break_4 | Column Break |  | No | None |
| expense_approver_mandatory_in_expense_claim | Check |  | No | 1 |
| leave_approver_mandatory_in_leave_application | Check |  | No | 1 |
| show_leaves_of_all_department_members_in_calendar | Check |  | No | 0 |
| auto_leave_encashment | Check |  | No | 0 |
| role_allowed_to_create_backdated_leave_application | Link | FK -> Role | No | None |
| send_leave_notification | Check |  | No | 1 |
| leave_approval_notification_template | Link | FK -> Email Template | No | None |
| leave_status_notification_template | Link | FK -> Email Template | No | None |
| standard_working_hours | Float |  | No | None |
| leave_and_expense_claim_settings | Section Break |  | No | None |
| remind_before | Time |  | No | 00:15:00 |
| reminders_section | Section Break |  | No | None |
| send_holiday_reminders | Check |  | No | 1 |
| send_work_anniversary_reminders | Check |  | No | 1 |
| frequency | Select |  | No | Weekly |
| send_birthday_reminders | Check |  | No | 1 |
| column_break_9 | Column Break |  | No | None |
| column_break_11 | Column Break |  | No | None |
| send_interview_reminder | Check |  | No | 0 |
| send_interview_feedback_reminder | Check |  | No | 0 |
| column_break_29 | Column Break |  | No | None |
| feedback_reminder_notification_template | Link | FK -> Email Template | No | None |
| interview_reminder_template | Link | FK -> Email Template | No | None |
| restrict_backdated_leave_application | Check |  | No | 0 |
| hiring_settings_section | Section Break |  | No | None |
| check_vacancies | Check |  | No | 0 |
| employee_exit_section | Section Break |  | No | None |
| exit_questionnaire_web_form | Link | FK -> Web Form | No | None |
| exit_questionnaire_notification_template | Link | FK -> Email Template | No | None |
| column_break_34 | Column Break |  | No | None |
| sender | Link | FK -> Email Account | No | None |
| sender_email | Data |  | No | None |
| column_break_hyec | Column Break |  | No | None |
| hiring_sender | Link | FK -> Email Account | No | None |
| hiring_sender_email | Data |  | No | None |
| allow_multiple_shift_assignments | Check |  | No | 0 |
| shift_settings_section | Section Break |  | No | None |
| allow_employee_checkin_from_mobile_app | Check |  | No | 1 |
| allow_geolocation_tracking | Check |  | No | 0 |
| attendance_settings_section | Section Break |  | No | None |
| unlink_payment_section | Section Break |  | No | None |
| unlink_payment_on_cancellation_of_employee_advance | Check |  | No | 0 |
| prevent_self_leave_approval | Check |  | No | 0 |
| prevent_self_expense_approval | Check |  | No | 0 |


### Table: Identification Document Type (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| identification_document_type | Data |  | No | None |


### Table: Interest (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| interest | Data |  | Yes | None |


### Table: Interview (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| job_applicant | Link | FK -> Job Applicant | Yes | None |
| job_opening | Link | FK -> Job Opening | No | None |
| interview_round | Link | FK -> Interview Round | Yes | None |
| status | Select |  | Yes | Pending |
| ratings_section | Section Break |  | No | None |
| average_rating | Rating |  | No | None |
| interview_summary | Text |  | No | None |
| column_break_4 | Column Break |  | No | None |
| resume_link | Data |  | No | None |
| interview_details_section | Section Break |  | No | None |
| expected_average_rating | Rating |  | No | None |
| section_break_13 | Section Break |  | No | None |
| column_break_12 | Column Break |  | No | None |
| designation | Link | FK -> Designation | No | None |
| amended_from | Link | FK -> Interview | No | None |
| scheduled_on | Date |  | Yes | None |
| reminded | Check |  | No | 0 |
| from_time | Time |  | Yes | None |
| to_time | Time |  | Yes | None |
| feedback_tab | Tab Break |  | No | None |
| feedback_html | HTML |  | No | None |
| section_break_hqvh | Section Break |  | No | None |
| interview_details | Table | Child Table -> Interview Detail | No | None |


### Table: Interview Detail (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| interviewer | Link | FK -> User | No | None |


### Table: Interview Feedback (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| interview | Link | FK -> Interview | Yes | None |
| interview_round | Link | FK -> Interview Round | Yes | None |
| interviewer | Link | FK -> User | Yes | None |
| section_break_4 | Section Break |  | No | None |
| skill_assessment | Table | Child Table -> Skill Assessment | Yes | None |
| average_rating | Rating |  | No | None |
| section_break_7 | Section Break |  | No | None |
| column_break_3 | Column Break |  | No | None |
| amended_from | Link | FK -> Interview Feedback | No | None |
| feedback | Text |  | No | None |
| result | Select |  | Yes | None |
| details_section | Section Break |  | No | None |
| job_applicant | Link | FK -> Job Applicant | No | None |


### Table: Interview Round (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| round_name | Data |  | Yes | None |
| designation | Link | FK -> Designation | No | None |
| expected_skills_section | Section Break |  | No | None |
| expected_skill_set | Table | Child Table -> Expected Skill Set | Yes | None |
| expected_average_rating | Rating |  | No | None |
| column_break_3 | Column Break |  | No | None |
| interview_type | Link | FK -> Interview Type | No | None |
| interviewers | Table MultiSelect |  | No | None |


### Table: Interview Type (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| description | Text |  | No | None |


### Table: Interviewer (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| user | Link | FK -> User | No | None |


### Table: Job Applicant (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| applicant_name | Data |  | Yes | None |
| email_id | Data |  | Yes | None |
| status | Select |  | Yes | None |
| column_break_3 | Column Break |  | No | None |
| job_title | Link | FK -> Job Opening | No | None |
| source | Link | FK -> Job Applicant Source | No | None |
| source_name | Link | FK -> Employee | No | None |
| section_break_6 | Section Break |  | No | None |
| cover_letter | Text |  | No | None |
| resume_attachment | Attach |  | No | None |
| notes | Data |  | No | None |
| phone_number | Data |  | No | None |
| country | Link | FK -> Country | No | None |
| resume_link | Data |  | No | None |
| applicant_rating | Rating |  | No | None |
| section_break_16 | Section Break |  | No | None |
| lower_range | Currency |  | No | None |
| upper_range | Currency |  | No | None |
| column_break_18 | Column Break |  | No | None |
| currency | Link | FK -> Currency | No | None |
| employee_referral | Link | FK -> Employee Referral | No | None |
| details_section | Section Break |  | No | None |
| source_and_rating_section | Section Break |  | No | None |
| column_break_13 | Column Break |  | No | None |
| designation | Link | FK -> Designation | No | None |


### Table: Job Applicant Source (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| source_name | Data |  | Yes | None |
| details | Text Editor |  | No | None |


### Table: Job Offer (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| job_applicant | Link | FK -> Job Applicant | Yes | None |
| applicant_name | Data |  | Yes | None |
| applicant_email | Data |  | No | None |
| column_break_3 | Column Break |  | No | None |
| status | Select |  | No | None |
| offer_date | Date |  | Yes | None |
| designation | Link | FK -> Designation | Yes | None |
| company | Link | FK -> Company | Yes | None |
| section_break_4 | Section Break |  | No | None |
| offer_terms | Table | Child Table -> Job Offer Term | No | None |
| section_break_14 | Section Break |  | No | None |
| select_terms | Link | FK -> Terms and Conditions | No | None |
| terms | Text Editor |  | No | None |
| printing_details | Section Break |  | No | None |
| letter_head | Link | FK -> Letter Head | No | None |
| column_break_16 | Column Break |  | No | None |
| select_print_heading | Link | FK -> Print Heading | No | None |
| amended_from | Link | FK -> Job Offer | No | None |
| job_offer_term_template | Link | FK -> Job Offer Term Template | No | None |


### Table: Job Offer Term (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| offer_term | Link | FK -> Offer Term | Yes | None |
| column_break_2 | Column Break |  | No | None |
| value | Small Text |  | Yes | None |


### Table: Job Offer Term Template (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | No | None |
| offer_terms | Table | Child Table -> Job Offer Term | No | None |


### Table: Job Opening (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| job_title | Data |  | Yes | None |
| company | Link | FK -> Company | Yes | None |
| status | Select |  | No | None |
| column_break_5 | Column Break |  | No | None |
| designation | Link | FK -> Designation | Yes | None |
| department | Link | FK -> Department | No | None |
| staffing_plan | Link | FK -> Staffing Plan | No | None |
| planned_vacancies | Int |  | No | None |
| section_break_6 | Section Break |  | No | None |
| publish | Check |  | No | 0 |
| route | Data |  | No | None |
| description | Text Editor |  | No | None |
| column_break_12 | Column Break |  | No | None |
| section_break_14 | Section Break |  | No | None |
| section_break_16 | Section Break |  | No | None |
| currency | Link | FK -> Currency | No | None |
| lower_range | Currency |  | No | None |
| upper_range | Currency |  | No | None |
| column_break_20 | Column Break |  | No | None |
| job_application_route | Data |  | No | None |
| publish_salary_range | Check |  | No | 0 |
| references_section | Section Break |  | No | None |
| job_requisition | Link | FK -> Job Requisition | No | None |
| vacancies | Int |  | No | None |
| posted_on | Datetime |  | No | Now |
| closes_on | Date |  | No | None |
| employment_type | Link | FK -> Employment Type | No | None |
| location | Link | FK -> Branch | No | None |
| section_break_nngy | Section Break |  | No | None |
| column_break_dxpv | Column Break |  | No | None |
| job_details_section | Section Break |  | No | None |
| closed_on | Date |  | No | None |
| salary_per | Select |  | No | Month |
| publish_applications_received | Check |  | No | 1 |
| job_opening_template | Link | FK -> Job Opening Template | No | None |


### Table: Job Opening Template (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| department | Link | FK -> Department | No | None |
| employment_type | Link | FK -> Employment Type | No | None |
| location | Link | FK -> Branch | No | None |
| template_title | Data |  | Yes | None |
| column_break_wkcr | Column Break |  | No | None |
| section_break_dwfh | Section Break |  | No | None |
| description | Text Editor |  | No | None |


### Table: Job Requisition (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| designation | Link | FK -> Designation | Yes | None |
| no_of_positions | Int |  | Yes | None |
| expected_compensation | Currency |  | Yes | None |
| column_break_4 | Column Break |  | No | None |
| status | Select |  | Yes | None |
| company | Link | FK -> Company | Yes | None |
| requested_by | Link | FK -> Employee | Yes | None |
| requested_by_name | Data |  | No | None |
| section_break_7 | Section Break |  | No | None |
| requested_by_dept | Link | FK -> Department | No | None |
| requested_by_designation | Link | FK -> Designation | No | None |
| column_break_10 | Column Break |  | No | None |
| timelines_tab | Section Break |  | No | None |
| posting_date | Date |  | Yes | Today |
| column_break_15 | Column Break |  | No | None |
| expected_by | Date |  | No | None |
| completed_on | Date |  | No | None |
| job_description_tab | Tab Break |  | No | None |
| description | Text Editor |  | Yes | None |
| naming_series | Select |  | No | None |
| reason_for_requesting | Text |  | No | None |
| department | Link | FK -> Department | No | None |
| time_to_fill | Duration |  | No | None |
| connections_tab | Tab Break |  | No | None |
| column_break_qkna | Column Break |  | No | None |


### Table: KRA (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| title | Data |  | Yes | None |
| description | Small Text |  | No | None |


### Table: Leave Adjustment (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| section_break_wjxt | Section Break |  | No | None |
| amended_from | Link | FK -> Leave Adjustment | No | None |
| employee | Link | FK -> Employee | Yes | None |
| column_break_juxz | Column Break |  | No | None |
| employee_name | Data |  | No | None |
| leave_type | Link | FK -> Leave Type | Yes | None |
| leave_allocation | Link | FK -> Leave Allocation | Yes | None |
| from_date | Date |  | No | None |
| naming_series | Select |  | Yes | None |
| to_date | Date |  | No | None |
| allocated_leaves | Float |  | No | None |
| posting_date | Date |  | Yes | Today |
| section_break_etvg | Section Break |  | No | None |
| leaves_to_adjust | Float |  | Yes | None |
| adjustment_type | Select |  | Yes | None |
| leaves_after_adjustment | Float |  | No | None |
| column_break_ymxu | Column Break |  | No | None |
| section_break_ukzy | Section Break |  | No | None |
| reason_for_adjustment | Small Text |  | No | None |


### Table: Leave Allocation (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select |  | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| column_break1 | Column Break |  | No | None |
| leave_type | Link | FK -> Leave Type | Yes | None |
| from_date | Date |  | Yes | None |
| to_date | Date |  | Yes | None |
| section_break_6 | Section Break |  | No | None |
| new_leaves_allocated | Float |  | No | None |
| carry_forward | Check |  | No | 0 |
| unused_leaves | Float |  | No | None |
| total_leaves_allocated | Float |  | Yes | None |
| total_leaves_encashed | Float |  | No | None |
| column_break_10 | Column Break |  | No | None |
| compensatory_request | Link | FK -> Compensatory Leave Request | No | None |
| leave_period | Link | FK -> Leave Period | No | None |
| leave_policy | Link | FK -> Leave Policy | No | None |
| expired | Check |  | No | 0 |
| amended_from | Link | FK -> Leave Allocation | No | None |
| notes | Section Break |  | No | None |
| description | Small Text |  | No | None |
| carry_forwarded_leaves_count | Float |  | No | None |
| leave_policy_assignment | Link | FK -> Leave Policy Assignment | No | None |
| company | Link | FK -> Company | Yes | None |
| earned_leave_schedule_section | Section Break |  | No | None |
| earned_leave_schedule | Table | Child Table -> Earned Leave Schedule | No | None |
| retry_failed_allocations | Button |  | No | None |


### Table: Leave Application (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select |  | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| column_break_4 | Column Break |  | No | None |
| leave_type | Link | FK -> Leave Type | Yes | None |
| department | Link | FK -> Department | No | None |
| leave_balance | Float |  | No | None |
| section_break_5 | Section Break |  | No | None |
| from_date | Date |  | Yes | None |
| to_date | Date |  | Yes | None |
| half_day | Check |  | No | 0 |
| half_day_date | Date |  | No | None |
| total_leave_days | Float |  | No | None |
| column_break1 | Column Break |  | No | None |
| description | Small Text |  | No | None |
| section_break_7 | Section Break |  | No | None |
| leave_approver | Link | FK -> User | No | None |
| leave_approver_name | Data |  | No | None |
| column_break_18 | Column Break |  | No | None |
| status | Select |  | Yes | Open |
| posting_date | Date |  | Yes | Today |
| company | Link | FK -> Company | Yes | None |
| follow_via_email | Check |  | No | 1 |
| column_break_17 | Column Break |  | No | None |
| salary_slip | Link | FK -> Salary Slip | No | None |
| letter_head | Link | FK -> Letter Head | No | None |
| color | Color |  | No | None |
| amended_from | Link | FK -> Leave Application | No | None |
| sb_other_details | Section Break |  | No | None |


### Table: Leave Block List (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_block_list_name | Data |  | Yes | None |
| company | Link | FK -> Company | Yes | None |
| applies_to_all_departments | Check |  | No | 0 |
| block_days | Section Break |  | No | None |
| leave_block_list_dates | Table | Child Table -> Leave Block List Date | Yes | None |
| allow_list | Section Break |  | No | None |
| leave_block_list_allowed | Table | Child Table -> Leave Block List Allow | No | None |
| column_break_4 | Column Break |  | No | None |
| leave_type | Link | FK -> Leave Type | No | None |
| add_day_wise_dates | Button |  | No | None |


### Table: Leave Block List Allow (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| allow_user | Link | FK -> User | Yes | None |


### Table: Leave Block List Date (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| block_date | Date |  | Yes | None |
| reason | Text |  | Yes | None |


### Table: Leave Control Panel (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | No | None |
| employment_type | Link | FK -> Employment Type | No | None |
| branch | Link | FK -> Branch | No | None |
| department | Link | FK -> Department | No | None |
| designation | Link | FK -> Designation | No | None |
| employee_grade | Link | FK -> Employee Grade | No | None |
| column_break1 | Column Break |  | No | None |
| from_date | Date |  | No | Today |
| to_date | Date |  | No | None |
| leave_policy | Link | FK -> Leave Policy | No | None |
| leave_type | Link | FK -> Leave Type | No | None |
| carry_forward | Check |  | No | 1 |
| no_of_days | Float |  | No | None |
| select_employees_section | Section Break |  | No | None |
| allocate_leaves_section | Section Break |  | No | None |
| column_break_16 | Column Break |  | No | None |
| employees_html | HTML |  | No | None |
| dates_based_on | Select |  | No | Leave Period |
| leave_period | Link | FK -> Leave Period | No | None |
| allocate_based_on_leave_policy | Check |  | No | 1 |
| advanced_filters_section | Section Break |  | No | None |
| filter_list | HTML |  | No | None |
| quick_filters_section | Section Break |  | No | None |


### Table: Leave Encashment (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_period | Link | FK -> Leave Period | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| leave_type | Link | FK -> Leave Type | Yes | None |
| column_break_4 | Column Break |  | No | None |
| leave_allocation | Link | FK -> Leave Allocation | No | None |
| leave_balance | Float |  | No | None |
| amended_from | Link | FK -> Leave Encashment | No | None |
| payroll | Section Break |  | No | None |
| encashment_amount | Currency |  | No | None |
| encashment_date | Date |  | No | Today |
| additional_salary | Link | FK -> Additional Salary | No | None |
| currency | Link | FK -> Currency | Yes | None |
| column_break_14 | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| encashment_days | Float |  | No | None |
| actual_encashable_days | Float |  | No | None |
| column_break_cevy | Column Break |  | No | None |
| payable_account | Link | FK -> Account | No | None |
| section_break_svbb | Section Break |  | No | None |
| pay_via_payment_entry | Check |  | No | 0 |
| accounting_section | Section Break |  | No | None |
| column_break_vdnb | Column Break |  | No | None |
| paid_amount | Currency |  | No | 0.0 |
| status | Select |  | No | None |
| posting_date | Date |  | No | Today |
| expense_account | Link | FK -> Account | No | None |
| accounting_dimensions_section | Section Break |  | No | None |
| cost_center | Link | FK -> Cost Center | No | None |
| dimension_col_break | Column Break |  | No | None |


### Table: Leave Ledger Entry (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No | None |
| employee_name | Data |  | No | None |
| leave_type | Link | FK -> Leave Type | No | None |
| amended_from | Link | FK -> Leave Ledger Entry | No | None |
| transaction_type | Link | FK -> DocType | No | None |
| transaction_name | Dynamic Link | Polymorphic FK (depends on transaction_type) | No | None |
| leaves | Float |  | No | None |
| from_date | Date |  | No | None |
| to_date | Date |  | No | None |
| is_carry_forward | Check |  | No | 0 |
| is_expired | Check |  | No | 0 |
| column_break_7 | Column Break |  | No | None |
| is_lwp | Check |  | No | 0 |
| holiday_list | Link | FK -> Holiday List | No | None |
| company | Link | FK -> Company | Yes | None |


### Table: Leave Period (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| from_date | Date |  | Yes | None |
| to_date | Date |  | Yes | None |
| is_active | Check |  | No | 0 |
| column_break_3 | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| optional_holiday_list | Link | FK -> Holiday List | No | None |


### Table: Leave Policy (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_allocations_section | Section Break |  | No | None |
| leave_policy_details | Table | Child Table -> Leave Policy Detail | Yes | None |
| amended_from | Link | FK -> Leave Policy | No | None |
| title | Data |  | Yes | None |


### Table: Leave Policy Assignment (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| leave_policy | Link | FK -> Leave Policy | Yes | None |
| assignment_based_on | Select |  | No | None |
| leave_period | Link | FK -> Leave Period | No | None |
| effective_from | Date |  | Yes | None |
| effective_to | Date |  | Yes | None |
| company | Link | FK -> Company | No | None |
| column_break_5 | Column Break |  | No | None |
| amended_from | Link | FK -> Leave Policy Assignment | No | None |
| carry_forward | Check |  | No | 0 |
| leaves_allocated | Check |  | No | 0 |


### Table: Leave Policy Detail (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_type | Link | FK -> Leave Type | Yes | None |
| annual_allocation | Float |  | Yes | None |


### Table: Leave Type (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_type_name | Data |  | Yes | None |
| max_leaves_allowed | Float |  | No | None |
| applicable_after | Int |  | No | None |
| max_continuous_days_allowed | Int |  | No | None |
| column_break_3 | Column Break |  | No | None |
| is_carry_forward | Check |  | No | 0 |
| is_lwp | Check |  | No | 0 |
| is_optional_leave | Check |  | No | 0 |
| allow_negative | Check |  | No | 0 |
| include_holiday | Check |  | No | 0 |
| is_compensatory | Check |  | No | 0 |
| carry_forward_section | Section Break |  | No | None |
| expire_carry_forwarded_leaves_after_days | Int |  | No | None |
| encashment | Section Break |  | No | None |
| allow_encashment | Check |  | No | 0 |
| earning_component | Link | FK -> Salary Component | No | None |
| earned_leave | Section Break |  | No | None |
| is_earned_leave | Check |  | No | 0 |
| earned_leave_frequency | Select |  | No | None |
| rounding | Select |  | No | None |
| maximum_carry_forwarded_leaves | Float |  | No | None |
| column_break_17 | Column Break |  | No | None |
| column_break_22 | Column Break |  | No | None |
| is_ppl | Check |  | No | 0 |
| fraction_of_daily_salary_per_leave | Float |  | No | None |
| allow_over_allocation | Check |  | No | 0 |
| allocate_on_day | Select |  | No | Last Day |
| max_encashable_leaves | Int |  | No | None |
| non_encashable_leaves | Int |  | No | None |


### Table: Offer Term (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| offer_term | Data |  | Yes | None |


### Table: Overtime Details (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| reference_document | Link | FK -> Attendance | No | None |
| date | Date |  | Yes | None |
| column_break_ilza | Column Break |  | No | None |
| overtime_type | Link | FK -> Overtime Type | Yes | None |
| overtime_duration | Float |  | Yes | None |
| maximum_overtime_hours_allowed | Float |  | No | None |
| standard_working_hours | Float |  | Yes | None |


### Table: Overtime Salary Component (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes | None |


### Table: Overtime Slip (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| section_break_wdfp | Section Break |  | No | None |
| amended_from | Link | FK -> Overtime Slip | No | None |
| posting_date | Date |  | Yes | Today |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| column_break_xsxd | Column Break |  | No | None |
| department | Link | FK -> Department | No | None |
| company | Link | FK -> Company | Yes | None |
| section_break_fvyh | Section Break |  | No | None |
| column_break_sdpb | Column Break |  | No | None |
| section_break_dzua | Section Break |  | No | None |
| overtime_details | Table | Child Table -> Overtime Details | Yes | None |
| total_overtime_duration | Float |  | No | None |
| salary_slip | Link | FK -> Salary Slip | No | None |
| start_date | Date |  | Yes | None |
| end_date | Date |  | Yes | None |
| payroll_entry | Link | FK -> Payroll Entry | No | None |
| submitted_via_payroll_entry | Check |  | No | 0 |


### Table: Overtime Type (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| section_break_pai1 | Section Break |  | No | None |
| overtime_salary_component | Link | FK -> Salary Component | Yes | None |
| applicable_salary_component | Table MultiSelect |  | No | None |
| maximum_overtime_hours_allowed | Float |  | No | None |
| pay_rate_multipliers_section | Section Break |  | No | None |
| standard_multiplier | Float |  | Yes | None |
| applicable_for_weekend | Check |  | Yes | 0 |
| weekend_multiplier | Float |  | No | None |
| applicable_for_public_holiday | Check |  | No | 0 |
| public_holiday_multiplier | Float |  | No | None |
| column_break_meuk | Column Break |  | No | None |
| hourly_rate | Currency |  | No | None |
| section_break_xxdv | Section Break |  | No | None |
| column_break_vnde | Column Break |  | No | None |
| overtime_calculation_method | Select |  | No | Salary Component Based |
| column_break_cdtj | Column Break |  | No | None |


### Table: PWA Notification (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| from_user | Link | FK -> User | No | None |
| to_user | Link | FK -> User | No | None |
| section_break_wsgn | Section Break |  | No | None |
| message | Text Editor |  | No | None |
| read | Check |  | No | 0 |
| section_break_xdby | Section Break |  | No | None |
| reference_document_type | Link | FK -> DocType | No | None |
| column_break_prpj | Column Break |  | No | None |
| reference_document_name | Data |  | No | None |
| column_break_otsw | Column Break |  | No | None |


### Table: Purpose of Travel (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| purpose_of_travel | Data |  | No | None |


### Table: Shift Assignment (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| shift_type | Link | FK -> Shift Type | Yes | None |
| column_break_3 | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| shift_request | Link | FK -> Shift Request | No | None |
| amended_from | Link | FK -> Shift Assignment | No | None |
| start_date | Date |  | Yes | None |
| end_date | Date |  | No | None |
| status | Select |  | No | Active |
| employee_details_section | Section Break |  | No | None |
| shift_details_section | Section Break |  | No | None |
| shift_location | Link | FK -> Shift Location | No | None |
| column_break_brkq | Column Break |  | No | None |
| shift_schedule_assignment | Link | FK -> Shift Schedule Assignment | No | None |
| overtime_type | Link | FK -> Overtime Type | No | None |


### Table: Shift Assignment Tool (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| action | Select |  | Yes | Assign Shift |
| column_break_dnmy | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| shift_type | Link | FK -> Shift Type | No | None |
| status | Select |  | No | Active |
| column_break_ybmd | Column Break |  | No | None |
| start_date | Date |  | No | None |
| end_date | Date |  | No | None |
| quick_filters_section | Section Break |  | No | None |
| branch | Link | FK -> Branch | No | None |
| department | Link | FK -> Department | No | None |
| designation | Link | FK -> Designation | No | None |
| column_break_zius | Column Break |  | No | None |
| employment_type | Link | FK -> Employment Type | No | None |
| advanced_filters_section | Section Break |  | No | None |
| filter_list | HTML |  | No | None |
| employees_html | HTML |  | No | None |
| shift_type_filter | Link | FK -> Shift Type | No | None |
| approver | Link | FK -> User | No | None |
| column_break_gwjg | Column Break |  | No | None |
| from_date | Date |  | No | None |
| to_date | Date |  | No | None |
| shift_request_filters_section | Section Break |  | No | None |
| shift_assignment_details_section | Section Break |  | No | None |
| grade | Link | FK -> Employee Grade | No | None |
| select_rows_section | Section Break |  | No | None |
| shift_location | Link | FK -> Shift Location | No | None |
| shift_schedule | Link | FK -> Shift Schedule | No | None |


### Table: Shift Location (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| location_name | Data |  | Yes | None |
| checkin_radius | Int |  | No | None |
| column_break_dlgd | Column Break |  | No | None |
| longitude | Float |  | No | None |
| section_break_xxli | Section Break |  | No | None |
| geolocation | Geolocation |  | No | None |
| latitude | Float |  | No | None |
| fetch_geolocation | Button |  | No | None |


### Table: Shift Request (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| shift_type | Link | FK -> Shift Type | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| column_break_4 | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| from_date | Date |  | Yes | None |
| to_date | Date |  | No | None |
| amended_from | Link | FK -> Shift Request | No | None |
| status | Select |  | Yes | Draft |
| approver | Link | FK -> User | Yes | None |


### Table: Shift Schedule (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| schedule_settings_section | Section Break |  | No | None |
| frequency | Select |  | Yes | None |
| repeat_on_days | Table | Child Table -> Assignment Rule Day | Yes | None |
| column_break_iprq | Column Break |  | No | None |
| shift_type | Link | FK -> Shift Type | Yes | None |
| amended_from | Link | FK -> Shift Schedule | No | None |


### Table: Shift Schedule Assignment (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| schedule_settings_section | Section Break |  | No | None |
| column_break_iprq | Column Break |  | No | None |
| enabled | Check |  | No | 1 |
| create_shifts_after | Date |  | No | Today |
| shift_details_section | Section Break |  | No | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| column_break_toss | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| shift_status | Select |  | No | Active |
| shift_schedule | Link | FK -> Shift Schedule | Yes | None |
| shift_location | Link | FK -> Shift Location | No | None |


### Table: Shift Type (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| start_time | Time |  | Yes | None |
| end_time | Time |  | Yes | None |
| holiday_list | Link | FK -> Holiday List | No | None |
| column_break_3 | Column Break |  | No | None |
| column_break_10 | Column Break |  | No | None |
| determine_check_in_and_check_out | Select |  | No | None |
| working_hours_calculation_based_on | Select |  | No | None |
| working_hours_threshold_for_half_day | Float |  | No | None |
| working_hours_threshold_for_absent | Float |  | No | None |
| begin_check_in_before_shift_start_time | Int |  | No | 60 |
| late_entry_grace_period | Int |  | No | None |
| column_break_18 | Column Break |  | No | None |
| early_exit_grace_period | Int |  | No | None |
| allow_check_out_after_shift_end_time | Int |  | No | 60 |
| auto_attendance_settings_section | Section Break |  | No | None |
| grace_period_settings_auto_attendance_section | Section Break |  | No | None |
| enable_auto_attendance | Check |  | No | 0 |
| process_attendance_after | Date |  | No | Today |
| last_sync_of_checkin | Datetime |  | No | None |
| mark_auto_attendance_on_holidays | Check |  | No | 0 |
| enable_late_entry_marking | Check |  | No | 0 |
| enable_early_exit_marking | Check |  | No | 0 |
| color | Select |  | No | Blue |
| auto_update_last_sync | Check |  | No | 0 |
| overtime_section | Section Break |  | No | None |
| allow_overtime | Check |  | No | 0 |
| overtime_type | Link | FK -> Overtime Type | No | None |


### Table: Skill (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill_name | Data |  | No | None |
| description | Text |  | No | None |


### Table: Skill Assessment (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| skill | Link | FK -> Skill | Yes | None |
| rating | Rating |  | Yes | None |


### Table: Staffing Plan (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | Yes | None |
| department | Link | FK -> Department | No | None |
| column_break_3 | Column Break |  | No | None |
| from_date | Date |  | Yes | None |
| to_date | Date |  | Yes | None |
| staffing_plan_details | Section Break |  | No | None |
| staffing_details | Table | Child Table -> Staffing Plan Detail | Yes | None |
| section_break_8 | Section Break |  | No | None |
| total_estimated_budget | Currency |  | No | 0.00 |
| amended_from | Link | FK -> Staffing Plan | No | None |
| get_job_requisitions | Button |  | No | None |


### Table: Staffing Plan Detail (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| designation | Link | FK -> Designation | Yes | None |
| number_of_positions | Int |  | No | None |
| estimated_cost_per_position | Currency |  | No | None |
| column_break_5 | Column Break |  | No | None |
| current_count | Int |  | No | None |
| current_openings | Int |  | No | None |
| vacancies | Int |  | No | None |
| total_estimated_cost | Currency |  | No | None |


### Table: Training Event (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| event_name | Data |  | Yes | None |
| training_program | Link | FK -> Training Program | No | None |
| event_status | Select |  | Yes | None |
| has_certificate | Check |  | No | 0 |
| column_break_2 | Column Break |  | No | None |
| type | Select |  | Yes | None |
| level | Select |  | No | None |
| company | Link | FK -> Company | No | None |
| section_break_4 | Section Break |  | No | None |
| trainer_name | Data |  | No | None |
| trainer_email | Data |  | No | None |
| column_break_7 | Column Break |  | No | None |
| supplier | Link | FK -> Supplier | No | None |
| contact_number | Data |  | No | None |
| section_break_9 | Section Break |  | No | None |
| course | Data |  | No | None |
| location | Data |  | Yes | None |
| column_break_12 | Column Break |  | No | None |
| start_time | Datetime |  | Yes | None |
| end_time | Datetime |  | Yes | None |
| section_break_15 | Section Break |  | No | None |
| introduction | Text Editor |  | Yes | None |
| section_break_18 | Section Break |  | No | None |
| employees | Table | Child Table -> Training Event Employee | No | None |
| amended_from | Link | FK -> Training Event | No | None |
| employee_emails | Small Text |  | No | None |


### Table: Training Event Employee (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No | None |
| employee_name | Read Only |  | No | None |
| department | Link | FK -> Department | No | None |
| column_break_3 | Column Break |  | No | None |
| status | Select |  | No | Open |
| attendance | Select |  | No | None |
| is_mandatory | Check |  | No | 1 |


### Table: Training Feedback (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Read Only |  | No | None |
| department | Link | FK -> Department | No | None |
| course | Data |  | No | None |
| column_break_3 | Column Break |  | No | None |
| training_event | Link | FK -> Training Event | Yes | None |
| event_name | Data |  | No | None |
| trainer_name | Data |  | No | None |
| section_break_6 | Section Break |  | No | None |
| feedback | Text |  | Yes | None |
| amended_from | Link | FK -> Training Feedback | No | None |


### Table: Training Program (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| training_program | Data |  | Yes | None |
| status | Select |  | No | Scheduled |
| column_break_3 | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| section_break_5 | Section Break |  | No | None |
| trainer_name | Data |  | No | None |
| trainer_email | Data |  | No | None |
| column_break_8 | Column Break |  | No | None |
| supplier | Link | FK -> Supplier | No | None |
| contact_number | Data |  | No | None |
| section_break_11 | Section Break |  | No | None |
| description | Text Editor |  | Yes | None |
| amended_from | Link | FK -> Training Program | No | None |


### Table: Training Result (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| training_event | Link | FK -> Training Event | Yes | None |
| section_break_3 | Section Break |  | No | None |
| employees | Table | Child Table -> Training Result Employee | No | None |
| amended_from | Link | FK -> Training Result | No | None |
| employee_emails | Small Text |  | No | None |


### Table: Training Result Employee (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No | None |
| column_break_2 | Column Break |  | No | None |
| employee_name | Read Only |  | No | None |
| department | Link | FK -> Department | No | None |
| section_break_5 | Section Break |  | No | None |
| hours | Float |  | No | None |
| grade | Data |  | No | None |
| column_break_7 | Column Break |  | No | None |
| comments | Text |  | No | None |


### Table: Travel Itinerary (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| travel_from | Data |  | No | None |
| travel_to | Data |  | No | None |
| mode_of_travel | Select |  | No | None |
| meal_preference | Select |  | No | None |
| travel_advance_required | Check |  | No | 0 |
| advance_amount | Data |  | No | None |
| column_break_6 | Column Break |  | No | None |
| departure_date | Datetime |  | No | None |
| arrival_date | Datetime |  | No | None |
| lodging_required | Check |  | No | 0 |
| preferred_area_for_lodging | Data |  | No | None |
| check_in_date | Date |  | No | None |
| check_out_date | Date |  | No | None |
| section_break_14 | Section Break |  | No | None |
| other_details | Small Text |  | No | None |


### Table: Travel Request (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| travel_type | Select |  | Yes | None |
| travel_funding | Select |  | No | None |
| travel_proof | Attach |  | No | None |
| column_break_2 | Column Break |  | No | None |
| purpose_of_travel | Link | FK -> Purpose of Travel | Yes | None |
| details_of_sponsor | Data |  | No | None |
| section_break_4 | Section Break |  | No | None |
| description | Small Text |  | No | None |
| employee_details | Section Break |  | No | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| cell_number | Data |  | No | None |
| prefered_email | Data |  | No | None |
| column_break_7 | Column Break |  | No | None |
| date_of_birth | Date |  | No | None |
| personal_id_type | Link | FK -> Identification Document Type | No | None |
| personal_id_number | Data |  | No | None |
| passport_number | Data |  | No | None |
| travel_itinerary | Section Break |  | No | None |
| itinerary | Table | Child Table -> Travel Itinerary | No | None |
| costing_details | Section Break |  | No | None |
| cost_center | Link | FK -> Cost Center | No | None |
| costings | Table | Child Table -> Travel Request Costing | No | None |
| event_details | Section Break |  | No | None |
| name_of_organizer | Data |  | No | None |
| address_of_organizer | Data |  | No | None |
| other_details | Text |  | No | None |
| amended_from | Link | FK -> Travel Request | No | None |
| accounting_dimensions_section | Section Break |  | No | None |
| dimension_col_break | Column Break |  | No | None |
| company | Link | FK -> Company | No | None |


### Table: Travel Request Costing (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| expense_type | Link | FK -> Expense Claim Type | No | None |
| column_break_2 | Column Break |  | No | None |
| sponsored_amount | Currency |  | No | None |
| funded_amount | Currency |  | No | None |
| total_amount | Currency |  | No | None |
| section_break_4 | Section Break |  | No | None |
| comments | Small Text |  | No | None |


### Table: Upload Attendance (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| download_template | Section Break |  | No | None |
| att_fr_date | Date |  | Yes | None |
| att_to_date | Date |  | Yes | None |
| get_template | Button |  | No | None |
| upload_attendance_data | Section Break |  | No | None |
| upload_html | HTML |  | No | None |
| import_log | HTML |  | No | None |


### Table: Vehicle Log (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| vehicle_section | Section Break |  | No | None |
| naming_series | Select |  | Yes | None |
| license_plate | Link | FK -> Vehicle | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| column_break_7 | Column Break |  | No | None |
| model | Read Only |  | No | None |
| make | Read Only |  | No | None |
| odometer_reading | Section Break |  | No | None |
| date | Date |  | Yes | None |
| odometer | Int |  | Yes | None |
| refuelling_details | Section Break |  | No | None |
| fuel_qty | Float |  | No | None |
| price | Currency |  | No | None |
| column_break_15 | Column Break |  | No | None |
| supplier | Link | FK -> Supplier | No | None |
| invoice | Data |  | No | None |
| service_details | Section Break |  | No | None |
| service_detail | Table | Child Table -> Vehicle Service | No | None |
| amended_from | Link | FK -> Vehicle Log | No | None |
| last_odometer | Int |  | Yes | None |
| column_break_12 | Column Break |  | No | None |


### Table: Vehicle Service (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| service_item | Link | FK -> Vehicle Service Item | Yes | None |
| type | Select |  | Yes | None |
| frequency | Select |  | Yes | None |
| expense_amount | Currency |  | Yes | None |


### Table: Vehicle Service Item (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| service_item | Data |  | Yes | None |


## Module: Payroll

### Table: Additional Salary (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| naming_series | Select |  | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| salary_component | Link | FK -> Salary Component | Yes | None |
| amount | Currency |  | Yes | None |
| overwrite_salary_structure_amount | Check |  | No | 1 |
| deduct_full_tax_on_selected_payroll_date | Check |  | No | 0 |
| column_break_5 | Column Break |  | No | None |
| payroll_date | Date |  | No | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| company | Link | FK -> Company | Yes | None |
| type | Data |  | No | None |
| amended_from | Link | FK -> Additional Salary | No | None |
| is_recurring | Check |  | No | 0 |
| from_date | Date |  | No | None |
| to_date | Date |  | No | None |
| ref_doctype | Link | FK -> DocType | No | None |
| ref_docname | Dynamic Link | Polymorphic FK (depends on ref_doctype) | No | None |
| currency | Link | FK -> Currency | Yes | None |
| salary_details_section | Section Break |  | No | None |
| properties_and_references_section | Section Break |  | No | None |
| column_break_8 | Column Break |  | No | None |
| disabled | Check |  | No | 0 |


### Table: Arrear (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| section_break_ubws | Section Break |  | No | None |
| amended_from | Link | FK -> Arrear | No | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| column_break_itzd | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| payroll_period | Link | FK -> Payroll Period | Yes | None |
| payroll_date | Date |  | Yes | None |
| arrear_start_date | Date |  | Yes | None |
| salary_structure | Link | FK -> Salary Structure | Yes | None |
| currency | Link | FK -> Currency | Yes | None |
| section_break_zegb | Section Break |  | No | None |
| earning_arrears | Table | Child Table -> Payroll Correction Child | No | None |
| deduction_arrears | Table | Child Table -> Payroll Correction Child | No | None |
| accrual_arrears | Table | Child Table -> Payroll Correction Child | No | None |
| arrears_tab | Tab Break |  | No | None |


### Table: Bulk Salary Structure Assignment (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| set_assignment_details_section | Section Break |  | No | None |
| salary_structure | Link | FK -> Salary Structure | Yes | None |
| from_date | Date |  | Yes | None |
| income_tax_slab | Link | FK -> Income Tax Slab | No | None |
| column_break_rsep | Column Break |  | No | None |
| payroll_payable_account | Link | FK -> Account | No | None |
| branch | Link | FK -> Branch | No | None |
| department | Link | FK -> Department | No | None |
| column_break_jcpq | Column Break |  | No | None |
| designation | Link | FK -> Designation | No | None |
| advanced_filters_section | Section Break |  | No | None |
| filter_list | HTML |  | No | None |
| select_employees_section | Section Break |  | No | None |
| employees_html | HTML |  | No | None |
| company | Link | FK -> Company | Yes | None |
| employment_type | Link | FK -> Employment Type | No | None |
| grade | Link | FK -> Employee Grade | No | None |
| quick_filters_section | Section Break |  | No | None |
| currency | Link | FK -> Currency | No | None |


### Table: Employee Benefit Application (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| max_benefits | Currency |  | No | None |
| remaining_benefit | Currency |  | No | None |
| column_break_2 | Column Break |  | No | None |
| date | Date |  | Yes | Today |
| payroll_period | Link | FK -> Payroll Period | Yes | None |
| department | Link | FK -> Department | No | None |
| amended_from | Link | FK -> Employee Benefit Application | No | None |
| section_break_4 | Section Break |  | No | None |
| employee_benefits | Table | Child Table -> Employee Benefit Application Detail | Yes | None |
| totals | Section Break |  | No | None |
| total_amount | Currency |  | No | None |
| currency | Link | FK -> Currency | Yes | None |
| company | Link | FK -> Company | Yes | None |
| column_break | Column Break |  | No | None |
| column_break_13 | Column Break |  | No | None |
| section_break_15 | Section Break |  | No | None |
| column_break_11 | Column Break |  | No | None |


### Table: Employee Benefit Application Detail (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| max_benefit_amount | Currency |  | Yes | None |
| amount | Currency |  | Yes | None |
| salary_component | Link | FK -> Salary Component | Yes | None |


### Table: Employee Benefit Claim (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| column_break_3 | Column Break |  | No | None |
| benefit_type_and_amount | Section Break |  | No | None |
| earning_component | Link | FK -> Salary Component | Yes | None |
| max_amount_eligible | Currency |  | No | None |
| claimed_amount | Currency |  | Yes | None |
| amended_from | Link | FK -> Employee Benefit Claim | No | None |
| section_break_9 | Section Break |  | No | None |
| attachments | Attach |  | No | None |
| currency | Link | FK -> Currency | Yes | None |
| company | Link | FK -> Company | Yes | None |
| column_break_12 | Column Break |  | No | None |
| payroll_date | Date |  | Yes | Today |
| yearly_benefit | Currency |  | No | None |


### Table: Employee Benefit Detail (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes | None |
| column_break_wdrt | Column Break |  | No | None |
| amount | Currency |  | Yes | None |


### Table: Employee Benefit Ledger (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No | None |
| employee_name | Data |  | No | None |
| company | Data |  | No | None |
| transaction_type | Select |  | No | None |
| posting_date | Date |  | No | Today |
| column_break_llqa | Column Break |  | No | None |
| employee_benefit_details_section | Section Break |  | No | None |
| yearly_benefit | Currency |  | No | None |
| payroll_period | Link | FK -> Payroll Period | No | None |
| remarks | Data |  | No | None |
| column_break_erll | Column Break |  | No | None |
| amount | Currency |  | No | None |
| salary_component | Link | FK -> Salary Component | No | None |
| salary_slip | Link | FK -> Salary Slip | No | None |
| flexible_benefit | Check |  | No | 0 |
| reference_doctype | Link | FK -> DocType | No | None |
| reference_document | Dynamic Link | Polymorphic FK (depends on reference_doctype) | No | None |


### Table: Employee Cost Center (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| cost_center | Link | FK -> Cost Center | Yes | None |
| percentage | Int |  | Yes | None |


### Table: Employee Incentive (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| incentive_amount | Currency |  | Yes | None |
| payroll_date | Date |  | Yes | None |
| amended_from | Link | FK -> Employee Incentive | No | None |
| column_break_5 | Column Break |  | No | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| salary_component | Link | FK -> Salary Component | Yes | None |
| currency | Link | FK -> Currency | Yes | None |
| company | Link | FK -> Company | Yes | None |
| employee_section | Section Break |  | No | None |
| incentive_section | Section Break |  | No | None |
| column_break_11 | Column Break |  | No | None |


### Table: Employee Other Income (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| payroll_period | Link | FK -> Payroll Period | Yes | None |
| column_break_3 | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| source | Data |  | No | None |
| amount | Currency |  | Yes | None |
| employee_name | Data |  | No | None |
| amended_from | Link | FK -> Employee Other Income | No | None |
| employee_section | Section Break |  | No | None |
| income_source_details_section | Section Break |  | No | None |
| column_break_10 | Column Break |  | No | None |


### Table: Employee Tax Exemption Category (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| max_amount | Currency |  | No | None |
| is_active | Check |  | No | 1 |


### Table: Employee Tax Exemption Declaration (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| column_break_2 | Column Break |  | No | None |
| payroll_period | Link | FK -> Payroll Period | Yes | None |
| company | Link | FK -> Company | No | None |
| amended_from | Link | FK -> Employee Tax Exemption Declaration | No | None |
| section_break_8 | Tab Break |  | No | None |
| declarations | Table | Child Table -> Employee Tax Exemption Declaration Category | No | None |
| section_break_10 | Section Break |  | No | None |
| total_declared_amount | Currency |  | No | None |
| column_break_12 | Column Break |  | No | None |
| total_exemption_amount | Currency |  | No | None |
| currency | Link | FK -> Currency | Yes | None |


### Table: Employee Tax Exemption Declaration Category (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| exemption_sub_category | Link | FK -> Employee Tax Exemption Sub Category | Yes | None |
| exemption_category | Link | FK -> Employee Tax Exemption Category | Yes | None |
| max_amount | Currency |  | Yes | None |
| amount | Currency |  | Yes | None |


### Table: Employee Tax Exemption Proof Submission (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| column_break_2 | Column Break |  | No | None |
| submission_date | Date |  | Yes | Today |
| payroll_period | Link | FK -> Payroll Period | Yes | None |
| company | Link | FK -> Company | Yes | None |
| tax_exemption_proofs | Table | Child Table -> Employee Tax Exemption Proof Submission Detail | No | None |
| section_break_10 | Section Break |  | No | None |
| total_actual_amount | Currency |  | No | None |
| column_break_12 | Column Break |  | No | None |
| exemption_amount | Currency |  | No | None |
| attachment_section | Section Break |  | No | None |
| attachments | Attach |  | No | None |
| amended_from | Link | FK -> Employee Tax Exemption Proof Submission | No | None |
| currency | Link | FK -> Currency | Yes | None |
| employee_details_tab | Tab Break |  | No | None |
| exemption_proofs_details_tab | Tab Break |  | No | None |


### Table: Employee Tax Exemption Proof Submission Detail (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| exemption_sub_category | Link | FK -> Employee Tax Exemption Sub Category | Yes | None |
| exemption_category | Read Only |  | Yes | None |
| max_amount | Currency |  | Yes | None |
| type_of_proof | Data |  | Yes | None |
| amount | Currency |  | No | None |
| attach_proof | Attach |  | No | None |


### Table: Employee Tax Exemption Sub Category (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| exemption_category | Link | FK -> Employee Tax Exemption Category | Yes | None |
| max_amount | Currency |  | No | None |
| is_active | Check |  | No | 1 |


### Table: Gratuity (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| company | Link | FK -> Company | Yes | None |
| posting_date | Date |  | Yes | None |
| current_work_experience | Float |  | No | 0 |
| amount | Currency |  | Yes | 0 |
| status | Select |  | No | Draft |
| expense_account | Link | FK -> Account | No | None |
| mode_of_payment | Link | FK -> Mode of Payment | No | None |
| gratuity_rule | Link | FK -> Gratuity Rule | Yes | None |
| section_break_5 | Tab Break |  | No | None |
| employee_name | Data |  | No | None |
| column_break_3 | Column Break |  | No | None |
| department | Link | FK -> Department | No | None |
| designation | Data |  | No | None |
| amended_from | Link | FK -> Gratuity | No | None |
| paid_amount | Currency |  | No | 0 |
| payable_account | Link | FK -> Account | No | None |
| cost_center | Link | FK -> Cost Center | No | None |
| pay_via_salary_slip | Check |  | No | 1 |
| payroll_date | Date |  | No | None |
| salary_component | Link | FK -> Salary Component | No | None |
| column_break_13 | Column Break |  | No | None |
| details_tab | Tab Break |  | No | None |


### Table: Gratuity Applicable Component (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes | None |


### Table: Gratuity Rule (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| disable | Check |  | No | 0 |
| calculate_gratuity_amount_based_on | Select |  | Yes | None |
| applicable_earnings_component | Table MultiSelect |  | Yes | None |
| column_break_3 | Column Break |  | No | None |
| gratuity_rules_section | Section Break |  | No | None |
| gratuity_rule_slabs | Table | Child Table -> Gratuity Rule Slab | Yes | None |
| work_experience_calculation_function | Select |  | No | Round off Work Experience |
| total_working_days_per_year | Float |  | No | 365 |
| minimum_year_for_gratuity | Int |  | No | None |
| section_break_2 | Section Break |  | No | None |
| column_break_8 | Column Break |  | No | None |
| gratuity_details_tab | Section Break |  | No | None |


### Table: Gratuity Rule Slab (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| fraction_of_applicable_earnings | Float |  | Yes | None |
| from_year | Int |  | Yes | 0 |
| to_year | Int |  | Yes | 0 |


### Table: Income Tax Slab (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| effective_from | Date |  | Yes | None |
| column_break_3 | Column Break |  | No | None |
| allow_tax_exemption | Check |  | No | 0 |
| taxable_salary_slabs_section | Section Break |  | No | None |
| amended_from | Link | FK -> Income Tax Slab | No | None |
| slabs | Table | Child Table -> Taxable Salary Slab | Yes | None |
| disabled | Check |  | No | 0 |
| standard_tax_exemption_amount | Currency |  | No | None |
| company | Link | FK -> Company | No | None |
| taxes_and_charges_on_income_tax_section | Section Break |  | No | None |
| other_taxes_and_charges | Table | Child Table -> Income Tax Slab Other Charges | No | None |
| currency | Link | FK -> Currency | Yes | None |
| section_break_2 | Section Break |  | No | None |
| tax_relief_limit | Currency |  | No | None |
| section_break_cajo | Section Break |  | No | None |
| column_break_pdmy | Column Break |  | No | None |


### Table: Income Tax Slab Other Charges (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| description | Data |  | Yes | None |
| column_break_2 | Column Break |  | No | None |
| percent | Percent |  | Yes | None |
| conditions_section | Section Break |  | No | None |
| min_taxable_income | Currency |  | No | None |
| column_break_7 | Column Break |  | No | None |
| max_taxable_income | Currency |  | No | None |


### Table: Payroll Correction (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| section_break_vvay | Section Break |  | No | None |
| amended_from | Link | FK -> Payroll Correction | No | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| column_break_uuzk | Column Break |  | No | None |
| company | Link | FK -> Company | Yes | None |
| currency | Link | FK -> Currency | No | None |
| payroll_period | Link | FK -> Payroll Period | Yes | None |
| section_break_xdag | Section Break |  | No | None |
| month_for_lwp_reversal | Select |  | Yes | None |
| salary_slip_reference | Link | FK -> Salary Slip | Yes | None |
| working_days | Float |  | No | None |
| lwp_days | Float |  | No | None |
| column_break_uyjn | Column Break |  | No | None |
| days_to_reverse | Float |  | Yes | None |
| section_break_giud | Section Break |  | No | None |
| earning_arrears | Table | Child Table -> Payroll Correction Child | No | None |
| deduction_arrears | Table | Child Table -> Payroll Correction Child | No | None |
| payroll_date | Date |  | Yes | None |
| accrual_arrears | Table | Child Table -> Payroll Correction Child | No | None |
| payment_days | Float |  | No | None |


### Table: Payroll Correction Child (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes | None |
| amount | Float |  | Yes | None |


### Table: Payroll Employee Detail (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | No | None |
| employee_name | Data |  | No | None |
| column_break_3 | Column Break |  | No | None |
| department | Link | FK -> Department | No | None |
| designation | Data |  | No | None |
| is_salary_withheld | Check |  | No | 0 |


### Table: Payroll Entry (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| posting_date | Date |  | Yes | Today |
| payroll_frequency | Select |  | No | None |
| company | Link | FK -> Company | Yes | None |
| branch | Link | FK -> Branch | No | None |
| department | Link | FK -> Department | No | None |
| designation | Link | FK -> Designation | No | None |
| number_of_employees | Int |  | No | None |
| employees | Table | Child Table -> Payroll Employee Detail | No | None |
| validate_attendance | Check |  | No | 0 |
| attendance_detail_html | HTML |  | No | None |
| salary_slip_based_on_timesheet | Check |  | No | 0 |
| select_payroll_period | Tab Break |  | No | None |
| start_date | Date |  | Yes | None |
| end_date | Date |  | Yes | None |
| deduct_tax_for_unsubmitted_tax_exemption_proof | Check |  | No | 0 |
| cost_center | Link | FK -> Cost Center | Yes | :Company |
| project | Link | FK -> Project | No | None |
| account | Section Break |  | No | None |
| payment_account | Link | FK -> Account | No | None |
| amended_from | Link | FK -> Payroll Entry | No | None |
| salary_slips_created | Check |  | No | 0 |
| salary_slips_submitted | Check |  | No | 0 |
| accounting_dimensions_section | Section Break |  | No | None |
| dimension_col_break | Column Break |  | No | None |
| bank_account | Link | FK -> Bank Account | No | None |
| currency | Link | FK -> Currency | Yes | None |
| exchange_rate | Float |  | Yes | None |
| payroll_payable_account | Link | FK -> Account | Yes | None |
| failure_details_section | Tab Break |  | No | None |
| error_message | Small Text |  | No | None |
| section_break_41 | Section Break |  | No | None |
| status | Select |  | No | None |
| column_break_5 | Column Break |  | No | None |
| column_break_21 | Column Break |  | No | None |
| section_break_24 | Section Break |  | No | None |
| section_break_26 | Section Break |  | No | None |
| column_break_35 | Column Break |  | No | None |
| column_break_13 | Column Break |  | No | None |
| accounting_dimensions_tab | Tab Break |  | No | None |
| section_break_17 | Section Break |  | No | None |
| employees_tab | Tab Break |  | No | None |
| section_break_cypo | Section Break |  | No | None |
| connections_tab | Tab Break |  | No | None |
| grade | Link | FK -> Employee Grade | No | None |
| overtime_step | Select |  | No | None |


### Table: Payroll Period (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | Yes | None |
| column_break_2 | Column Break |  | No | None |
| start_date | Date |  | Yes | None |
| end_date | Date |  | Yes | None |
| section_break_5 | Section Break |  | No | None |
| periods | Table | Child Table -> Payroll Period Date | No | None |


### Table: Payroll Period Date (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| start_date | Date |  | Yes | None |
| end_date | Date |  | Yes | None |


### Table: Payroll Settings (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| payroll_based_on | Select |  | No | Leave |
| max_working_hours_against_timesheet | Float |  | No | None |
| include_holidays_in_total_working_days | Check |  | No | 0 |
| disable_rounded_total | Check |  | No | 0 |
| daily_wages_fraction_for_half_day | Float |  | No | 0.5 |
| email_salary_slip_to_employee | Check |  | No | 1 |
| encrypt_salary_slips_in_emails | Check |  | No | 0 |
| password_policy | Data |  | No | None |
| consider_unmarked_attendance_as | Select |  | No | None |
| show_leave_balances_in_salary_slip | Check |  | No | 0 |
| process_payroll_accounting_entry_based_on_employee | Check |  | No | 0 |
| column_break_6 | Column Break |  | No | None |
| column_break_rnoq | Section Break |  | No | None |
| email_section | Section Break |  | No | None |
| working_days_section | Section Break |  | No | None |
| column_break_gzpl | Column Break |  | No | None |
| other_settings_section | Section Break |  | No | None |
| column_break_zi9y | Column Break |  | No | None |
| column_break_iewr | Column Break |  | No | None |
| consider_marked_attendance_on_holidays | Check |  | No | 0 |
| sender | Link | FK -> Email Account | No | None |
| sender_email | Data |  | No | None |
| email_template | Link | FK -> Email Template | No | None |
| create_overtime_slip | Check |  | No | 0 |
| sender_copy | Link | FK -> Email Account | No | None |
| mandatory_benefit_application | Check |  | No | 0 |


### Table: Retention Bonus (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | Yes | None |
| employee | Link | FK -> Employee | Yes | None |
| bonus_payment_date | Date |  | Yes | None |
| bonus_amount | Currency |  | Yes | None |
| amended_from | Link | FK -> Retention Bonus | No | None |
| column_break_6 | Column Break |  | No | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| date_of_joining | Data |  | No | None |
| salary_component | Link | FK -> Salary Component | Yes | None |
| currency | Link | FK -> Currency | Yes | None |
| column_break_12 | Column Break |  | No | None |
| employee_section | Section Break |  | No | None |
| bonus_section | Section Break |  | No | None |


### Table: Salary Component (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Data |  | Yes | None |
| salary_component_abbr | Data |  | Yes | None |
| type | Select |  | Yes | None |
| is_tax_applicable | Check |  | No | 1 |
| depends_on_payment_days | Check |  | No | 1 |
| do_not_include_in_total | Check |  | No | 0 |
| deduct_full_tax_on_selected_payroll_date | Check |  | No | 0 |
| column_break_4 | Column Break |  | No | None |
| disabled | Check |  | No | 0 |
| description | Small Text |  | No | None |
| statistical_component | Check |  | No | 0 |
| is_flexible_benefit | Check |  | No | 0 |
| max_benefit_amount | Currency |  | No | None |
| column_break_9 | Column Break |  | No | None |
| variable_based_on_taxable_salary | Check |  | No | 0 |
| section_break_5 | Section Break |  | No | None |
| accounts | Table | Child Table -> Salary Component Account | No | None |
| condition_and_formula | Section Break |  | No | None |
| condition | Code |  | No | None |
| amount_based_on_formula | Check |  | No | 0 |
| formula | Code |  | No | None |
| amount | Currency |  | No | None |
| column_break_28 | Column Break |  | No | None |
| help | HTML |  | No | None |
| round_to_the_nearest_integer | Check |  | No | 0 |
| exempted_from_income_tax | Check |  | No | 0 |
| is_income_tax_component | Check |  | No | 0 |
| configure_component_tab | Tab Break |  | No | None |
| overview_tab | Tab Break |  | No | None |
| flexible_benefits_tab | Tab Break |  | No | None |
| remove_if_zero_valued | Check |  | No | 1 |
| do_not_include_in_accounts | Check |  | No | 0 |
| arrear_component | Check |  | No | 0 |
| accrual_component | Check |  | No | 0 |
| payout_method | Select |  | No | None |
| final_cycle_accrual_payout | Check |  | No | 0 |


### Table: Salary Component Account (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | No | None |
| account | Link | FK -> Account | No | None |


### Table: Salary Detail (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| salary_component | Link | FK -> Salary Component | Yes | None |
| abbr | Data |  | No | None |
| column_break_3 | Column Break |  | No | None |
| statistical_component | Check |  | No | 0 |
| is_tax_applicable | Check |  | No | 0 |
| is_flexible_benefit | Check |  | No | 0 |
| variable_based_on_taxable_salary | Check |  | No | 0 |
| depends_on_payment_days | Check |  | No | 0 |
| deduct_full_tax_on_selected_payroll_date | Check |  | No | 0 |
| section_break_2 | Section Break |  | No | None |
| condition | Code |  | No | None |
| amount_based_on_formula | Check |  | No | 0 |
| formula | Code |  | No | None |
| amount | Currency |  | No | None |
| do_not_include_in_total | Check |  | No | 0 |
| default_amount | Currency |  | No | None |
| additional_amount | Currency |  | No | None |
| tax_on_flexible_benefit | Currency |  | No | None |
| tax_on_additional_salary | Currency |  | No | None |
| additional_salary | Link | FK -> Additional Salary | No | None |
| exempted_from_income_tax | Check |  | No | 0 |
| section_break_5 | Section Break |  | No | None |
| column_break_11 | Column Break |  | No | None |
| section_break_19 | Section Break |  | No | None |
| column_break_18 | Column Break |  | No | None |
| column_break_24 | Column Break |  | No | None |
| year_to_date | Currency |  | No | None |
| is_recurring_additional_salary | Check |  | No | 0 |
| do_not_include_in_accounts | Check |  | No | 0 |
| accrual_component | Check |  | No | 0 |


### Table: Salary Slip (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| posting_date | Date |  | Yes | Today |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Read Only |  | Yes | None |
| department | Link | FK -> Department | No | None |
| designation | Link | FK -> Designation | No | None |
| branch | Link | FK -> Branch | No | None |
| status | Select |  | No | None |
| journal_entry | Link | FK -> Journal Entry | No | None |
| payroll_entry | Link | FK -> Payroll Entry | No | None |
| company | Link | FK -> Company | Yes | None |
| letter_head | Link | FK -> Letter Head | No | None |
| salary_slip_based_on_timesheet | Check |  | No | 0 |
| start_date | Date |  | No | None |
| end_date | Date |  | No | None |
| salary_structure | Link | FK -> Salary Structure | Yes | None |
| payroll_frequency | Select |  | No | None |
| total_working_days | Float |  | Yes | None |
| leave_without_pay | Float |  | No | None |
| payment_days | Float |  | Yes | None |
| timesheets | Table | Child Table -> Salary Slip Timesheet | No | None |
| total_working_hours | Float |  | No | None |
| hour_rate | Currency |  | No | None |
| bank_name | Data |  | No | None |
| bank_account_no | Data |  | No | None |
| deduct_tax_for_unsubmitted_tax_exemption_proof | Check |  | No | 0 |
| earnings | Table | Child Table -> Salary Detail | No | None |
| deductions | Table | Child Table -> Salary Detail | No | None |
| totals | Section Break |  | No | None |
| gross_pay | Currency |  | No | None |
| column_break_25 | Column Break |  | No | None |
| net_pay_info | Tab Break |  | No | None |
| net_pay | Currency |  | No | None |
| rounded_total | Currency |  | No | None |
| section_break_55 | Section Break |  | No | None |
| amended_from | Link | FK -> Salary Slip | No | None |
| mode_of_payment | Select |  | No | None |
| absent_days | Float |  | No | None |
| unmarked_days | Float |  | No | None |
| column_break_18 | Column Break |  | No | None |
| currency | Link | FK -> Currency | Yes | None |
| total_deduction | Currency |  | No | None |
| total_in_words | Data |  | No | None |
| section_break_75 | Tab Break |  | No | None |
| base_hour_rate | Currency |  | No | None |
| base_gross_pay | Currency |  | No | None |
| exchange_rate | Float |  | Yes | 1.0 |
| base_total_deduction | Currency |  | No | None |
| base_net_pay | Currency |  | No | None |
| base_rounded_total | Currency |  | No | None |
| base_total_in_words | Data |  | No | None |
| column_break_69 | Column Break |  | No | None |
| year_to_date | Currency |  | No | None |
| month_to_date | Currency |  | No | None |
| base_year_to_date | Currency |  | No | None |
| base_month_to_date | Currency |  | No | None |
| leave_details_section | Tab Break |  | No | None |
| leave_details | Table | Child Table -> Salary Slip Leave | No | None |
| gross_year_to_date | Currency |  | No | None |
| base_gross_year_to_date | Currency |  | No | None |
| section_break_6 | Section Break |  | No | None |
| section_break_gsts | Section Break |  | No | None |
| column_break_obdl | Column Break |  | No | None |
| column_break_ptcc | Column Break |  | No | None |
| section_break_gerh | Section Break |  | No | None |
| column_break_geio | Column Break |  | No | None |
| column_break_dqnd | Column Break |  | No | None |
| column_break_ieob | Column Break |  | No | None |
| column_break_ghjr | Column Break |  | No | None |
| income_tax_calculation_breakup_section | Tab Break |  | No | None |
| ctc | Currency |  | No | None |
| income_from_other_sources | Currency |  | No | None |
| total_earnings | Currency |  | No | None |
| non_taxable_earnings | Currency |  | No | None |
| column_break_0rsw | Column Break |  | No | None |
| deductions_before_tax_calculation | Currency |  | No | None |
| tax_exemption_declaration | Currency |  | No | None |
| standard_tax_exemption_amount | Currency |  | No | None |
| annual_taxable_amount | Currency |  | No | None |
| income_tax_deducted_till_date | Currency |  | No | None |
| employee_and_payroll_tab | Tab Break |  | No | None |
| column_break_35wb | Column Break |  | No | None |
| future_income_tax_deductions | Currency |  | No | None |
| earnings_and_deductions_tab | Tab Break |  | No | None |
| current_month_income_tax | Currency |  | No | None |
| total_income_tax | Currency |  | No | None |
| payment_days_tab | Tab Break |  | No | None |
| column_break_k1jz | Column Break |  | No | None |
| column_break_wyhp | Column Break |  | No | None |
| timesheets_section | Section Break |  | No | None |
| help_section | Section Break |  | No | None |
| payment_days_calculation_help | HTML |  | No | None |
| earning_deduction_sb | Section Break |  | No | None |
| salary_withholding | Link | FK -> Salary Withholding | No | None |
| salary_withholding_cycle | Data |  | No | None |
| current_payroll_period | Link | FK -> Payroll Period | No | None |
| section_break_jgfy | Section Break |  | No | None |
| accrued_benefits | Table | Child Table -> Employee Benefit Detail | No | None |


### Table: Salary Slip Leave (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| leave_type | Link | FK -> Leave Type | No | None |
| total_allocated_leaves | Float |  | No | None |
| expired_leaves | Float |  | No | None |
| used_leaves | Float |  | No | None |
| pending_leaves | Float |  | No | None |
| available_leaves | Float |  | No | None |


### Table: Salary Slip Loan (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| loan | Link | FK -> Loan | Yes | None |
| loan_account | Link | FK -> Account | No | None |
| interest_income_account | Link | FK -> Account | No | None |
| column_break_4 | Column Break |  | No | None |
| principal_amount | Currency |  | No | None |
| interest_amount | Currency |  | No | None |
| total_payment | Currency |  | No | None |
| loan_repayment_entry | Link | FK -> Loan Repayment | No | None |
| loan_product | Link | FK -> Loan Product | No | None |


### Table: Salary Slip Timesheet (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| time_sheet | Link | FK -> Timesheet | Yes | None |
| working_hours | Float |  | No | None |


### Table: Salary Structure (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| company | Link | FK -> Company | Yes | None |
| letter_head | Link | FK -> Letter Head | No | None |
| column_break1 | Column Break |  | No | None |
| is_active | Select |  | Yes | Yes |
| payroll_frequency | Select |  | No | Monthly |
| is_default | Select |  | No | No |
| time_sheet_earning_detail | Section Break |  | No | None |
| salary_slip_based_on_timesheet | Check |  | No | 0 |
| column_break_17 | Column Break |  | No | None |
| salary_component | Link | FK -> Salary Component | No | None |
| hour_rate | Currency |  | No | None |
| leave_encashment_amount_per_day | Currency |  | No | None |
| max_benefits | Currency |  | No | None |
| earning_deduction | Tab Break |  | No | None |
| earnings | Table | Child Table -> Salary Detail | No | None |
| deductions | Table | Child Table -> Salary Detail | No | None |
| net_pay_detail | Section Break |  | No | None |
| column_break2 | Column Break |  | No | None |
| total_earning | Currency |  | No | None |
| total_deduction | Currency |  | No | None |
| net_pay | Currency |  | No | None |
| account | Tab Break |  | No | None |
| mode_of_payment | Link | FK -> Mode of Payment | No | None |
| column_break_28 | Column Break |  | No | None |
| payment_account | Link | FK -> Account | No | None |
| amended_from | Link | FK -> Salary Structure | No | None |
| conditions_and_formula_variable_and_example | HTML |  | No | None |
| currency | Link | FK -> Currency | Yes | None |
| employee_benefits | Table | Child Table -> Employee Benefit Detail | No | None |
| column_break_besp | Column Break |  | No | None |


### Table: Salary Structure Assignment (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| department | Link | FK -> Department | No | None |
| designation | Link | FK -> Designation | No | None |
| column_break_6 | Column Break |  | No | None |
| salary_structure | Link | FK -> Salary Structure | Yes | None |
| from_date | Date |  | Yes | None |
| company | Link | FK -> Company | Yes | None |
| section_break_7 | Section Break |  | No | None |
| base | Currency |  | No | None |
| column_break_9 | Column Break |  | No | None |
| variable | Currency |  | No | None |
| amended_from | Link | FK -> Salary Structure Assignment | No | None |
| income_tax_slab | Link | FK -> Income Tax Slab | No | None |
| currency | Link | FK -> Currency | Yes | None |
| payroll_payable_account | Link | FK -> Account | No | None |
| section_break_17 | Section Break |  | No | None |
| payroll_cost_centers | Table | Child Table -> Employee Cost Center | No | None |
| grade | Link | FK -> Employee Grade | No | None |
| column_break_11 | Column Break |  | No | None |
| tax_deducted_till_date | Currency |  | No | None |
| column_break_20 | Column Break |  | No | None |
| taxable_earnings_till_date | Currency |  | No | None |
| opening_balances_section | Section Break |  | No | None |
| employee_benefits_section | Section Break |  | No | None |
| employee_benefits | Table | Child Table -> Employee Benefit Detail | No | None |
| max_benefits | Currency |  | No | None |


### Table: Salary Withholding (Master/Transaction Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| section_break_fwuv | Section Break |  | No | None |
| employee | Link | FK -> Employee | Yes | None |
| employee_name | Data |  | No | None |
| company | Link | FK -> Company | No | None |
| column_break_hbju | Column Break |  | No | None |
| payroll_frequency | Select |  | No | None |
| number_of_withholding_cycles | Int |  | Yes | None |
| column_break_rhlv | Column Break |  | No | None |
| posting_date | Date |  | Yes | Today |
| from_date | Date |  | Yes | None |
| to_date | Date |  | Yes | None |
| exit_details_section | Section Break |  | No | None |
| date_of_joining | Date |  | No | None |
| column_break_qlwx | Column Break |  | No | None |
| relieving_date | Date |  | No | None |
| reason_for_withholding_salary | Small Text |  | No | None |
| section_break_xeyl | Section Break |  | No | None |
| cycles | Table | Child Table -> Salary Withholding Cycle | No | None |
| amended_from | Link | FK -> Salary Withholding | No | None |
| status | Select |  | No | Draft |
| reason_section | Section Break |  | No | None |


### Table: Salary Withholding Cycle (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| from_date | Date |  | Yes | None |
| to_date | Date |  | Yes | None |
| is_salary_released | Check |  | No | 0 |
| journal_entry | Link | FK -> Journal Entry | No | None |


### Table: Taxable Salary Slab (Child Table)

| Column | Type | Options (FK/Link) | Required | Default |
| --- | --- | --- | --- | --- |
| from_amount | Currency |  | Yes | 0 |
| to_amount | Currency |  | No | None |
| percent_deduction | Percent |  | Yes | 0 |
| condition | Code |  | No | None |
| column_break_5 | Column Break |  | No | None |
| html_6 | HTML |  | No | None |


## Analysis & Observations

### Key Entity Relationships (ERD Summary)

1. **Employee Centrality**: The `Employee` table is the core entity, referenced by almost all other modules (Attendance, Leave, Payroll, Appraisal, etc.).
2. **Organizational Structure**: `Company`, `Department`, `Designation`, and `Branch` form the backbone of the organizational hierarchy and are referenced across HR and Payroll.
3. **Payroll Flow**: `Salary Structure` defines the template -> `Salary Structure Assignment` links it to an Employee -> `Payroll Entry` generates `Salary Slip`s based on attendance and structure.
4. **Leave Flow**: `Leave Policy` -> `Leave Allocation` -> `Leave Application` -> `Leave Ledger Entry`.
5. **Recruitment**: `Job Opening` -> `Job Applicant` -> `Job Offer` -> `Employee Onboarding` -> `Employee`.

### Potential Optimizations & Missing Indexes

- **High Volume Tables**: `Attendance`, `Employee Checkin`, `Leave Ledger Entry`, `Salary Slip` are expected to grow large.
- **Indexes**: Frappe automatically indexes `Link` fields. However, for high-volume tables, composite indexes might be beneficial.
  - `Employee Checkin`: Composite index on `(employee, time)` for faster attendance processing.
  - `Attendance`: Index on `(attendance_date, employee)` for duplicate checks and reporting.
  - `Salary Slip`: Index on `(employee, start_date, end_date)`.

### Schema Consistency Check

The following Foreign Key links point to DocTypes that were not found in the scanned modules (HR, Payroll, Regional) or standard Core list:

- Job Applicant.country -> Country

### Derived & Lookup Tables

- **Child Tables**: Tables marked as 'Child Table' (e.g., `Salary Detail`, `Leave Policy Detail`) are used to store multi-valued attributes for a parent document. They effectively act as mapping tables in a normalized DB.
- **Ledgers**: `Leave Ledger Entry` is a derived/transactional table used to calculate current leave balances efficiently without summing up all applications every time.
