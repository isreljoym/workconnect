# WorkConnect — Next Steps

_Last updated: 2026-12-19_

## 1. Current Priority
**Phase 1: Core Foundation, Configuration Fixes & Authentication (`accounts` + `services`)**
Before building bookings or dispatch, we must fix the small configuration/CSS issues found in the audit, set up `requirements.txt` and media/email settings, and implement user registration, login/logout, simulated phone OTP verification, and dynamic `ServiceCategory` models.

## 2. Immediate Next Task
1. **Owner Review of Audit**: Present the complete repository audit to the project owner and confirm:
   - Fix `config/settings.py` (`EMAIL_BACKEND`, `MEDIA_URL`/`MEDIA_ROOT`, `LOGIN_URL`, `.env`-driven `DEBUG`/`ALLOWED_HOSTS`).
   - Add `requirements.txt` from `venv/`.
   - Register `accounts.User` in `accounts/admin.py`.
   - Clean up duplicate CSS rules in `static/css/style.css`.
2. **Next Feature Sprint**: Implement `services.ServiceCategory` + seed initial 6 categories + wire `/services/` page (`templates/services.html`).

## 3. Pending Implementation Roadmap
- **Milestone 1 — Foundation & Auth**: Fix settings/CSS, add `requirements.txt`, implement `accounts` (register/login/logout/simulated OTP) + `services` dynamic categories.
- **Milestone 2 — Profiles & Admin Verification**: Implement `customers` and `workers` models, secure document uploads, and Admin approval workflow (protecting identity documents).
- **Milestone 3 — Bookings & Traditional Dispatch**: Implement `bookings` flow (immediate & scheduled), Haversine distance filtering, availability state machine, conflict checks, and no-show timeout/reassignment command.
- **Milestone 4 — Payments, Notifications & Feedback**: Implement `payments` (cash + simulated online with duplicate prevention), `notifications` (in-app lifecycle alerts), and customer ratings/complaints.
- **Milestone 5 — Genuine ML Dispatch Ranking**: Generate honestly labelled synthetic dispatch dataset, train/evaluate `scikit-learn` model, integrate ranking into dispatch, and build ML metrics/prediction demo view.
- **Milestone 6 — UI/UX Polish, Testing & Local Network Demo**: Consistent Obsidian Orange templates across all modules, end-to-end test suite, and laptop + smartphone local network demo verification.

## 4. Testing Requirements
- Every milestone must include Django unit/integration tests in the relevant app's `tests.py`.
- Run `python manage.py check` and `python manage.py test` after every feature before committing.
