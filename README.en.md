<div align="center">
  <a href="https://si-elearning-programming-production.up.railway.app">
    <img src="docs/assets/eforvm-banner.svg" alt="E-FORVM — Mobile-First Neo-Brutalist E-Learning & Programming Forum" width="100%">
  </a>

  <br><br>

  <a href="https://si-elearning-programming-production.up.railway.app">
    <img src="https://img.shields.io/badge/LIVE_DEMO-RAILWAY_ONLINE-22C55E?style=for-the-badge&logo=railway&logoColor=white&labelColor=18181B" alt="Live Demo on Railway">
  </a>
  <a href="https://github.com/hilalglitchly/SI_E-Learning_Programming/actions/workflows/tests.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/hilalglitchly/SI_E-Learning_Programming/tests.yml?style=for-the-badge&label=CI%20TESTS&labelColor=18181B&logo=githubactions&logoColor=white" alt="CI Tests">
  </a>
  <img src="https://img.shields.io/badge/LARAVEL-12.x-DC2626?style=for-the-badge&logo=laravel&logoColor=white&labelColor=18181B" alt="Laravel 12">
  <img src="https://img.shields.io/badge/PHP-8.3+-6366F1?style=for-the-badge&logo=php&logoColor=white&labelColor=18181B" alt="PHP 8.3+">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/LICENSE-MIT-FFD700?style=for-the-badge&labelColor=18181B" alt="MIT License">
  </a>

  <br>

  <a href="https://github.com/hilalglitchly/SI_E-Learning_Programming/stargazers">
    <img src="https://img.shields.io/github/stars/hilalglitchly/SI_E-Learning_Programming?style=for-the-badge&color=38BDF8&labelColor=18181B&logo=github" alt="GitHub Stars">
  </a>
  <a href="https://github.com/hilalglitchly/SI_E-Learning_Programming/commits/main">
    <img src="https://img.shields.io/github/last-commit/hilalglitchly/SI_E-Learning_Programming?style=for-the-badge&color=A855F7&labelColor=18181B&logo=git&logoColor=white" alt="Last Commit">
  </a>
  <img src="https://img.shields.io/badge/PWA-INSTALLABLE-10B981?style=for-the-badge&logo=pwa&logoColor=white&labelColor=18181B" alt="PWA Ready">
  <img src="https://img.shields.io/badge/PAYMENT-MIDTRANS_SNAP-0284C7?style=for-the-badge&labelColor=18181B" alt="Midtrans Snap">
  <img src="https://img.shields.io/badge/DATABASE-TIDB_%2F_MYSQL-F97316?style=for-the-badge&logo=mysql&logoColor=white&labelColor=18181B" alt="TiDB Cloud / MySQL">

  <p>
    <strong>🌐 Language:</strong> <a href="README.md">🇮🇩 Indonesia</a> &nbsp;|&nbsp; <strong>🇺🇸 English</strong>
  </p>

  <p>
    <a href="https://si-elearning-programming-production.up.railway.app"><strong>Open Live Demo</strong></a>
    &nbsp;&bull;&nbsp;
    <a href="docs/SRS_E-FORVM.pdf"><strong>SRS Document (PDF)</strong></a>
    &nbsp;&bull;&nbsp;
    <a href="#academic-coursework-information">Coursework Info</a>
    &nbsp;&bull;&nbsp;
    <a href="#core-features">Core Features</a>
    &nbsp;&bull;&nbsp;
    <a href="#architecture--database-design">Architecture &amp; ERD</a>
    &nbsp;&bull;&nbsp;
    <a href="#local-installation">Local Setup</a>
    &nbsp;&bull;&nbsp;
    <a href="#demo-accounts">Demo Accounts</a>
  </p>
</div>

---

## THE COMPLETE NEO-BRUTALIST E-LEARNING &amp; PROGRAMMING FORUM

**E-FORVM** (*SI E-Learning Programming*) is a **Full-Stack Laravel 12 (MVC)** programming education platform that combines a **multi-role Learning Management System (LMS)**, a **Reddit-style community discussion forum**, **Pro subscription payments integrated with Midtrans Snap**, and a **mobile-first Progressive Web App (PWA)** experience styled in **Neo-Brutalism** (supporting Light &amp; Dark Mode without FOUC).

