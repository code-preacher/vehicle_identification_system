# Vehicle Identification System

Lets security staff look up a car and its owner by plate number.

## Features

- Security staff search cars
- Admins manage car records and security staff

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables
- Chart.js

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/vehicle_identification_system.git
   ```
3. Extract this archive into the folder that contains it. It holds the CSS, JavaScript, image or other asset files: `extract_here.zip`.
4. Create a MySQL database named `vehicle` and import `sql/vehicle.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `inc/config.php`.
6. Start Apache and MySQL, then open `http://localhost/vehicle_identification_system/`.

## Database tables

`admin`, `car_data`, `security`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `inc/` | Shared includes |
| `security/` | Security staff pages |
| `sql/` | Database file |
