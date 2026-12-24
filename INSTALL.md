# Installation Guide

## Requirements

- WampServer
- PHP
- MySQL
- Web Browser

## Installation Steps

1. Download the project from GitHub.
2. Extract the ZIP file.
3. Rename the project folder to portal-main.
4. Copy the folder into the WampServer www directory.
5. Start WampServer.
6. Open phpMyAdmin:
   http://localhost/phpmyadmin/
7. Import the database.sql file.
8. Check the database settings in backend/db.php.

## Create Administrator Account

Open the terminal inside the project folder.

Run the following command:

```bash
php create-admin.php
```

If PHP is not recognized, use the full path to
php.exe inside the WampServer PHP directory.

Enter a username and a unique password of at least
12 characters.

## Open the Website

http://localhost/portal-main/

## Admin Dashboard

http://localhost/portal-main/admin-login.php

Log in using the administrator account created earlier.

## Testing

1. Submit a complaint using fictional information.
2. Log in to the admin dashboard.
3. View the submitted complaint.
4. Change the complaint status.
5. Verify that the statistics are updated.

## Security Notes

- Do not publish database passwords.
- Do not upload citizens' personal information.
- Use fictional information for testing.
- This prototype is intended for local educational use.
- Additional security review is required before deployment.
