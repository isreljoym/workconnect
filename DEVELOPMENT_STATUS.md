# WorkConnect — Development Status

_Last updated: 2026-12-19 (Initial Repository Audit)_

## 1. Overall Status
The repository is at **initial project setup**. The Django project (`config`), all 8 custom Django apps (`accounts`, `customers`, `workers`, `services`, `bookings`, `payments`, `notifications`, `core`), a custom `User` model with roles, base templates, and the Obsidian Orange CSS theme are in place. Core business models, authentication views, dashboards, dispatch logic, payments, notifications, and ML modules have not yet been implemented.

## 2. Completed Features
- **Django Project & Environment**:
  - `config/settings.py` configured with `.env` loading (`python-dotenv`), `AUTH_USER_MODEL = 'accounts.User'`, `TEMPLATES` pointing to `templates/`, and `STATICFILES_DIRS` pointing to `static/`.
  - `accounts.User` custom model inheriting `AbstractUser` with `role` field (`customer`, `worker`, `admin`), migrated (`accounts/0001_initial.py`) and applied to `db.sqlite3`.
  - Virtual environment (`venv/`) with Django 6.1.4, scikit-learn 1.10.0, pandas 3.1.2, numpy 2.5.5, pillow 13.0.0, joblib 1.6.0, python-dotenv 1.2.4.
- **Frontend Foundation & Homepage**:
  - `templates/base.html` with Bootstrap 5.3.3 CDN, navbar, main block, and footer.
  - `templates/home.html` served at `/` via `core.views.home` with hero section, floating visual cards, 6 static service preview cards, and "How WorkConnect Works" section.
  - `static/css/style.css` implementing the Obsidian Orange glassmorphism theme and 3D hover effects.
- **Git & GitHub**:
  - Local Git repository initialized on `main`, connected to `https://github.com/isreljoym/workconnect.git`, with initial commit `958d7d1`.

## 3. Partially Completed Features
- **Services Template (`templates/services.html`)**:
  - Template exists and expects a `services` queryset (`service.name`, `service.description`), but `services/models.py`, `services/views.py`, and URL routing are not yet implemented.
- **Navigation Links (`templates/base.html` & `templates/home.html`)**:
  - Navbar links for `Services`, `Login`, `Register`, and hero button `Become a Professional` currently point to `#`.

## 4. Pending Features
- **Authentication & OTP (`accounts`)**: Registration, login, logout, role-based redirects, simulated phone OTP verification.
- **Customer Module (`customers`)**: CustomerProfile model, dashboard, profile management, booking & payment history, feedback/complaints.
- **Worker Module (`workers`)**: WorkerProfile model, registration with document/certificate uploads, admin verification gate, 5 exact availability states, skills management, worker dashboard, earnings.
- **Services Module (`services`)**: Dynamic `ServiceCategory` model (description, estimated price range, icon/status), services list/detail views, admin CRUD.
- **Bookings & Dispatch (`bookings`)**: Booking model, immediate & scheduled booking flow, automatic worker selection & ranking, accept/reject workflow, conflict checking, no-show timeout & reassignment.
- **Payments (`payments`)**: Payment model, cash recording, simulated online payment flow, duplicate-payment prevention, payment history & reports.
- **Notifications (`notifications`)**: Notification model and triggers for booking, assignment, arrival, completion, cancellation, and payment events.
- **Admin Dashboard**: Protected custom WorkConnect admin dashboard + Django admin registrations.
- **Location & Consent**: Customer/worker coordinates, distance calculation, consent-gated live tracking during active bookings.
- **Machine Learning**: Prediction problem definition, synthetic training dataset, preprocessing, trained & evaluated `scikit-learn` model, Django integration, and demo UI.
- **Tests**: Automated unit and integration tests across all apps (currently all `tests.py` files are empty stubs).

## 5. Known Bugs & Issues Found in Audit
1. **`accounts.User` not registered in `accounts/admin.py`**: Custom user model is not yet visible in `/admin/`.
2. **`config/settings.py` `MAILERS` setting**: Uses `MAILERS = {'default': ...}` instead of Django's standard `EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'`.
3. **Hardcoded `DEBUG = True` and `ALLOWED_HOSTS = []` in `config/settings.py`**: Needs `.env` configurability and local network host support for smartphone demonstration.
4. **Duplicate/conflicting CSS rules in `static/css/style.css`**: `.hero-section`, `.service-card`, `.how-section`, `.navbar`, and `footer` are each defined multiple times in the same file, causing later rules to override earlier ones.
5. **Navbar `last-child` styling assumption**: `static/css/style.css` styles `.navbar-nav .nav-item:last-child .nav-link` as an orange CTA button ("Register"), which will break visually once authenticated user links (e.g. "Logout") are added at the end.
6. **Missing `MEDIA_URL` / `MEDIA_ROOT` and `LOGIN_URL` / `LOGIN_REDIRECT_URL` in `config/settings.py`**: Needed for worker profile photos, identity documents, and auth redirects.
7. **Missing `requirements.txt`**: Dependencies exist in `venv/` but are not pinned in a `requirements.txt` file for reproducibility.
