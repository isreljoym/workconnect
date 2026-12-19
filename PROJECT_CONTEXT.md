# WorkConnect — Project Context

## 1. Project Vision
WorkConnect is a Python and Django-based automated service-booking platform connecting customers with verified skilled professionals (e.g., Plumbing, Electrical, AC Repair, Painting, Mechanics, Carpentry).

It follows an automated service-dispatch model (similar to ride-booking platforms): customers request a service and the backend automatically selects and assigns an eligible, verified worker. **Customers must not manually select individual workers.**

## 2. Core Functional Requirements
- **Three User Modules**:
  - **Customer**: Registration, phone OTP verification, login/logout, profile management, browse dynamic service categories & estimated price ranges, immediate & scheduled bookings, live worker tracking (with consent), cash & simulated online payment, ratings/reviews/complaints.
  - **Worker**: Registration with documents & optional certificates, phone OTP verification, admin approval gate (unverified workers receive no assignments), skills & availability management (`Available`, `Unavailable`, `Request Pending`, `On the Way`, `At Work`), accept/reject assignments, job status updates, earnings & booking history.
  - **Admin**: Protected dashboard with platform metrics, customer management, worker verification/document review, dynamic service category & pricing management, booking/reassignment monitoring, and payment records/reports.
- **Automated Dispatch & Scheduling**:
  - Filter by category, skills, verification status, availability, distance, and scheduled time conflicts.
  - Automatic fallback to next eligible worker, search radius expansion, and no-show timeout/reassignment without Celery/Redis.
- **Genuine Machine Learning**:
  - Clear separation between traditional rule-based dispatch logic and ML predictions.
  - Must include a defined prediction problem, dataset (honestly labelled if synthetic), preprocessing, model selection, training, testing, evaluation metrics, and Django integration.
- **Notifications & Payments**:
  - In-app/local demonstration notifications for all booking, assignment, and payment lifecycle events.
  - Cash recording and simulated online payment flow with duplicate payment prevention.
- **UI/UX**:
  - Obsidian Orange theme (Black `#090909` and Orange `#F47732` / `#FFAD70`), futuristic glassmorphism, 3D hover service cards, consistent across all modules.

## 3. Confirmed Technology Stack & Constraints
- **Language & Backend**: Python, Django (`6.1.4` installed), Django Templates.
- **Frontend**: HTML, CSS, Bootstrap 5.3.3 (CDN), limited JavaScript.
- **Database**: SQLite (`db.sqlite3`) for initial local & college demonstration.
- **ML Libraries**: `scikit-learn`, `pandas`, `numpy`, `scipy`, `joblib` (already installed in `venv`).
- **Forbidden without explicit owner approval**: React, Next.js, Node.js backend, Supabase, Redis, Celery.
- **Security**: Secrets (such as `DJANGO_SECRET_KEY`) stored in `.env` (never committed). Worker identity documents must never be exposed to unauthorized users.

## 4. Dual AI Collaboration Rules
- **Equal Partners**: ChatGPT and Google Antigravity work independently and equally, communicating through shared Markdown docs, Git commits, and owner reports.
- **Workflow**: Understand -> Plan -> Implement -> Test -> Review -> Document -> Synchronise.
- **Honesty**: Never claim features are built or tests pass without verifying actual source code and running tests.
- **Beginner-Friendly**: Explain technical concepts clearly, provide exact file paths and commands, and keep steps manageable for the project owner.
