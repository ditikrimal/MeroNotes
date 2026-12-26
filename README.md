# MeroNotes

A website for sharing study notes, with accounts, email verification and an admin panel. Built from scratch with plain HTML, CSS, JavaScript and PHP, to practise what I had learnt without leaning on a framework.

![Login page](docs/screenshots/login.png)

## Features

- Sign up and log in with AJAX, so the page never reloads
- Email verification with a one-time code or a link, and a resend button with a cooldown
- Passwords hashed with bcrypt
- Profile page for changing your name, address, phone and password
- Admin panel for adding, editing and deleting notes with a cover image
- The site footer can be edited from the admin panel

## Screenshots

| | |
|---|---|
| <img src="docs/screenshots/home.png" alt="Home after logging in"><br>Home after logging in | <img src="docs/screenshots/profile.png" alt="Profile"><br>Profile |
| <img src="docs/screenshots/admin-notes.png" alt="Admin: notes"><br>Admin: notes | <img src="docs/screenshots/admin-footer.png" alt="Admin: footer"><br>Admin: footer |

Screenshots come from the app running locally with made-up demo data.

## Built with

PHP, MySQL, jQuery and AJAX, PHPMailer, and the SB Admin 2 theme for the admin panel. The style files end in `.scss` but contain plain CSS.

## Run it

1. Install [XAMPP](https://www.apachefriends.org) and start Apache and MySQL.
2. Clone the repo into `htdocs` **as `demosite3fnl`**. Some redirects use that folder name.
   ```bash
   git clone https://github.com/ditikrimal/MeroNotes.git demosite3fnl
   ```
3. In phpMyAdmin, run:
   ```sql
   CREATE DATABASE meronotesdatabase;
   USE meronotesdatabase;
   CREATE TABLE signupdatabasemn (id INT AUTO_INCREMENT PRIMARY KEY, fullName VARCHAR(100), email VARCHAR(150) UNIQUE, password VARCHAR(255), address VARCHAR(150), phoneNum VARCHAR(20), vKey VARCHAR(64), vStatus TINYINT DEFAULT 0, regDate DATETIME DEFAULT CURRENT_TIMESTAMP);
   CREATE TABLE notespage (noteID INT AUTO_INCREMENT PRIMARY KEY, noteTitle VARCHAR(150), noteCategory VARCHAR(50), noteSubject VARCHAR(100), noteCoverImage VARCHAR(255), noteDescription LONGTEXT);
   CREATE TABLE footercontent (brandName VARCHAR(100), location VARCHAR(150), contactNumber VARCHAR(20), contactMail VARCHAR(150), footerAbout TEXT);
   INSERT INTO footercontent VALUES ('Mero Notes', 'Kathmandu', '9800000000', 'hello@example.com', 'About this site');
   ```
4. To send verification emails, copy `mail-config.example.php` to `mail-config.php` and put your own Gmail address and app password in it.
5. Open `http://localhost/demosite3fnl/index.php`. The admin panel is at `/admin_panel/notes.php`.

## Files

| Path | What it does |
|---|---|
| `index.php` | Login, sign up and verification |
| `register.php`, `registerLogin.php`, `otpVerify.php`, `resendOTP.php` | What the AJAX calls talk to |
| `indexLogged.php`, `notes.php`, `profilePage.php` | Pages for members |
| `admin_panel/` | Notes and footer management |

## Status

A learning project, no longer worked on. The public notes page is still empty and the home page cards are samples. The admin panel has no login check yet, so keep it on your own computer.
