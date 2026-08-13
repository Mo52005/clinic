# Clinic Management System — Complete Setup Guide (Windows)

**Written for someone who has never programmed before.**
Follow the steps in order. Do not skip any step. Every command you need to type is
in a grey box — type it exactly, then press **Enter**.

---

## Table of contents

1. [What you have been given](#1-what-you-have-been-given)
2. [Install the software (one time only)](#2-install-the-software-one-time-only)
3. [Put the project in the right place](#3-put-the-project-in-the-right-place)
4. [Install the project's building blocks](#4-install-the-projects-building-blocks)
5. [Create the settings file](#5-create-the-settings-file)
6. [Create the database](#6-create-the-database)
7. [Connect the uploaded-files folder](#7-connect-the-uploaded-files-folder)
8. [Run the project](#8-run-the-project)
9. [Login accounts](#9-login-accounts)
10. [Test that everything works](#10-test-that-everything-works)
11. [Troubleshooting — when something goes wrong](#11-troubleshooting--when-something-goes-wrong)
12. [How to start the project again tomorrow](#12-how-to-start-the-project-again-tomorrow)
13. [Where everything lives (project map)](#13-where-everything-lives-project-map)

---

## 1. What you have been given

Inside the folder `Clinic_System v0` there is:

```
Clinic_System v0/
├── SETUP-GUIDE.md          ← this file
└── Clinic-System/          ← the whole project (frontend + backend + database)
    ├── app/                    the "brain" — models, controllers, security guards
    ├── bootstrap/              start-up files (do not touch)
    ├── config/                 settings files
    ├── database/
    │   ├── migrations/         the instructions that build the 13 database tables
    │   ├── seeders/            the code that fills the database with demo data
    │   └── clinic_system.sql   ← a ready-made database you can import in one click
    ├── public/                 the folder the browser is allowed to see
    │   ├── css/style.css       your original stylesheet
    │   ├── js/script.js        the browser-side JavaScript
    │   └── index.php           the single front door of the whole website
    ├── resources/views/        ← YOUR 25 HTML PAGES, now connected to real data
    ├── routes/web.php          the list of every address the website answers
    ├── storage/                uploaded files and logs
    ├── .env                    your personal settings (database name, password…)
    └── composer.json           the list of ready-made libraries the project uses
```

**Important:** your original HTML pages were not thrown away. Each one became a
`.blade.php` file inside `resources/views/`. The design, the CSS classes and the
Bootstrap layout are the same — the difference is that the tables and numbers now
come from the database instead of being typed into the page by hand.

---

## 2. Install the software (one time only)

You need four programs. Install them in this order.

### 2.1 — XAMPP (gives you MySQL, phpMyAdmin and PHP)

1. Go to **https://www.apachefriends.org**
2. Download **XAMPP for Windows** — you need the version with **PHP 8.2 or newer**.
   The version number is written on the download button, for example
   *"XAMPP for Windows 8.2.12"*. **Do not download a PHP 7 or PHP 8.0/8.1 version** —
   this project will not start on those.
3. Run the installer.
   - If Windows shows a warning about *User Account Control*, click **Yes**.
   - When it asks which components to install, leave everything ticked.
   - Install it to the default folder: `C:\xampp`
4. When it finishes, tick **"Do you want to start the Control Panel now?"** and click Finish.

**Now start the two services you need:**

In the XAMPP Control Panel window, click **Start** next to:

- **Apache**
- **MySQL**

Both should turn **green**. If MySQL does not turn green, jump to
[Troubleshooting → MySQL will not start](#mysql-will-not-start).

> **Leave the XAMPP Control Panel open.** MySQL must be running the whole time you
> use the project.

**Check phpMyAdmin works:** open your browser and go to

```
http://localhost/phpmyadmin
```

You should see the phpMyAdmin page. If you do, XAMPP is working.

---

### 2.2 — Tell Windows where PHP is (the PATH)

XAMPP installs PHP, but Windows does not know where it is yet. We have to tell it.

1. Press the **Windows key**, type `environment` and click
   **"Edit the system environment variables"**.
2. Click the **Environment Variables…** button at the bottom.
3. In the **bottom box** (*System variables*), scroll to find the row named **Path**.
   Click it once to select it, then click **Edit…**
4. Click **New** and type exactly:

```
C:\xampp\php
```

5. Click **OK**, **OK**, **OK** to close all three windows.
6. **Close every Command Prompt / PowerShell window that is open.** The change only
   applies to windows opened *after* this.

**Check it worked:**

Press **Windows key + R**, type `cmd`, press Enter. In the black window type:

```bash
php -v
```

You should see something like:

```
PHP 8.2.12 (cli) (built: ...)
```

If instead you see *"'php' is not recognized…"*, go to
[Troubleshooting → php is not recognized](#php-is-not-recognized).

---

### 2.3 — Composer (downloads the ready-made libraries the project needs)

1. Go to **https://getcomposer.org/download/**
2. Download **Composer-Setup.exe** and run it.
3. Choose **Install for all users** if asked.
4. When it asks for the **PHP command-line executable**, it should already show
   `C:\xampp\php\php.exe`. If not, click Browse and pick that file.
5. Click **Next** through the rest. Do **not** tick the proxy option.
6. Click **Install**, then **Finish**.

**Check it worked** — open a **new** Command Prompt and type:

```bash
composer -V
```

You should see something like `Composer version 2.7.x`.

---

### 2.4 — Visual Studio Code (to look at and edit the files)

1. Go to **https://code.visualstudio.com** and download for Windows.
2. Run the installer. On the *"Select Additional Tasks"* screen, **tick**:
   - *Add "Open with Code" action to Windows Explorer directory context menu*
   - *Add to PATH*
3. Finish the installation.

**Recommended extensions** (optional but helpful). Open VS Code, click the
squares icon on the left (Extensions), search for and install:

- **PHP Intelephense**
- **Laravel Blade Snippets**

---

## 3. Put the project in the right place

1. Copy the folder **`Clinic-System`** to this exact location:

```
C:\xampp\htdocs\Clinic-System
```

So you end up with `C:\xampp\htdocs\Clinic-System\app`,
`C:\xampp\htdocs\Clinic-System\public`, and so on.

> Why here? It is the standard place for web projects in XAMPP, and it avoids
> problems with spaces in folder names.

2. Open the folder in VS Code: right-click on the `Clinic-System` folder →
   **Open with Code**.

3. **Open a terminal inside VS Code** — this is where you will type all commands:
   from the top menu choose **Terminal → New Terminal**.
   A panel opens at the bottom. The line should already end with
   `...\Clinic-System>`.

> If you prefer a normal Command Prompt instead: press **Windows + R**, type `cmd`,
> press Enter, then type `cd C:\xampp\htdocs\Clinic-System` and press Enter.
> Every command below works in either one.

---

## 4. Install the project's building blocks

The project uses Laravel, a large collection of ready-made code. That code is not
included in the folder (it is 60+ MB and is always downloaded fresh). Composer
will fetch it for you.

In the terminal, type:

```bash
composer install
```

Press Enter and **wait**. This downloads about 60 MB and takes **2 to 5 minutes**
on a normal connection. You will see many lines like `- Installing laravel/framework…`.

When it finishes you should see something ending with:

```
Package manifest generated successfully.
```

A new folder called **`vendor`** now exists inside your project. That is normal
and correct — never delete it.

> **If you see errors here**, jump to
> [Troubleshooting → composer install fails](#composer-install-fails).

---

## 5. Create the settings file

The file `.env` holds your personal settings — the database name, the password,
and a secret key. A ready-made `.env` is already included in the project, so you
only need to generate the secret key.

Type:

```bash
php artisan key:generate
```

You should see:

```
INFO  Application key set successfully.
```

> **If the `.env` file is missing** (some ways of copying folders skip files that
> start with a dot), create it first by typing:
> ```bash
> copy .env.example .env
> ```
> and then run `php artisan key:generate` again.

---

## 6. Create the database

You have **two ways** to do this. **Way A is faster and gives you demo data
immediately** — use it unless your instructor asks you to demonstrate migrations.

### Way A — Import the ready-made database (recommended)

1. Make sure **MySQL is green** in the XAMPP Control Panel.
2. Open **http://localhost/phpmyadmin** in your browser.
3. In the left column click **New**.
4. In *Database name* type exactly:

```
clinic_system
```

5. In the dropdown next to it choose **utf8mb4_unicode_ci**.
6. Click **Create**.
7. In the left column, **click on `clinic_system`** to select it.
   (This is important — the tabs at the top must belong to this database.)
8. Click the **Import** tab at the top.
9. Click **Choose File** and select:

```
C:\xampp\htdocs\Clinic-System\database\clinic_system.sql
```

10. Scroll to the bottom and click **Go** (or **Import**).

After a few seconds you should see a green message:
*"Import has been successfully finished"*.

In the left column, click `clinic_system` — you should now see **13 tables**:
`activity_logs`, `analyses`, `appointments`, `departments`, `doctor_schedules`,
`doctors`, `medical_files`, `medicine_prescription`, `medicines`, `migrations`,
`password_reset_tokens`, `patients`, `prescriptions`, `users`.

The database already contains **40 users, 12 doctors, 25 patients, ~167 appointments
and ~91 prescriptions**.

---

### Way B — Let Laravel build the database itself

Use this if you want to show your instructor that migrations and seeders work.

1. In phpMyAdmin, create an **empty** database called `clinic_system` (steps 2–6 above).
   Do **not** import anything.
2. In the VS Code terminal type:

```bash
php artisan migrate
```

You should see a list of green `DONE` lines, one per table.

3. Then fill it with demo data:

```bash
php artisan db:seed
```

This prints the test accounts when it finishes.

> **To start completely fresh at any time** (this deletes everything and rebuilds it):
> ```bash
> php artisan migrate:fresh --seed
> ```

---

## 7. Connect the uploaded-files folder

Uploaded files (analyses, x-rays) are stored outside the public folder for safety.
This command creates the shortcut that lets the browser see them:

```bash
php artisan storage:link
```

You should see: `INFO  The [public/storage] link has been connected…`

> **If this command fails** with a permission or symlink error, **do not worry** —
> the project has a built-in backup that serves the files anyway. You can simply
> continue to the next step.

---

## 8. Run the project

In the VS Code terminal type:

```bash
php artisan serve
```

You will see:

```
INFO  Server running on [http://127.0.0.1:8000].

Press Ctrl+C to stop the server
```

**Now open your browser and go to:**

```
http://localhost:8000
```

You should see the **Clinic System login page**.

> **Keep this terminal window open.** The moment you close it or press `Ctrl+C`,
> the website stops working. To use the terminal for something else, open a
> *second* terminal in VS Code with the **+** button.

---

## 9. Login accounts

The password for **every** account is:

```
password123
```

| Role | Email | What you can do |
|---|---|---|
| **Admin** | `admin@clinic.com` | Everything: doctors, departments, patients, appointments, medicines, statistics |
| **Doctor** | `mohamed@clinic.com` | See your appointments, accept/reject, write diagnosis and prescriptions, upload files |
| **Reception** | `reception@clinic.com` | Register patients, create/reschedule/cancel appointments |
| **Patient** | `ahmed@clinic.com` | Book appointments, cancel, read prescriptions, upload analyses |

Other doctor accounts: `sara@clinic.com`, `ahmed.d@clinic.com`, `youssef@clinic.com`,
`nada@clinic.com`, `khaled@clinic.com`, `mariam@clinic.com`, `tarek@clinic.com`,
`laila@clinic.com`, `omar@clinic.com`, `heba@clinic.com`, `amr@clinic.com`.

Other patient accounts: `sara.p@clinic.com`, `omar.p@clinic.com`, `mona@clinic.com`,
`kareem@clinic.com`, and 20 more.

> The **"Login As"** dropdown on the login page is optional. Leave it on
> *"Detect automatically"* and the system sends you to the right dashboard by itself.

---

## 10. Test that everything works

Do this once, in order. It walks through the entire system and proves every part
works. This is also exactly what your instructor will check.

### Test 1 — Security (authorization)

1. Log in as the **patient** (`ahmed@clinic.com`).
2. In the browser address bar, manually type `http://localhost:8000/admin/dashboard`
   and press Enter.
3. ✅ You should see a **403 Access Forbidden** page — not the admin dashboard.
4. Log out. Now type `http://localhost:8000/doctor/dashboard` without logging in.
5. ✅ You should be sent back to the **login page**.

### Test 2 — The full clinic workflow

1. **Log in as the patient** `ahmed@clinic.com`.
2. Click **Book Appointment** in the left menu.
3. Choose a department (the doctor list filters automatically), pick a doctor,
   choose **tomorrow's date** and a time, write a reason, click **Book Appointment**.
4. ✅ A green message appears and the appointment shows as **Pending** under
   *My Appointments*.
5. **Log out**, and **log in as the doctor you chose** (e.g. `mohamed@clinic.com`).
6. Click **My Appointments**. Find the new request and click **Accept**.
7. ✅ The status changes to **Accepted**.
8. Click **Diagnosis** next to it, write something like `Influenza`, click
   **Save Diagnosis**.
9. You are taken to the **Prescription** page. Choose a medicine, fill in dosage
   (`500mg`), frequency (`3x daily`) and duration (`5 days`).
   Click **Add Medicine** to add a second one if you like. Click **Save Prescription**.
10. ✅ The appointment status becomes **Completed**.
11. **Log out**, **log in as the patient again**.
12. Click **My Prescriptions**.
13. ✅ You can see the diagnosis, the medicines, the dosage and the instructions.

### Test 3 — File upload

1. Still logged in as the patient, click **My Analysis**.
2. Give it a title, pick a type, choose any PDF or image from your computer,
   click **Upload File**.
3. ✅ It appears in the table on the right. Click the eye icon — the file opens.
4. Log in as that patient's doctor → **My Appointments** → open the appointment.
5. ✅ The uploaded analysis is listed at the bottom of the page.

### Test 4 — Validation

1. Log in as **admin**, go to **Medicines**, click **Add Medicine**.
2. Type a name that already exists, for example `Panadol`, and submit.
3. ✅ A red error appears: *"This medicine already exists in the catalogue."*
4. Try to register a new account at `http://localhost:8000/register` with a
   password of only 3 characters.
5. ✅ Red error: *"The password must be at least 8 characters."*

### Test 5 — Soft delete and restore

1. Log in as **admin** → **Medicines**.
2. Delete any medicine (trash icon), confirm.
3. ✅ It disappears from the list and a green message appears.
4. Click the **Deleted** button above the table.
5. ✅ The medicine is there. Click **Restore**.
6. Click **Active** — it is back.
7. Open phpMyAdmin → `clinic_system` → `medicines` table. ✅ The row was never
   actually deleted; only the `deleted_at` column changed.

### Test 6 — Dashboard statistics

1. Log in as **admin**. Note the number on the **Patients** card.
2. Open phpMyAdmin → `clinic_system` → `patients` table and look at the row count.
3. ✅ The two numbers are the same.

### Test 7 — Business rules

1. As **reception** (`reception@clinic.com`) → **Appointments**.
2. Find an appointment whose status is **Completed**.
3. ✅ It has **no** edit or cancel button — a completed medical record cannot be
   changed. This is the rule from the requirements document.

---

## 11. Troubleshooting — when something goes wrong

### `php` is not recognized

Windows cannot find PHP.
- Re-do step **2.2** carefully — the PATH entry must be exactly `C:\xampp\php`
  (no `\bin`, no trailing backslash).
- You **must close and reopen** the terminal (or VS Code entirely) after changing the PATH.

### `composer` is not recognized

Reinstall Composer (step 2.3), then close and reopen the terminal.

### `composer install` fails

- **`Your requirements could not be resolved… php >= 8.2`**
  Your XAMPP has an old PHP. Check with `php -v`. If it is below 8.2, download a
  newer XAMPP (step 2.1) and install it.
- **`ext-zip is missing` / `ext-fileinfo is missing`**
  Open `C:\xampp\php\php.ini` in VS Code, press `Ctrl+F` and search for the line
  `;extension=zip` (or `;extension=fileinfo`). Delete the leading semicolon `;`
  so it reads `extension=zip`. Save the file, restart Apache in XAMPP, and run
  `composer install` again.
- **Download errors / timeouts** — check your internet connection and run the
  command again. Composer resumes where it stopped.

### MySQL will not start

Usually another program is already using port 3306.
- If you have ever installed **MySQL Server**, **MySQL Workbench** or **WAMP**,
  open the Windows **Services** app (Windows key → type `services`), find any
  service starting with **MySQL**, right-click → **Stop**.
- Then click **Start** next to MySQL in the XAMPP Control Panel again.

### Apache will not start

Something else is using port 80 — usually **Skype** or **IIS**.
- In XAMPP Control Panel click **Config** next to Apache → **httpd.conf**.
  Change `Listen 80` to `Listen 8080` and `ServerName localhost:80` to
  `ServerName localhost:8080`. Save and start Apache again.
- This does not affect `php artisan serve`, which uses port 8000 — you can also
  simply ignore Apache and only run MySQL.

### `SQLSTATE[HY000] [1049] Unknown database 'clinic_system'`

The database does not exist. Go back to [step 6](#6-create-the-database) and
create it in phpMyAdmin.

### `SQLSTATE[HY000] [2002] No connection could be made…`

MySQL is not running. Open the XAMPP Control Panel and click **Start** next to MySQL.

### `SQLSTATE[HY000] [1045] Access denied for user 'root'@'localhost'`

Your MySQL has a password but the project thinks it does not.
Open the `.env` file in VS Code and put your password after `DB_PASSWORD=`, like:

```
DB_PASSWORD=mypassword
```

Save, then run `php artisan config:clear` and start the server again.

### `No application encryption key has been specified`

You skipped step 5. Run:

```bash
php artisan key:generate
```

### The page has no colours / the design is broken

The stylesheet is not loading.
- Make sure you opened `http://localhost:8000` (with the port), not
  `http://localhost/Clinic-System`.
- Press `Ctrl + F5` in the browser to force a fresh reload.

### `419 | Page Expired` when submitting a form

Your session timed out. Log in again. If it keeps happening, run:

```bash
php artisan config:clear
php artisan cache:clear
```

### Uploaded files show "404 Not Found" when clicked

Run `php artisan storage:link`. If that command errors, the built-in backup route
handles it — but make sure you restarted the server (`Ctrl+C`, then
`php artisan serve` again) after running the command.

### `Class "App\Models\..." not found` or other strange errors

Refresh Composer's index:

```bash
composer dump-autoload
php artisan optimize:clear
```

### The port 8000 is already in use

Run the server on a different port:

```bash
php artisan serve --port=8001
```

Then open `http://localhost:8001`.

### Nothing above helps

Look at the last 30 lines of the log file:
`C:\xampp\htdocs\Clinic-System\storage\logs\laravel.log`.
The **first** line of the newest error block tells you what actually went wrong.

---

## 12. How to start the project again tomorrow

Every time you want to work on or show the project, do these **three** things:

1. Open the **XAMPP Control Panel** → click **Start** next to **MySQL**.
   (Apache is only needed if you want to use phpMyAdmin.)
2. Open the project folder in VS Code → **Terminal → New Terminal** → type:

```bash
php artisan serve
```

3. Open `http://localhost:8000` in your browser.

That's it. You never need to run `composer install`, `key:generate` or the
database import again.

---

## 13. Where everything lives (project map)

If your instructor asks *"where is X?"*, this table has the answer.

| What | Where |
|---|---|
| The 13 database tables (their definitions) | `database/migrations/` |
| The demo data code | `database/seeders/` |
| The ready-made database file | `database/clinic_system.sql` |
| The models (one per table) | `app/Models/` |
| The controllers (the business logic) | `app/Http/Controllers/` |
| The four security guards (middleware) | `app/Http/Middleware/` |
| The list of every web address | `routes/web.php` |
| The pages you see (your HTML, now dynamic) | `resources/views/` |
| The left menu (built per role) | `resources/views/partials/sidebar.blade.php` |
| The shared page frame | `resources/views/layouts/app.blade.php` |
| Error pages (403 / 404 / 500) | `resources/views/errors/` |
| Your stylesheet | `public/css/style.css` |
| Your JavaScript | `public/js/script.js` |
| Uploaded files | `storage/app/public/` |
| Database name, password, settings | `.env` |
| Upload size limit and time slots | `config/clinic.php` |

### Which page came from which of your HTML files

| Your original file | Became |
|---|---|
| `login.html` | `resources/views/auth/login.blade.php` |
| `register.html` | `resources/views/auth/register.blade.php` |
| `admin/Dashboard.html` | `resources/views/admin/dashboard.blade.php` |
| `admin/doctors.html` | `resources/views/admin/doctors.blade.php` |
| `admin/departments.html` | `resources/views/admin/departments.blade.php` |
| `admin/patients.html` | `resources/views/admin/patients.blade.php` |
| `admin/appointments.html` | `resources/views/admin/appointments.blade.php` |
| `admin/medicines.html` | `resources/views/admin/medicines.blade.php` |
| `admin/pages/settings.html` | `resources/views/admin/settings.blade.php` |
| `doctor/dashboard.html` | `resources/views/doctor/dashboard.blade.php` |
| `doctor/appointments.html` | `resources/views/doctor/appointments.blade.php` |
| `doctor/patients.html` | `resources/views/doctor/patients.blade.php` |
| `doctor/diagnosis.html` | `resources/views/doctor/diagnosis.blade.php` |
| `doctor/prescription.html` | `resources/views/doctor/prescription.blade.php` |
| `doctor/files.html` | `resources/views/doctor/files.blade.php` |
| `doctor/profile.html` | `resources/views/doctor/profile.blade.php` |
| `patient/dashboard.html` | `resources/views/patient/dashboard.blade.php` |
| `patient/book-appointment.html` | `resources/views/patient/book-appointment.blade.php` |
| `patient/appointments.html` | `resources/views/patient/appointments.blade.php` |
| `patient/prescriptions.html` | `resources/views/patient/prescriptions.blade.php` |
| `patient/analysis.html` | `resources/views/patient/analysis.blade.php` |
| `patient/profile.html` | `resources/views/patient/profile.blade.php` |
| `reception/dashboard.html` | `resources/views/reception/dashboard.blade.php` |
| `reception/patients.html` | `resources/views/reception/patients.blade.php` |
| `reception/appointments.html` | `resources/views/reception/appointments.blade.php` |
| `reception/profile.html` | `resources/views/reception/profile.blade.php` |

Three pages were **added** because the system needed them:
`doctor/appointment-show.blade.php` (full details of one visit),
`doctor/patient-show.blade.php` (one patient's history), and the error pages.

---

## Optional: running through Apache instead of `php artisan serve`

`php artisan serve` is the easiest way and is what this guide recommends.
If you would rather open the site at `http://localhost/Clinic-System/public`:

1. Start **Apache** in the XAMPP Control Panel.
2. Open `.env` in VS Code and change the address line to:

```
APP_URL=http://localhost/Clinic-System/public
```

3. Save, then run `php artisan config:clear`.
4. Open `http://localhost/Clinic-System/public` in the browser.

The nicer version (`http://clinic.test`) requires editing Apache's virtual hosts
file and is not necessary for this project.
