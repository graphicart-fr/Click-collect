# Deployment Guide

This Laravel application is ready for deployment on shared hosting or VPS.

## Requirements
- PHP >= 8.2
- MySQL / MariaDB
- Composer (for local build)
- Node.js & NPM (for local build)

## 1. Local Build Steps
Before uploading, you should build the assets locally or in your CI/CD pipeline.

```bash
# Install PHP dependencies
composer install --optimize-autoloader --no-dev

# Install JS dependencies and build assets
npm install
npm run build
```

## 2. Shared Hosting Deployment

### Method A: Point Domain to `public` (Recommended)
If your host allows changing the Document Root (e.g., cPanel "Addon Domains" or "Subdomains"):
1. Upload all project files to a folder (e.g., `~/repositories/restaurant-app`).
2. Point your domain's Document Root to `~/repositories/restaurant-app/public`.

### Method B: Symlink (cPanel Standard)
If you cannot change the root:
1. Upload the project to a non-public folder (e.g., `~/restaurant-app`).
2. Delete the `public_html` folder (or back it up).
3. Create a symlink from `public_html` to `restaurant-app/public`.
   ```bash
   ln -s ~/restaurant-app/public ~/public_html
   ```

### Method C: Moving Public Files (Not Recommended but Common)
1. Move everything from `public/` to `public_html/`.
2. Move the rest of the app to a folder like `protected_app/` outside public access.
3. Edit `public_html/index.php`:
   ```php
   require __DIR__.'/../protected_app/vendor/autoload.php';
   $app = require __DIR__.'/../protected_app/bootstrap/app.php';
   ```

## 3. Database Setup
1. Create a MySQL database and user in your hosting panel.
2. Import the `database.sql` file (first run `php artisan schema:dump` locally or export your local DB).
   - Alternatively, if you have SSH access: `php artisan migrate --force`.
3. Edit the `.env` file on the server:
   ```ini
   APP_ENV=production
   APP_DEBUG=false
   APP_URL=https://your-restaurant-domain.com
   
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=your_db_name
   DB_USERNAME=your_db_user
   DB_PASSWORD=your_db_password
   ```

## 4. File Permissions
Ensure the following directories are writable by the web server (chmod 775):
- `storage/`
- `bootstrap/cache/`

## 5. Storage Link
You must link the storage directory to public.
If you have SSH access:
```bash
php artisan storage:link
```
If not, you can use a PHP route temporarily:
```php
Route::get('/link-storage', function () {
    Artisan::call('storage:link');
});
```

## Admin Credentials
Default admin user (from seeder):
- Email: `admin@example.com`
- Password: `password`