This application is production-ready for Docker container deployment on **Railway (SEA Singapore Region)** with **TiDB Cloud / MySQL 8**, layered security hardening, and **29 automated PHPUnit tests (367 assertions)**.

---

## ACADEMIC COURSEWORK INFORMATION

This repository was developed as the **Final Semester Project (UAS)** for the **Software Engineering Project (*Proyek Perangkat Lunak*)** course, **Information Systems** Department, **Universitas Lancang Kuning**.

| Item | Details |
| :--- | :--- |
| **Course** | Proyek Perangkat Lunak (Software Engineering Project) |
| **Lecturer** | Edi Purwanto, M.Kom |
| **Department / University** | Information Systems — Universitas Lancang Kuning |
| **Development Team (Group 1)** | Muhamad Hilal Akram, Royharto Bonifasuis, Pardiansyah Putra, Reyhan Alfajri, Raihan Afif, Risky Saputra |
| **SRS Specification (PDF)** | [`docs/SRS_E-FORVM.pdf`](docs/SRS_E-FORVM.pdf) (IEEE 830 Standard, UML, ERD, &amp; RTM) |

---

## CORE FEATURES

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>LMS &amp; Interactive Classroom</h3>
      <ul>
        <li><strong>30+ Programming Courses</strong> (Free &amp; Pro) with self-enrollment and student progress tracking.</li>
        <li><strong>Learning Materials &amp; Video Embeds</strong> supporting private file attachments + safe YouTube/Vimeo embeds.</li>
        <li><strong>Assignments &amp; Grading</strong> with private file submissions, deadlines, numeric scores, and instructor feedback.</li>
        <li><strong>Timed Quiz Engine</strong> with <em>server-side</em> duration validation, double-submit protection, and auto-grading.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>E-FORVM Forum (Reddit-Style Mobile)</h3>
      <ul>
        <li><strong>3-Column Desktop &amp; Reddit-Style Mobile</strong> featuring edge-to-edge feed cards and bottom pill action bars (<code>▲ score ▼</code>, replies, bookmark, share).</li>
        <li><strong>Comprehensive Filtering</strong> by <em>Hot</em>, <em>New</em>, <em>Top</em>, <em>Unsolved</em>, <em>Saved</em>, post type, and <code>#tag</code> strip.</li>
        <li><strong>Rich Editor &amp; Code Blocks</strong> powered by Quill.js + Highlight.js with allowlist HTML sanitization.</li>
        <li><strong>Best Solution Marking</strong> by question owner/Admin + Top Contributors leaderboard.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Pro Subscription &amp; Midtrans Snap</h3>
      <ul>
        <li><strong>Midtrans Snap Checkout</strong> (QRIS, Virtual Account, E-Wallet, Cards) with parallel-checkout row locking.</li>
        <li><strong>Automated Webhook</strong> at <code>/api/midtrans/webhook</code> with <strong>SHA-512</strong> signature verification &amp; idempotent <code>gross_amount</code> validation.</li>
        <li><strong>Core API Sync &amp; Cancellation</strong> directly from the Student view or Admin panel.</li>
        <li><strong>Printable Invoices</strong>, dynamic package pricing management, and Pro financial summaries for Leadership.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Mobile-First PWA, Security &amp; Performance</h3>
      <ul>
        <li><strong>Installable PWA</strong> (<code>manifest.webmanifest</code>, Service Worker <code>sw.js</code>, <code>offline.html</code> fallback).</li>
        <li><strong>Dedicated Mobile App Shell</strong>: Profile &amp; Notification App Header, Bottom Navigation Bar, native-style Account Menu, &amp; Pull-to-Refresh.</li>
        <li><strong>Speed Optimizations</strong>: Cross-Document View Transitions, Speculation Rules prefetch, Cookie Sessions, File Cache + auto-invalidation, &amp; Apache Gzip.</li>
        <li><strong>Production Security</strong>: CSP, HSTS, Rate Limiting, authorized private file streaming, signed-URL email verification, &amp; password reset.</li>
      </ul>
    </td>
  </tr>
