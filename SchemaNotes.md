This page will contain details about the backend schema.

When we are looking at creating the new schema, we should probably merge the Offers and Assignments tables.  Right now they are not related by foreign keys so it is possible to get some inconsistencies.  

The DDAH tables need a very serious look.  For example, we may want to keep the Task table from the development branch.

**NOTE:** There is a Visio file (.vsdx) in the repo of this wiki for the following ER Diagram. It can be used as a base for further modifications.

[[schema.png|alt=ER Diagram]]

| allocations | type | default |
| --- | --- | --- |
|	num_unit | integer | |
|	minutes | integer | |
|	revised_minutes | integer | |
|	task_id | **reference** | |

| applicants | type | default |
| --- | --- | --- |
|	utorid | string | |
|	app_id | string | |
|	student_number | string | |
|	first_name | string | |
|	last_name | string | |
|	email | string | |
|	phone | string | |
|	address | text | |
|	commentary | text | |
|	dept | string | |
|	yip | integer | |
|	program_id | string | |
|	full_time | string | |

| applications | type | default |
| --- | --- | --- |
|	applicant_id | **reference** | |
|	ta_training | text | |
|	access_acad_history | string | |
|	ta_experience | text | |
|	academic_qualifications | text | |
|	technical_skills | text |
|	availability | text | |
|	other_info | text | |
|	special_needs | text | |
|	raw_prefs | text | |
|	round_id | string | |

| assignments | type | default |
| --- | --- | --- |
|	applicant_id | **reference** | |
|	position_id | **reference** | |
|	hours | integer | |
|	locked | boolean | |
|	status | string | `Unsent` |
|	hr_status | string | |
|	print_time | datetime | |
|	send_date | datetime | |
|	commentary | text | |
|	nag_count | integer | |
|	link | text | |
|	signature | string | |
|	accept_date | datetime | |

| categories | type | default |
| --- | --- | --- |
|	name | string | |

| categories_ddahs | type | default |
| --- | --- | --- |
|	ddah_id | **reference** | |
|	category_id | **reference** | |

| ddahs | type | default |
| --- | --- | --- |
|	optional | boolean | |
|	assignment_id | **reference** | |
|	tutorial_category | string | `Classroom TA` |
|	department | string | `Computer Science` |
|	scaling_learning | boolean | `false` |
|	nag_count | integer | `0` |
|	send_date | datetime | |
|	status | string | `Created` |
|	supervisor_signature | string | |
|	supervisor_sign_date | datetime | |
|	ta_coord_signature | string | |
|	ta_coord_sign_date | datetime | |
|	student_signature | string | |
|	student_sign_date | datetime | |
|	review_supervisor_signature | string | |
|	review_supervisor_sign_date | datetime | |
|	review_ta_coord_signature | string | |
|	review_ta_coord_sign_date | datetime | |
|	review_student_signature | string | |
|	review_student_sign_date | datetime | |

| ddah_trainings | type | default |
| --- | --- | --- |
|	ddah_id | **reference** | |
|	training_id | **reference** | |

| duties | type | default |
| --- | --- | --- |
|	name | string | |

| instructors | type | default |
| --- | --- | --- |
|	name | string | |
|	email | string | |
|	utorid | string | |

| instructors_positions | type | default |
| --- | --- | --- |
|	instructor_id | **reference** | |
|	position_id | **reference** | |

| positions | type | default |
| --- | --- | --- |
|	position | string | |
|	round_id | integer | |
|	open | boolean | |
|	campus_code | integer | |
|	course_name | text | |
|	current_enrolment | integer | |
|	duties | text | |
|	qualification | text | |
|	hours | integer | |
|	estimated_count | integer | |
|	estimated | total_hours | |
|	cap_enrolment | integer | |
|	num_waitlisted | integer | |
|	start_date | datetime | |
|	end_date | datetime | |
|	session_id | **reference** | |

| preferences | type | default |
| --- | --- | --- |
|	application_id | **reference** | |
|	position_id | **reference** | |
|	rank | integer | |

| sessions | type | default |
| --- | --- | --- |
|	year | integer | |
|	semester | string | |
|	pay | float | `0.0` |

| tasks | type | default |
| --- | --- | --- |
|	duty_id | **reference** | |
|	name | string | |

| trainings | type | default |
| --- | --- | --- |
|	name | string | |
