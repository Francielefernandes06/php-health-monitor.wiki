# Troubleshooting

Common issues and solutions for PHP Health Monitor.

---

## Table of Contents

- [[Installation Issues](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#installation-issues)](#installation-issues)
- [[Dashboard Issues](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#dashboard-issues)](#dashboard-issues)
- [[Data Collection Issues](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#data-collection-issues)](#data-collection-issues)
- [[Performance Issues](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#performance-issues)](#performance-issues)
- [[Database Issues](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#database-issues)](#database-issues)
- [[Laravel-Specific Issues](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#laravel-specific-issues)](#laravel-specific-issues)
- [[Getting Help](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#getting-help)](#getting-help)

---

## Installation Issues

### ServiceProvider Not Found (Laravel)

**Error:**
```
Class "PHPHealth\Monitor\Integrations\Laravel\HealthMonitorServiceProvider" not found
```

**Causes:**
- Autoload cache outdated
- Package not properly installed
- Namespace mismatch

**Solutions:**

```bash
# 1. Regenerate autoload
composer dump-autoload

# 2. Clear Laravel caches
php artisan config:clear
php artisan cache:clear
php artisan route:clear

# 3. Verify package installation
composer show phphealth/monitor

# 4. Reinstall if necessary
composer remove phphealth/monitor
composer require phphealth/monitor
```

---

### Permission Denied (SQLite)

**Error:**
```
SQLSTATE[HY000]: General error: 8 attempt to write a readonly database
```

**Cause:**
- Storage directory not writable
- Database file not writable

**Solution:**

```bash
# Fix permissions
chmod -R 775 storage/
chown -R www-data:www-data storage/

# Or for specific file
chmod 664 storage/health-monitor/monitor.db
chown www-data:www-data storage/health-monitor/monitor.db

# Create directory if missing
mkdir -p storage/health-monitor
```

---

### Composer Repository Issues

**Error:**
```
Could not find a matching version of package phphealth/monitor
```

**Cause:**
- Package not published yet
- Using local repository incorrectly

**Solution for Local Development:**

Edit `composer.json`:

```json
{
    "repositories": [
        {
            "type": "path",
            "url": "../php-health-monitor",
            "options": {
                "symlink": true
            }
        }
    ],
    "require": {
        "phphealth/monitor": "@dev"
    }
}
```

Then:

```bash
composer update phphealth/monitor
```

---

## Dashboard Issues

### Dashboard Shows 404

**Symptoms:**
- `/health-monitor` returns 404
- Page not found

**Diagnostic Steps:**

```bash
# 1. Check if routes are registered
php artisan route:list | grep health-monitor

# Expected output:
# GET|HEAD  health-monitor ..................... health-monitor.dashboard
# GET|HEAD  health-monitor/api/stats .......... health-monitor.api.stats
```

**Solutions:**

```bash
# Clear route cache
php artisan route:clear

# Verify ServiceProvider is loaded
php artisan about | grep HealthMonitor

# Check if dashboard is enabled
# In config/health-monitor.php:
'dashboard' => [
    'enabled' => true, // Must be true
],
```

**Manual Route Registration:**

If auto-discovery fails, add manually to `routes/web.php`:

```php
// Only as last resort!
Route::get('/health-monitor', function() {
    return app(\PHPHealth\Monitor\Dashboard\DashboardController::class)->index();
});
```

---

### Cannot Login to Dashboard

**Symptoms:**
- Invalid credentials
- Login fails

**Diagnostic Steps:**

1. **Check Configuration:**

```bash
php artisan tinker
>>> config('health-monitor.dashboard.auth.username')
>>> config('health-monitor.dashboard.auth.password')
```

2. **Verify Environment Variables:**

```bash
# Check .env file
cat .env | grep HEALTH_MONITOR

# Expected:
# HEALTH_MONITOR_USERNAME=admin
# HEALTH_MONITOR_PASSWORD=your-password
```

**Solutions:**

```bash
# 1. Clear config cache
php artisan config:clear

# 2. Set credentials in .env
HEALTH_MONITOR_USERNAME=admin
HEALTH_MONITOR_PASSWORD=new-secure-password

# 3. Verify password is not hashed in .env
# The password should be plain text in .env
# It gets hashed by the application

# 4. Reset to defaults temporarily
# In config/health-monitor.php:
'dashboard' => [
    'auth' => [
        'username' => 'admin',
        'password' => 'admin', // Use bcrypt in production!
    ],
],
```

---

### Dashboard Shows No Data

**Symptoms:**
- Dashboard loads but shows empty
- No requests/queries/errors

**Diagnostic Steps:**

```bash
# 1. Check if monitoring is enabled
php artisan health-monitor:status

# 2. Make test requests
curl http://localhost:8000/
curl http://localhost:8000/test

# 3. Check database directly
sqlite3 storage/health-monitor/monitor.db
> SELECT COUNT(*) FROM requests;
> .quit
```

**Solutions:**

1. **Verify Collectors Are Enabled:**

```php
// config/health-monitor.php
'collectors' => [
    'request' => ['enabled' => true],
    'database' => ['enabled' => true],
    'error' => ['enabled' => true],
],
```

2. **Check Ignored Routes:**

```php
'collectors' => [
    'request' => [
        'ignore_routes' => [
            // Make sure your test routes aren't ignored!
        ],
    ],
],
```

3. **Verify Monitor Started:**

```bash
# In your bootstrap or middleware
php artisan tinker
>>> app(\PHPHealth\Monitor\Monitor::class)->start();
```

---

## Data Collection Issues

### Queries Not Being Logged

**Symptoms:**
- Requests show but no queries
- Empty queries section

**Causes:**
- Database collector disabled
- Not using Laravel's DB facade
- Middleware not capturing queries

**Solutions:**

**1. Enable Database Collector:**

```php
// config/health-monitor.php
'collectors' => [
    'database' => [
        'enabled' => true, // Must be true
    ],
],
```

**2. Verify Using Laravel's DB:**

```php
// ✅ Works - uses Laravel's DB facade
use Illuminate\Support\Facades\DB;
$users = DB::select('SELECT * FROM users');

// ✅ Works - uses Eloquent
$users = User::all();

// ❌ Doesn't work - raw PDO
$pdo = new PDO(...);
$stmt = $pdo->query('SELECT * FROM users');
```

**3. Test Manually:**

```bash
php artisan tinker
>>> DB::enableQueryLog();
>>> User::first();
>>> DB::getQueryLog();
# Should show queries
```

---

### Errors Not Being Captured

**Symptoms:**
- Errors occur but don't show in dashboard
- Empty errors section

**Solutions:**

**1. Enable Error Collector:**

```php
'collectors' => [
    'error' => [
        'enabled' => true,
    ],
],
```

**2. Trigger Test Error:**

```php
// In a controller
public function test() {
    trigger_error('Test error', E_USER_WARNING);
    throw new \Exception('Test exception');
}
```

**3. Check Error Reporting:**

```php
// Make sure errors are being reported
error_reporting(E_ALL);
ini_set('display_errors', 1);
```

**4. Verify Error Handlers:**

```bash
php artisan tinker
>>> app(\PHPHealth\Monitor\Monitor::class)->getCollector('error');
# Should return ErrorCollector instance
```

---

## Performance Issues

### Application Slow After Installing Monitor

**Symptoms:**
- Noticeable slowdown
- Increased response times

**Diagnostic Steps:**

```bash
# Check overhead
# Before request
>>> $start = microtime(true);

# Make request
>>> // ... your code ...

# After request
>>> echo (microtime(true) - $start) * 1000 . 'ms';
```

**Solutions:**

**1. Enable Sampling:**

```php
'performance' => [
    'sampling_rate' => 10, // Only monitor 10%
],
```

**2. Disable Collectors:**

```php
'collectors' => [
    'request' => ['enabled' => true],
    'database' => ['enabled' => false], // Disable expensive ones
    'error' => ['enabled' => true],
    'memory' => ['enabled' => false],
],
```

**3. Use Async Processing:**

```php
'performance' => [
    'async' => true,
    'buffer_size' => 500,
],
```

**4. Switch to MySQL/PostgreSQL:**

```php
'storage' => [
    'driver' => 'mysql', // Better for concurrent writes
],
```

---

### Database Growing Too Large

**Symptoms:**
- Storage file/database very large
- Slow queries in dashboard

**Solutions:**

**1. Run Cleanup:**

```bash
php artisan health-monitor:cleanup --days=7
```

**2. Schedule Automatic Cleanup:**

```php
// app/Console/Kernel.php
protected function schedule(Schedule $schedule)
{
    $schedule->command('health-monitor:cleanup --days=7')
             ->daily();
}
```

**3. Reduce Retention:**

```php
'storage' => [
    'cleanup_days' => 3, // Keep only 3 days
],
```

**4. Increase Sampling:**

```php
'performance' => [
    'sampling_rate' => 1, // Only 1%
],
```

---

## Database Issues

### SQLite Locked Database

**Error:**
```
SQLSTATE[HY000]: General error: 5 database is locked
```

**Cause:**
- Multiple processes writing simultaneously
- Long-running transaction

**Solutions:**

**1. Increase Timeout:**

```php
'storage' => [
    'sqlite' => [
        'timeout' => 5000, // milliseconds
    ],
],
```

**2. Switch to MySQL/PostgreSQL:**

```php
'storage' => [
    'driver' => 'mysql', // Better concurrency
],
```

---

### Connection Refused (MySQL/PostgreSQL)

**Error:**
```
SQLSTATE[HY000] [2002] Connection refused
```

**Solutions:**

```bash
# 1. Verify database is running
mysql -u root -p
# or
psql -U postgres

# 2. Check connection details
php artisan tinker
>>> config('health-monitor.storage.connection')

# 3. Test connection manually
mysql -h 127.0.0.1 -P 3306 -u health_monitor -p

# 4. Create database if missing
mysql -u root -p
> CREATE DATABASE health_monitor;
> GRANT ALL ON health_monitor.* TO 'user'@'localhost';
```

---

## Laravel-Specific Issues

### Middleware Not Running

**Symptoms:**
- Requests not captured
- Only errors collected

**Solutions:**

**1. Verify Middleware Registered:**

```bash
php artisan route:list --columns=uri,middleware
```

**2. Check Kernel:**

```php
// app/Http/Kernel.php
protected $middleware = [
    // ...
    \PHPHealth\Monitor\Integrations\Laravel\Middleware\MonitorRequests::class,
];
```

**3. Clear Route Cache:**

```bash
php artisan route:clear
php artisan optimize:clear
```

---

### Conflicts with Telescope/Debugbar

**Symptoms:**
- Errors when both are active
- Double logging

**Solutions:**

**1. Adjust Load Order:**

```php
// app/Http/Kernel.php
protected $middleware = [
    \Laravel\Telescope\Middleware::class,
    \PHPHealth\Monitor\...\MonitorRequests::class,
];
```

**2. Ignore Telescope Routes:**

```php
'collectors' => [
    'request' => [
        'ignore_routes' => [
            'telescope/*',
            '_debugbar/*',
        ],
    ],
],
```

---

## Getting Help

### Before Opening an Issue

Run diagnostics:

```bash
# System info
php -v
composer --version

# Laravel info (if applicable)
php artisan --version
php artisan about

# Package info
composer show phphealth/monitor

# Monitor status
php artisan health-monitor:status

# Check logs
tail -n 50 storage/logs/laravel.log
```

### Opening an Issue

Include:

1. **Environment:**
   - PHP version
   - Framework and version
   - Operating system

2. **Configuration:**
   ```php
   // config/health-monitor.php (sanitized)
   ```

3. **Error message:**
   ```
   Full error message and stack trace
   ```

4. **Steps to reproduce:**
   - What you did
   - What you expected
   - What actually happened

5. **Diagnostic output:**
   ```bash
   php artisan health-monitor:status
   ```

### Where to Get Help

- 📖 [Read the FAQ](FAQ)
- 💬 [[GitHub Discussions](https://github.com/Francielefernandes06/php-health-monitor/discussions)](https://github.com/Francielefernandes06/php-health-monitor/discussions)
- 🐛 [[Open an Issue](https://github.com/Francielefernandes06/php-health-monitor/issues)](https://github.com/Francielefernandes06/php-health-monitor/issues)
- 📧 Email: support@phphealth.dev

---

## Quick Fixes Checklist

When something doesn't work:

- [ ] Run `composer dump-autoload`
- [ ] Run `php artisan config:clear`
- [ ] Run `php artisan cache:clear`
- [ ] Run `php artisan route:clear`
- [ ] Check `.env` file
- [ ] Check `config/health-monitor.php`
- [ ] Check file permissions
- [ ] Check database connection
- [ ] Check logs
- [ ] Try in `php artisan tinker`

---

**Still stuck?** Don't hesitate to [[ask for help](https://github.com/Francielefernandes06/php-health-monitor/discussions)](https://github.com/Francielefernandes06/php-health-monitor/discussions)!