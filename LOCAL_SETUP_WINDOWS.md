# Run CineMagic on Windows with XAMPP

This guide is for a local learning setup. The checkout uses a mock payment flow and does not charge money.

## 1. Install and start XAMPP

1. Install XAMPP from https://www.apachefriends.org/.
2. Open the XAMPP Control Panel.
3. Start **Apache** and **MySQL**.
4. Open http://localhost/phpmyadmin/.

## 2. Put the project in the web folder

1. Download the repository ZIP from GitHub and extract it.
2. Copy the `CineMagic` folder into XAMPP's `htdocs` folder. A typical path is `C:\\xampp\\htdocs\\CineMagic`.

## 3. Create the database and sample records

1. In phpMyAdmin, choose the **Import** tab.
2. Select the project's `db.sql` file.
3. Click **Import** / **Go**.
4. Confirm that the `movie_db` database and its tables were created.

The default local connection in `config.php` uses host `localhost`, user `root`, an empty password and database `movie_db`. These defaults are for a standard local XAMPP setup only. Configure `DB_HOST`, `DB_USER`, `DB_PASS` and `DB_NAME` in the PHP server environment if your setup is different.

## 4. Create an administrator account

Generate a password hash in the XAMPP Shell or a terminal where PHP is available:

```bash
php -r "echo password_hash('REPLACE_WITH_A_STRONG_PASSWORD', PASSWORD_DEFAULT), PHP_EOL;"
```

Copy the generated hash and run this SQL in phpMyAdmin's SQL tab. Replace the email and hash with your own values:

```sql
INSERT INTO admin_users (email, password_hash)
VALUES ('admin@example.com', 'PASTE_THE_GENERATED_HASH_HERE');
```

Do not store a plain-text password in the database.

## 5. Open the application

Visit http://localhost/CineMagic/.

Admin sign-in is at http://localhost/CineMagic/admin/admin_login.php.

## 6. Troubleshooting

- **Apache or MySQL fails to start:** check whether another service is using the same port.
- **Database connection unavailable:** confirm MySQL is running and the database name and credentials match.
- **No sample movies appear:** confirm that the `db.sql` import completed successfully.
- **Admin sign-in fails:** confirm the admin email and generated password hash were inserted into `admin_users`.

## Important

The payment flow is a mock demonstration. Before any public deployment, use a secure production database account, HTTPS, rate limits, backups and a security review. Do not use real payment details.
