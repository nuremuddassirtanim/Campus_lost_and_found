# AIUB Lost & Found Portal

A campus lost-and-found web app for AIUB. Students report lost or found items, browse a searchable feed, and claim items through a verification-and-approval process. It replaces scattered Facebook posts and the paper logbook at the security desk.

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-InnoDB-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![XAMPP](https://img.shields.io/badge/Runs%20on-XAMPP-FB7A24?logo=xampp&logoColor=white)

> Built as a course project for **CSC 3215: Web Technologies** at American International University-Bangladesh (AIUB).

## Table of Contents

- [About](#about)
- [Features](#features)
- [Screenshots](#screenshots)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database](#database)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [Security](#security)
- [Future Work](#future-work)
- [Author](#author)

---

## About

Losing an ID card, calculator or phone on campus is stressful, because you often need it for the very next class or exam. Right now, finding a lost item at a Bangladeshi university usually means:

- a **paper logbook** at the security office that nobody can search and that is only open during office hours,
- or an **unofficial Facebook group**, where posts get buried within hours and there is no way to filter by category or location.

Neither has a way to check who an item really belongs to.

This portal puts every lost and found report in **one searchable place**. Every report is **reviewed by an admin before it goes public**, and a claim is only approved after the claimant answers a **verification question** set by the person who reported the item.

## Features

### Guest (not logged in)
- Browse the public feed of lost and found items
- Search by title, description, location or reference ID (e.g. `LF-0001`)
- Filter by type (lost / found) and category, and sort by newest or oldest
- View full item details
- Register or log in to unlock student actions

### Student
- Register with full name, student ID and AIUB email
- Report a **lost** or **found** item with a title, category, location, description, an optional photo and a **verification question**
- Each report gets a reference ID (`LF-0001`, `LF-0002`, …) and waits for admin approval
- File a **claim** on an item by answering its verification question and leaving a contact
- **My Dashboard**: track your own reports and the status of your claims
- "Keep me logged in" option (14-day remember-me cookie)

### Admin (campus security desk)
- **Moderation dashboard** with queues of pending reports and pending claims
- Approve or reject new reports before they appear in the feed
- Review each claim next to the item's verification question and the claimant's answer, then approve or decline it
- Approving a claim automatically marks the item as **matched**
- Live counters: open items, returned items, pending reports and pending claims

**Item categories:** Electronics, ID & cards, Books & notes, Bags, Keys, Clothing, Other

## Screenshots

| Home feed (guest view) | Report an item |
|---|---|
| ![Home feed](docs/screenshots/home-feed.png) | ![Report form](docs/screenshots/report-form.png) |

| Item detail and claim | My Dashboard |
|---|---|
| ![Item detail](docs/screenshots/item-detail.png) | ![My dashboard](docs/screenshots/my-dashboard.png) |

| Student registration | Admin moderation |
|---|---|
| ![Register](docs/screenshots/register.png) | ![Admin moderation](docs/screenshots/admin-moderation.png) |

## How It Works

```mermaid
flowchart LR
    A[Student reports item] --> B{Admin review}
    B -- Reject --> R[Rejected]
    B -- Approve --> C[Listed in public feed]
    C --> D[Another student files a claim<br/>with verification answer + contact]
    D --> E{Admin checks answer}
    E -- Decline --> C
    E -- Approve --> F[Item marked as matched]
```

**Item statuses:** `pending` → `open` → `matched` → `returned` (or `rejected`)
**Claim statuses:** `pending` → `approved` / `declined`

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript (Fetch API) |
| Backend | PHP 8 with a small custom MVC framework (no external libraries) |
| Database | MySQL / MariaDB (InnoDB), accessed through PDO |
| Local server | XAMPP (Apache + MySQL), phpMyAdmin |

## Project Structure

```
Campus_lost_and_found/
├── app/
│   ├── config/
│   │   ├── config.sample.php   # copy to config.php and edit
│   │   └── config.php          # your local settings (git-ignored)
│   ├── controllers/            # Admin, Api, Auth, Home, Item
│   ├── core/                   # Config, Controller, Database, Router, Session
│   ├── models/                 # User, Item, Claim
│   └── views/                  # layout, auth, items, admin, 404
├── database/
│   └── schema.sql              # creates the database, tables and the admin row
├── docs/
│   └── screenshots/            # images used in this README
└── public/                     # the web root
    ├── index.php               # front controller + route list
    ├── setup.php               # one-time admin password setup (delete after use)
    ├── .htaccess               # sends all requests through index.php
    ├── css/style.css
    ├── js/app.js
    └── uploads/                # item photos
```

Every request goes through `public/index.php`. The `Router` matches the URL to a `Controller@method`. The controller calls a model for data and renders a view inside `layout.php`, or returns JSON for `/api/*` routes.

## Database

Four tables:

| Table | Purpose |
|---|---|
| `users` | Students and admins (name, student ID, email, bcrypt password hash, role) |
| `items` | Lost/found reports (reference ID, type, title, category, location, description, verification question, photo, status) |
| `claims` | Claims on items (answer, contact, status). One claim per user per item |
| `remember_tokens` | Hashed "keep me logged in" tokens with expiry |

![ER Diagram](docs/screenshots/er-diagram.png)

## Getting Started

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (PHP 8+, Apache, MySQL/MariaDB)
- Apache `mod_rewrite` enabled (it is on by default in XAMPP)

### Installation

1. **Clone the repo into XAMPP's `htdocs` folder.** Keep the folder name `Campus_lost_and_found`, because `public/.htaccess` expects it.
   ```bash
   cd /path/to/xampp/htdocs
   git clone https://github.com/nuremuddassirtanim/Campus_lost_and_found.git
   ```

2. **Start Apache and MySQL** from the XAMPP Control Panel.

3. **Create the database.** Open [phpMyAdmin](http://localhost/phpmyadmin), go to the **Import** tab and import `database/schema.sql`. It creates the `aiub_lostfound` database, all tables and an admin account.

4. **Configure (optional).** Copy `app/config/config.sample.php` to `app/config/config.php` and change the database settings if yours are not the XAMPP defaults (`root`, empty password). If `config.php` is missing, the app falls back to the sample file.

5. **Set the admin password.** Open this URL once:
   ```
   http://localhost/Campus_lost_and_found/public/setup.php?password=admin123
   ```
   Then **delete `public/setup.php`**. Leaving it there lets anyone reset the admin password.

6. **Open the app:**
   ```
   http://localhost/Campus_lost_and_found/public/
   ```

### Demo login

| Role | Email | Password |
|---|---|---|
| Admin | `admin@aiub.edu` | `admin123` (or whatever you set in step 5) |
| Student | Register a new account from the **Register** page | |

## API Endpoints

The frontend talks to the backend through JSON endpoints. All `POST` requests need a CSRF token.

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Create a student account |
| `POST` | `/api/auth/login` | Public | Log in (optional remember-me) |
| `POST` | `/logout` | Logged in | Log out and clear remember tokens |
| `GET` | `/api/items` | Public | Feed with `search`, `type`, `category` and `sort` filters |
| `POST` | `/api/items` | Student | Submit a lost/found report (with optional photo) |
| `POST` | `/api/claims` | Student | File a claim with answer and contact |
| `GET` | `/api/stats` | Public | Live counters for the feed |
| `POST` | `/api/admin/item-status` | Admin | Approve, reject or update an item's status |
| `POST` | `/api/admin/claim-status` | Admin | Approve or decline a claim |

## Security

- **Passwords** are hashed with bcrypt (`password_hash` / `password_verify`)
- **CSRF protection** on every form and `POST` request, compared with `hash_equals`
- **SQL injection** is prevented by using PDO prepared statements everywhere
- **XSS**: all user content is escaped with `htmlspecialchars` in the views
- **Remember-me** uses a selector/validator token, and only a SHA-256 hash of the validator is stored in the database
- **Photo uploads** accept only `jpg`, `jpeg`, `png` and `webp`, and files are saved under random names
- **Role checks**: student-only and admin-only routes are guarded on the server

## Future Work

- Automatic "possible match" suggestions between lost and found reports
- Profile page (view, edit and delete account)
- Analytics dashboard for admins (trends by category and location, recovery rate)
- Archive stale or spam listings, and force-close disputed or abandoned claims
- Email notifications when a report is approved or a claim is decided
- Deploy to a live server

## Author

**Nur E Muddassir Tanim**
CSE student, American International University-Bangladesh (AIUB)
GitHub: [@nuremuddassirtanim](https://github.com/nuremuddassirtanim)

Built for CSC 3215: Web Technologies, Summer 2025-26.