</table>

---

## MULTI-ROLE ACCESS MATRIX

| Role | Dashboard &amp; Courses | Assignments &amp; Quizzes | E-FORVM Forum | Pro Subscription &amp; Reports |
| :--- | :--- | :--- | :--- | :--- |
| **Student (Murid)** | Enroll in courses, access materials &amp; track progress | Submit assignments, take timed quizzes | Create posts, reply, vote, bookmark, mark solution | Upgrade Pro via Midtrans, view/print invoices |
| **Instructor (Pengajar)** | Manage assigned courses, upload materials &amp; videos | Create assignments &amp; quizzes, manage question bank, grade | Participate in discussions, pin announcements | — |
| **Admin** | Full CRUD for users &amp; courses (Free/Pro) | Full moderation of materials, assignments &amp; quizzes | Full moderation (edit/delete posts &amp; replies) | Manage Pro packages &amp; Midtrans transactions, webhook panel, system reports |
| **Executive (Pimpinan)** | Monitor academic statistics &amp; course summaries | Read-only progress monitoring | Participate in forum discussions | Pro financial summary &amp; printable recapitulation reports |

---

## ARCHITECTURE &amp; DATABASE DESIGN

<table>
  <tr>
    <td width="50%" align="center">
      <strong>System Architecture</strong><br><br>
      <a href="docs/diagrams/arsitektur_sistem.png">
        <img src="docs/diagrams/arsitektur_sistem.png" alt="E-FORVM System Architecture" width="100%">
      </a>
    </td>
    <td width="50%" align="center">
      <strong>E-Learning Module ERD</strong><br><br>
      <a href="docs/diagrams/erd_elearning.png">
        <img src="docs/diagrams/erd_elearning.png" alt="E-Learning ERD" width="100%">
      </a>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <strong>Forum Module ERD (E-FORVM)</strong><br><br>
      <a href="docs/diagrams/erd_forum.png">
        <img src="docs/diagrams/erd_forum.png" alt="E-FORVM Forum ERD" width="72%">
      </a>
    </td>
  </tr>
</table>

---

## LOCAL INSTALLATION

### Prerequisites
- **PHP 8.2 / 8.3+** (extensions: `pdo_mysql`, `pdo_sqlite`, `mbstring`, `intl`, `gd`, `zip`, `bcmath`)
- **Composer 2.x**
- **MySQL 8 / MariaDB / TiDB** (Laragon recommended on Windows)

### Quick Start
```bash
# 1. Clone repository
git clone https://github.com/hilalglitchly/SI_E-Learning_Programming.git
cd SI_E-Learning_Programming

# 2. Install PHP dependencies
composer install

# 3. Copy environment config & generate APP_KEY
cp .env.example .env
php artisan key:generate

# 4. Configure DB credentials in .env (db_elearning_laravel), then migrate & seed demo data
php artisan migrate --seed

# 5. Start local development server
php artisan serve
```

Open the app at **`http://127.0.0.1:8000`**.

### Running Automated Tests (PHPUnit)
The test suite runs in isolation using SQLite `:memory:` (**29 tests, 367 assertions**):

```bash
php -d extension=pdo_sqlite vendor/bin/phpunit
```

---

## DEMO ACCOUNTS

<details>
<summary><strong>Click to view demo accounts from <code>DatabaseSeeder</code> (Password: <code>password123</code>)</strong></summary>

<br>

All demo accounts below come with verified emails and share the default password: **`password123`**

