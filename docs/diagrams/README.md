# Diagrams

Author of this folder: 24B031712 (database design, PK/FK, tests).

| File | What it is |
|---|---|
| `use_case_diagram.png` / `.svg` | Use-case diagram: 4 actors, 12 use cases |
| `er_diagram.png` | ER diagram rendered from `er_diagram.mmd` |
| `er_diagram.mmd` | ER diagram source (Mermaid), shown below, GitHub renders it |

Both diagrams follow the real code: tables come from `backend/app/models.py`,
use cases come from the API routers in `backend/app/routers/`.

## Use-case diagram

![Use-case diagram](use_case_diagram.png)

| Actor | Who it is | Use cases |
|---|---|---|
| Guest | person who is not logged in | register, log in, switch language |
| Student | `role = student` | search and filter courses, view details, enroll, cancel enrollment, view own schedule and dashboard |
| Teacher | `role = teacher` | view own assigned courses (`GET /api/teacher/courses`), view university timetable |
| Admin | `role = admin` | manage courses (`POST/PUT/DELETE /api/admin/courses`), assign a teacher to a course, manage users (`GET/POST /api/admin/users`) |

"Enroll in a course" always **includes** "Check time conflict and free seats":
the server refuses the enrollment if the student already has a course at the same time
or the course has no free seats (`backend/app/services/enrollment.py`, `decide()`).

## ER diagram

![ER diagram](er_diagram.png)

```mermaid
erDiagram
    USERS ||--o{ COURSES : "teaches (teacher_id)"
    USERS ||--o{ REGISTRATIONS : "enrolls (user_id)"
    COURSES ||--o{ REGISTRATIONS : "has students (course_id)"
    USERS ||--o{ REVOKED_TOKENS : "logged out (user_id)"
    USERS ||..o| LOGIN_ATTEMPTS : "failed logins (by email)"

    USERS {
        int id PK
        string name
        string student_id UK
        string email UK
        string password_hash
        string role
        datetime created_at
    }
    COURSES {
        int id PK
        string code UK
        string category
        string name_en
        string name_ru
        string name_kk
        int teacher_id FK
        int credits
        string day
        string start_time
        string end_time
        string room_kind
        string room_no
        int seats
    }
    REGISTRATIONS {
        int id PK
        int user_id FK
        int course_id FK
        datetime created_at
    }
    REVOKED_TOKENS {
        string jti PK
        int user_id FK
        datetime expires_at
    }
    LOGIN_ATTEMPTS {
        string email PK
        int failed_count
        datetime locked_until
        datetime updated_at
    }
```

### Keys and rules

| Table | Primary key | Foreign keys | Other rules |
|---|---|---|---|
| `users` | `id` | none | `email` and `student_id` are UNIQUE; `role` is one of student / teacher / admin |
| `courses` | `id` (AUTOINCREMENT, ids are never reused) | `teacher_id` -> `users.id`, **ON DELETE RESTRICT** (a teacher with courses cannot be deleted) | `code` UNIQUE; CHECK: credits 1-10, seats 1-500, day mon-fri, `start_time < end_time`, names in all 3 languages |
| `registrations` | `id` | `user_id` -> `users.id` **CASCADE**; `course_id` -> `courses.id` **RESTRICT** | UNIQUE (`user_id`, `course_id`): a student cannot enroll twice in one course |
| `revoked_tokens` | `jti` | `user_id` -> `users.id` **CASCADE** | rows are deleted after the token expires |
| `login_attempts` | `email` | none (also counts emails without an account) | after 3 wrong passwords the email is locked for 5 minutes |

`registrations` is the link table of the many-to-many relation between students and courses.

### How the diagrams were made

- Use-case: SVG drawn by a small Python script, PNG made with Playwright (Chromium screenshot).
- ER: written in Mermaid by hand from `models.py`, PNG rendered with mermaid.js.
- Checked against the code: every table, column, PK, FK and ON DELETE rule above
  was compared with `backend/app/models.py`; the constraints are covered by
  `backend/tests/test_course_constraints.py` and `backend/tests/test_enrollment_sql.py`.
