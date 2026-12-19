# WorkConnect — Technical Architecture

_Last updated: 2026-12-19 (Reflects actual inspected codebase + planned architecture)_

## 1. Current Project Structure
```text
d:\workconnect\
├── config/                 # Django settings, root URLs, ASGI/WSGI
├── accounts/               # Custom User model (AbstractUser + role)
├── customers/              # Customer module (currently stub)
├── workers/                # Worker module (currently stub)
├── services/               # Service categories & pricing (currently stub)
├── bookings/               # Bookings & auto-dispatch (currently stub)
├── payments/               # Cash & simulated online payments (currently stub)
├── notifications/          # Lifecycle notifications (currently stub)
├── core/                   # Homepage & shared pages (home view active)
├── templates/              # base.html, home.html, services.html, registration/ (empty)
├── static/                 # css/style.css, images/ (empty), js/ (empty)
├── db.sqlite3              # Local SQLite database
├── manage.py               # Django CLI entrypoint
├── .env                    # Local environment variables (gitignored)
└── .gitignore              # Ignores venv, .env, db.sqlite3, media/, staticfiles/
```

## 2. Django Configuration (`config/settings.py`)
- **Framework**: Django `6.1.4`
- **Database**: SQLite (`BASE_DIR / 'db.sqlite3'`)
- **Custom User Model**: `AUTH_USER_MODEL = 'accounts.User'`
- **Installed Custom Apps**: `accounts`, `customers`, `workers`, `services`, `bookings`, `payments`, `notifications`, `core`
- **Environment Loading**: `load_dotenv(BASE_DIR / ".env")` reads `DJANGO_SECRET_KEY` (raises `ValueError` if missing).
- **URLs (`config/urls.py`)**:
  - `/admin/` -> Django Admin
  - `/` -> `core.urls` (`''` -> `core.views.home`)

## 3. Existing Database Models
### `accounts.User` (`accounts/models.py`)
- Inherits `django.contrib.auth.models.AbstractUser`
- Added field: `role = models.CharField(max_length=20, choices=[('customer', 'Customer'), ('worker', 'Worker'), ('admin', 'Admin')], default='customer')`
- Migration: `accounts/migrations/0001_initial.py` (applied).

### Other Apps
- `customers`, `workers`, `services`, `bookings`, `payments`, `notifications`, `core`: All `models.py`, `views.py`, `admin.py`, and `tests.py` are currently Django `startapp` stubs with no migrations.

## 4. Planned App Responsibilities & Model Architecture (To Be Implemented)
1. **`accounts`**: Phone OTP verification model/service (simulated for local demo), registration, login, logout, role-based access decorators/mixins.
2. **`services`**: `ServiceCategory` (name, slug, description, icon, base_price_min, base_price_max, estimated_duration_mins, is_active).
3. **`customers`**: `CustomerProfile` (OneToOne `User`, phone, address, default latitude/longitude, phone_verified).
4. **`workers`**: `WorkerProfile` (OneToOne `User`, phone, profile_photo, address, latitude/longitude, service_categories M2M, skills, experience_years, identity_document, certificate, verification_status [`pending`, `approved`, `rejected`], availability_status [`Available`, `Unavailable`, `Request Pending`, `On the Way`, `At Work`], total_earnings, average_rating).
5. **`bookings`**: `Booking` (customer, service_category, assigned_worker, booking_type [`immediate`, `scheduled`], scheduled_for, description, service_address, latitude/longitude, estimated_price, status, consent_tracking, timestamps), `BookingAssignmentHistory` (audit log of offers, rejections, timeouts, reassignments), `ReviewComplaint` (rating, review, complaint_text).
6. **`payments`**: `Payment` (OneToOne/FK `Booking`, method [`cash`, `online_simulated`], amount, status [`pending`, `paid`, `failed`, `refunded`], transaction_reference, paid_at — with DB constraint/logic preventing duplicate payments).
7. **`notifications`**: `Notification` (recipient `User`, booking FK optional, event_type, title, message, is_read, created_at).

## 5. Planned Automated Dispatch & ML Architecture
- **Traditional Dispatch Logic** (Deterministic):
  - Hard filters: `verification_status == 'approved'`, matching `service_category`, `availability_status == 'Available'`, no overlapping scheduled bookings, Haversine distance within search radius (expanding radius if none found).
- **Machine Learning Layer** (`scikit-learn` + `joblib`):
  - **Recommended Primary Model**: `RandomForestClassifier` / `RandomForestRegressor` (or `GradientBoostingClassifier`) trained on an honestly labelled synthetic historical dispatch dataset to predict **Assignment Acceptance / Successful On-Time Completion Probability** for candidate `(booking, worker)` pairs.
  - **Features**: Haversine distance, worker average rating, worker experience years, past acceptance rate, past no-show rate, time-of-day, booking type (immediate vs. scheduled), active workload/category match.
  - **Integration**: Traditional logic filters eligible candidates; the trained ML model scores/ranks eligible candidates to support dispatch decisions, with clear logging/explanation of the ML score vs. rule filters.