| Role | Username | Name | Primary Permissions |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin` | Administrator Sistem | Manage all users, courses, Midtrans transactions, Pro packages, &amp; reports |
| **Executive (Pimpinan)** | `pimpinan` | Pimpinan Institusi | Academic summary dashboard &amp; Pro subscription revenue overview |
| **Instructor (Pengajar)** | `dosen_rina` | Rina Wijaya, M.T. | Manage courses, materials/videos, assignments, grading, &amp; quizzes |
| **Student (Murid)** | `student_adit` | Adit Pratama | Enroll in courses, submit assignments, take quizzes, E-FORVM forum, &amp; Pro checkout |

</details>

---

## PRODUCTION DEPLOYMENT (RAILWAY + TIDB CLOUD)

<details>
<summary><strong>Click to view Environment Variables &amp; Midtrans Webhook guide</strong></summary>

<br>

This repository includes a [`Dockerfile`](Dockerfile) (PHP 8.3 Apache + OPcache + `mod_deflate`/`mod_expires`) and [`docker/render-start.sh`](docker/render-start.sh) that automatically run Laravel cache optimizations and database migrations on container startup.

1. **Deploy Region:** Choose **Southeast Asia (Singapore)** in Railway Settings to co-locate with TiDB Cloud Serverless Singapore.
2. **Primary Environment Variables on Railway:**
   ```env
   APP_NAME="E-FORVM"
   APP_ENV=production
   APP_DEBUG=false
   APP_KEY=base64:...
   APP_URL=https://si-elearning-programming-production.up.railway.app
   CORS_ALLOWED_ORIGINS=https://si-elearning-programming-production.up.railway.app
   TRUSTED_PROXIES=*
   LOG_CHANNEL=stderr
   SESSION_DRIVER=cookie
   SESSION_SECURE_COOKIE=true
   CACHE_STORE=file
   DB_CONNECTION=mysql
   DB_HOST=<tidb-cloud-host>
   DB_PORT=4000
   DB_DATABASE=db_elearning_laravel
   DB_USERNAME=<tidb-user>
   DB_PASSWORD=<tidb-password>
   MYSQL_ATTR_SSL_CA=/etc/ssl/certs/ca-certificates.crt
   MIDTRANS_SERVER_KEY=<midtrans-server-key>
   MIDTRANS_CLIENT_KEY=<midtrans-client-key>
   MIDTRANS_IS_PRODUCTION=false
   RUN_MIGRATIONS=true
   RUN_SEED_ONCE=true
   ```
3. **Midtrans Webhook Configuration:**
   Go to **Midtrans Dashboard → Settings → Configuration → Payment Notification URL**, and set:
   ```text
   https://si-elearning-programming-production.up.railway.app/api/midtrans/webhook
   ```
   *(Admins can also check configuration status and copy the webhook URL in 1 click via `/admin/langganan`.)*

</details>

---

## DIRECTORY STRUCTURE

<details>
<summary><strong>Click to view project directory summary</strong></summary>

```text
SI_E-Learning_Programming/
├── .github/workflows/       # GitHub Actions CI (PHPUnit + Blade compile check)
├── app/
│   ├── Helpers/             # HTML sanitization, code preview, video embed, timeAgo
│   ├── Http/
│   │   ├── Controllers/     # Auth, Dashboard, Kelas, Tugas, Kuis, Forum, Langganan, Admin, Laporan
│   │   └── Middleware/      # RoleMiddleware, SecurityHeaders (CSP & HSTS)
│   └── Models/              # Eloquent models + auto-invalidation hooks
├── config/                  # Session (cookie), Cache (file), Midtrans services
├── database/
│   ├── migrations/          # LMS, Forum, Midtrans Subscription schemas, & indexes
│   └── seeders/             # 34 users, 30 courses, materials, assignments, quizzes, demo forum
├── docker/                  # Production startup script (render-start.sh)
├── docs/                    # Repo banner, architecture & ERD diagrams, & SRS_E-FORVM.pdf
├── public/                  # CSS (style.css, forum.css), JS, PWA manifest, sw.js
├── resources/views/         # Blade layouts, partials, LMS, Forum, Profile, Admin
├── routes/                  # web.php & api.php (/api/midtrans/webhook)
└── tests/Feature/           # 29 feature & security tests (PHPUnit 11)
```

</details>

---

<div align="center">
  <p>
    Built with <strong>Laravel 12</strong> &bull;
    <a href="https://github.com/hilalglitchly/SI_E-Learning_Programming/graphs/contributors">Contributors</a> &bull;
    <a href="LICENSE">MIT License</a>
  </p>
</div>
