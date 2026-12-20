# Suggestion Portal

A PHP feedback and suggestions portal for PM Shri Kendriya Vidyalaya Bhandup. The repository contains account pages, complaint submission and viewing pages, and an administrative area.

## Repository map

`index.php` is the landing page. `register.php` and `login.php` handle account access. `submit_complaint.php`, `my_complaints.php`, and `view_complaint.php` contain the complaint workflow.

The `admin_*.php` files contain administration pages. `db.php` and `database/schema.sql` contain database connection and schema information. The repository also includes `PHPMailer/` and image assets under `assets/images/`.

## Development notes

The project uses PHP and a database. Review `db.php` and `database/schema.sql` when configuring a local environment. Before deploying, review authentication, configuration, and privacy handling; use test data rather than real personal information during development.
