<html><head></head><body><h1>Installation Guide</h1>
<p>Welcome to the PHP Health Monitor installation guide! This guide will help you get up and running in minutes.</p>
<h2>Quick Start</h2>
<pre><code class="language-bash">composer require phphealth/monitor
</code></pre>
<p>That's it for the basics! But let's go through detailed installation for different scenarios.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="#requirements">Requirements</a></li>
<li><a href="#installation-methods">Installation Methods</a>
<ul>
<li><a href="#laravel">Laravel</a></li>
<li><a href="#symfony">Symfony</a></li>
<li><a href="#wordpress">WordPress</a></li>
<li><a href="#plain-php">Plain PHP</a></li>
</ul>
</li>
<li><a href="#post-installation">Post-Installation</a></li>
<li><a href="#verification">Verification</a></li>
</ul>
<hr>
<h2>Requirements</h2>
<h3>Minimum Requirements</h3>
<ul>
<li>PHP &gt;= 7.4</li>
<li>Composer</li>
<li>PDO extension</li>
<li>JSON extension</li>
</ul>
<h3>Recommended</h3>
<ul>
<li>PHP 8.1 or higher</li>
<li>SQLite, MySQL, or PostgreSQL</li>
<li>128MB+ available memory</li>
</ul>
<hr>
<h2>Installation Methods</h2>
<h3>Laravel</h3>
<h4>Step 1: Install Package</h4>
<pre><code class="language-bash">cd your-laravel-project
composer require phphealth/monitor
</code></pre>
<h4>Step 2: Run Installation Command</h4>
<pre><code class="language-bash">php artisan health-monitor:install
</code></pre>
<p>This will:</p>
<ul>
<li>Publish configuration to <code>config/health-monitor.php</code></li>
<li>Create storage directory</li>
<li>Set up default credentials</li>
</ul>
<h4>Step 3: Configure Environment</h4>
<p>Add to your <code>.env</code>:</p>
<pre><code class="language-env">HEALTH_MONITOR_ENABLED=true
HEALTH_MONITOR_USERNAME=admin
HEALTH_MONITOR_PASSWORD=your-secure-password-here
</code></pre>
<p>⚠️ <strong>Important:</strong> Change the default password!</p>
<h4>Step 4: Access Dashboard</h4>
<p>Open your browser and navigate to:</p>
<pre><code>http://your-app.test/health-monitor
</code></pre>
<p>Login with:</p>
<ul>
<li>Username: <code>admin</code></li>
<li>Password: (the one you set in <code>.env</code>)</li>
</ul>
<h4>Alternative: Local Development Path</h4>
<p>For development or testing locally:</p>
<p><strong>1. Edit <code>composer.json</code>:</strong></p>
<pre><code class="language-json">{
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
</code></pre>
<p><strong>2. Install:</strong></p>
<pre><code class="language-bash">composer require phphealth/monitor:@dev
</code></pre>
<hr>
<h3>Symfony</h3>
<h4>Step 1: Install Package</h4>
<pre><code class="language-bash">composer require phphealth/monitor
</code></pre>
<h4>Step 2: Enable Bundle</h4>
<p>Add to <code>config/bundles.php</code>:</p>
<pre><code class="language-php">return [
    // ... other bundles
    PHPHealth\Monitor\Integrations\Symfony\HealthMonitorBundle::class =&gt; ['all' =&gt; true],
];
</code></pre>
<h4>Step 3: Configure</h4>
<p>Create <code>config/packages/health_monitor.yaml</code>:</p>
<pre><code class="language-yaml">health_monitor:
    enabled: true
    storage:
        driver: sqlite
        database_path: '%kernel.project_dir%/var/health-monitor.db'
    dashboard:
        enabled: true
        path: /health-monitor
        auth:
            enabled: true
            username: admin
            password: '%env(HEALTH_MONITOR_PASSWORD)%'
</code></pre>
<p>Add to <code>.env</code>:</p>
<pre><code class="language-env">HEALTH_MONITOR_PASSWORD=your-secure-password
</code></pre>
<h4>Step 4: Access Dashboard</h4>
<pre><code>http://localhost:8000/health-monitor
</code></pre>
<hr>
<h3>WordPress</h3>
<h4>Step 1: Install as Plugin</h4>
<p><strong>Option A: Via Composer</strong></p>
<pre><code class="language-bash">cd wp-content/plugins/
composer create-project phphealth/monitor-wordpress php-health-monitor
</code></pre>
<p><strong>Option B: Manual Upload</strong></p>
<ol>
<li>Download the plugin</li>
<li>Upload to <code>wp-content/plugins/php-health-monitor/</code></li>
<li>Activate in WordPress admin</li>
</ol>
<h4>Step 2: Activate Plugin</h4>
<p>Go to <strong>Plugins → Installed Plugins</strong> and activate "PHP Health Monitor"</p>
<h4>Step 3: Configure</h4>
<p>Go to <strong>Settings → Health Monitor</strong> and configure:</p>
<ul>
<li>Enable monitoring</li>
<li>Set admin password</li>
<li>Choose storage (SQLite recommended)</li>
</ul>
<h4>Step 4: Access Dashboard</h4>
<p>In WordPress admin menu: <strong>Tools → Health Monitor</strong></p>
<p>Or directly: <code>http://your-site.com/wp-admin/admin.php?page=health-monitor</code></p>
<hr>
<h3>Plain PHP</h3>
<h4>Step 1: Install via Composer</h4>
<pre><code class="language-bash">composer require phphealth/monitor
</code></pre>
<h4>Step 2: Create Bootstrap File</h4>
<p>Create <code>bootstrap-monitor.php</code>:</p>
<pre><code class="language-php">&lt;?php

require_once __DIR__ . '/vendor/autoload.php';

use PHPHealth\Monitor\Monitor;

// Create and start monitor
$monitor = new Monitor([
    'storage' =&gt; [
        'driver' =&gt; 'sqlite',
        'database_path' =&gt; __DIR__ . '/storage/health-monitor.db',
    ],
    'collectors' =&gt; [
        'request' =&gt; ['enabled' =&gt; true],
        'database' =&gt; ['enabled' =&gt; true],
        'error' =&gt; ['enabled' =&gt; true],
    ],
    'dashboard' =&gt; [
        'enabled' =&gt; true,
        'path' =&gt; '/health-monitor',
    ],
]);

$monitor-&gt;start();
</code></pre>
<h4>Step 3: Include in Your Application</h4>
<p>At the <strong>very beginning</strong> of your main file (e.g., <code>index.php</code>):</p>
<pre><code class="language-php">&lt;?php

require_once __DIR__ . '/bootstrap-monitor.php';

// Your application code continues here...
</code></pre>
<h4>Step 4: Setup Dashboard</h4>
<p>Create <code>public/health-monitor/index.php</code>:</p>
<pre><code class="language-php">&lt;?php

require_once __DIR__ . '/../../vendor/autoload.php';

use PHPHealth\Monitor\Dashboard\DashboardController;

$controller = new DashboardController();
$controller-&gt;render();
</code></pre>
<p>Configure your web server to route <code>/health-monitor</code> to this file.</p>
<h4>Step 5: Access</h4>
<pre><code>http://your-site.com/health-monitor
</code></pre>
<hr>
<h2>Post-Installation</h2>
<h3>1. Verify Installation</h3>
<h4>Laravel</h4>
<pre><code class="language-bash">php artisan health-monitor:status
</code></pre>
<p>Expected output:</p>
<pre><code>PHP Health Monitor Status

Version: 1.0.0
Enabled: ✓ Yes
Storage: sqlite
Database: /path/to/storage/health-monitor.db
</code></pre>
<h4>Plain PHP</h4>
<p>Check that the monitor database file was created:</p>
<pre><code class="language-bash">ls -lh storage/health-monitor.db
</code></pre>
<h3>2. Test Monitoring</h3>
<p>Make a few requests to your application:</p>
<pre><code class="language-bash">curl http://your-app.test/
curl http://your-app.test/products
curl http://your-app.test/about
</code></pre>
<p>Then check the dashboard - you should see these requests logged!</p>
<h3>3. Configure Ignoring Routes (Optional)</h3>
<p>Some routes you might want to ignore:</p>
<p><strong>Laravel:</strong> Edit <code>config/health-monitor.php</code>:</p>
<pre><code class="language-php">'collectors' =&gt; [
    'request' =&gt; [
        'ignore_routes' =&gt; [
            'health-monitor/*',
            '_debugbar/*',
            'telescope/*',
            'horizon/*',
        ],
    ],
],
</code></pre>
<p><strong>Plain PHP:</strong></p>
<pre><code class="language-php">$monitor = new Monitor([
    'collectors' =&gt; [
        'request' =&gt; [
            'ignore_routes' =&gt; [
                '/health-monitor',
                '/admin/ajax',
            ],
        ],
    ],
]);
</code></pre>
<h3>4. Set Up Cleanup (Recommended)</h3>
<p>Data retention prevents database from growing indefinitely.</p>
<p><strong>Laravel:</strong></p>
<p>Add to <code>app/Console/Kernel.php</code>:</p>
<pre><code class="language-php">protected function schedule(Schedule $schedule)
{
    // Clean up data older than 7 days, daily at 2 AM
    $schedule-&gt;command('health-monitor:cleanup --days=7')
             -&gt;dailyAt('02:00');
}
</code></pre>
<p><strong>Plain PHP:</strong></p>
<p>Set up a cron job:</p>
<pre><code class="language-bash">crontab -e
</code></pre>
<p>Add:</p>
<pre><code class="language-cron">0 2 * * * cd /path/to/your/app &amp;&amp; php cleanup.php
</code></pre>
<p>Create <code>cleanup.php</code>:</p>
<pre><code class="language-php">&lt;?php

require_once __DIR__ . '/vendor/autoload.php';

use PHPHealth\Monitor\Monitor;

$monitor = new Monitor();
$storage = $monitor-&gt;getStorage();
$deleted = $storage-&gt;cleanup(7); // 7 days

echo "Cleaned up {$deleted} old records\n";
</code></pre>
<hr>
<h2>Verification</h2>
<h3>Check List</h3>
<ul>
<li>[ ] Package installed via Composer</li>
<li>[ ] Configuration file published (Laravel/Symfony)</li>
<li>[ ] Storage directory exists and is writable</li>
<li>[ ] Dashboard accessible in browser</li>
<li>[ ] Can login to dashboard</li>
<li>[ ] Test requests appear in dashboard</li>
<li>[ ] Queries are being logged</li>
<li>[ ] Errors are being captured</li>
</ul>
<h3>Troubleshooting Installation</h3>
<p>If you encounter issues, see our <a>Troubleshooting Guide</a>.</p>
<p>Common issues:</p>
<ul>
<li><strong>ServiceProvider not found</strong> → Run <code>composer dump-autoload</code></li>
<li><strong>Dashboard shows 404</strong> → Check routes with <code>php artisan route:list</code></li>
<li><strong>Permission denied</strong> → Check storage directory permissions</li>
<li><strong>Queries not showing</strong> → Verify database collector is enabled</li>
</ul>
<hr>
<h2>Next Steps</h2>
<p>Now that you're installed:</p>
<ol>
<li>✅ Read the <a>Configuration Reference</a></li>
<li>✅ Check out <a>FAQ</a> for common questions</li>
<li>✅ Explore the dashboard</li>
<li>✅ Start optimizing based on insights!</li>
</ol>
<hr>
<h2>Quick Reference Card</h2>

Framework | Install Command | Config File | Dashboard URL
-- | -- | -- | --
Laravel | composer require + artisan install | config/health-monitor.php | /health-monitor
Symfony | composer require | config/packages/health_monitor.yaml | /health-monitor
WordPress | Plugin install | WP Admin Settings | WP Admin Tools
Plain PHP | composer require + manual setup | Manual array | Custom setup


<hr>
<p><strong>Need help?</strong> <a href="https://github.com/Francielefernandes06/php-health-monitor/issues">Open an issue</a> or check our <a>FAQ</a>.</p></body></html># Installation Guide

Welcome to the PHP Health Monitor installation guide! This guide will help you get up and running in minutes.

## Quick Start

```bash
composer require phphealth/monitor
```

That's it for the basics! But let's go through detailed installation for different scenarios.

---

## Table of Contents

- [[Requirements](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#requirements)](#requirements)
- [[Installation Methods](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#installation-methods)](#installation-methods)
  - [[Laravel](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#laravel)](#laravel)
  - [[Symfony](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#symfony)](#symfony)
  - [[WordPress](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#wordpress)](#wordpress)
  - [[Plain PHP](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#plain-php)](#plain-php)
- [[Post-Installation](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#post-installation)](#post-installation)
- [[Verification](https://github.com/Francielefernandes06/php-health-monitor/wiki/_new#verification)](#verification)

---

## Requirements

### Minimum Requirements

- PHP >= 7.4
- Composer
- PDO extension
- JSON extension

### Recommended

- PHP 8.1 or higher
- SQLite, MySQL, or PostgreSQL
- 128MB+ available memory

---

## Installation Methods

### Laravel

#### Step 1: Install Package

```bash
cd your-laravel-project
composer require phphealth/monitor
```

#### Step 2: Run Installation Command

```bash
php artisan health-monitor:install
```

This will:
- Publish configuration to `config/health-monitor.php`
- Create storage directory
- Set up default credentials

#### Step 3: Configure Environment

Add to your `.env`:

```env
HEALTH_MONITOR_ENABLED=true
HEALTH_MONITOR_USERNAME=admin
HEALTH_MONITOR_PASSWORD=your-secure-password-here
```

⚠️ **Important:** Change the default password!

#### Step 4: Access Dashboard

Open your browser and navigate to:

```
http://your-app.test/health-monitor
```

Login with:
- Username: `admin`
- Password: (the one you set in `.env`)

#### Alternative: Local Development Path

For development or testing locally:

**1. Edit `composer.json`:**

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

**2. Install:**

```bash
composer require phphealth/monitor:@dev
```

---

### Symfony

#### Step 1: Install Package

```bash
composer require phphealth/monitor
```

#### Step 2: Enable Bundle

Add to `config/bundles.php`:

```php
return [
    // ... other bundles
    PHPHealth\Monitor\Integrations\Symfony\HealthMonitorBundle::class => ['all' => true],
];
```

#### Step 3: Configure

Create `config/packages/health_monitor.yaml`:

```yaml
health_monitor:
    enabled: true
    storage:
        driver: sqlite
        database_path: '%kernel.project_dir%/var/health-monitor.db'
    dashboard:
        enabled: true
        path: /health-monitor
        auth:
            enabled: true
            username: admin
            password: '%env(HEALTH_MONITOR_PASSWORD)%'
```

Add to `.env`:

```env
HEALTH_MONITOR_PASSWORD=your-secure-password
```

#### Step 4: Access Dashboard

```
http://localhost:8000/health-monitor
```

---

### WordPress

#### Step 1: Install as Plugin

**Option A: Via Composer**

```bash
cd wp-content/plugins/
composer create-project phphealth/monitor-wordpress php-health-monitor
```

**Option B: Manual Upload**

1. Download the plugin
2. Upload to `wp-content/plugins/php-health-monitor/`
3. Activate in WordPress admin

#### Step 2: Activate Plugin

Go to **Plugins → Installed Plugins** and activate "PHP Health Monitor"

#### Step 3: Configure

Go to **Settings → Health Monitor** and configure:

- Enable monitoring
- Set admin password
- Choose storage (SQLite recommended)

#### Step 4: Access Dashboard

In WordPress admin menu: **Tools → Health Monitor**

Or directly: `http://your-site.com/wp-admin/admin.php?page=health-monitor`

---

### Plain PHP

#### Step 1: Install via Composer

```bash
composer require phphealth/monitor
```

#### Step 2: Create Bootstrap File

Create `bootstrap-monitor.php`:

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

use PHPHealth\Monitor\Monitor;

// Create and start monitor
$monitor = new Monitor([
    'storage' => [
        'driver' => 'sqlite',
        'database_path' => __DIR__ . '/storage/health-monitor.db',
    ],
    'collectors' => [
        'request' => ['enabled' => true],
        'database' => ['enabled' => true],
        'error' => ['enabled' => true],
    ],
    'dashboard' => [
        'enabled' => true,
        'path' => '/health-monitor',
    ],
]);

$monitor->start();
```

#### Step 3: Include in Your Application

At the **very beginning** of your main file (e.g., `index.php`):

```php
<?php

require_once __DIR__ . '/bootstrap-monitor.php';

// Your application code continues here...
```

#### Step 4: Setup Dashboard

Create `public/health-monitor/index.php`:

```php
<?php

require_once __DIR__ . '/../../vendor/autoload.php';

use PHPHealth\Monitor\Dashboard\DashboardController;

$controller = new DashboardController();
$controller->render();
```

Configure your web server to route `/health-monitor` to this file.

#### Step 5: Access

```
http://your-site.com/health-monitor
```

---

## Post-Installation

### 1. Verify Installation

#### Laravel

```bash
php artisan health-monitor:status
```

Expected output:
```
PHP Health Monitor Status

Version: 1.0.0
Enabled: ✓ Yes
Storage: sqlite
Database: /path/to/storage/health-monitor.db
```

#### Plain PHP

Check that the monitor database file was created:

```bash
ls -lh storage/health-monitor.db
```

### 2. Test Monitoring

Make a few requests to your application:

```bash
curl http://your-app.test/
curl http://your-app.test/products
curl http://your-app.test/about
```

Then check the dashboard - you should see these requests logged!

### 3. Configure Ignoring Routes (Optional)

Some routes you might want to ignore:

**Laravel:** Edit `config/health-monitor.php`:

```php
'collectors' => [
    'request' => [
        'ignore_routes' => [
            'health-monitor/*',
            '_debugbar/*',
            'telescope/*',
            'horizon/*',
        ],
    ],
],
```

**Plain PHP:**

```php
$monitor = new Monitor([
    'collectors' => [
        'request' => [
            'ignore_routes' => [
                '/health-monitor',
                '/admin/ajax',
            ],
        ],
    ],
]);
```

### 4. Set Up Cleanup (Recommended)

Data retention prevents database from growing indefinitely.

**Laravel:**

Add to `app/Console/Kernel.php`:

```php
protected function schedule(Schedule $schedule)
{
    // Clean up data older than 7 days, daily at 2 AM
    $schedule->command('health-monitor:cleanup --days=7')
             ->dailyAt('02:00');
}
```

**Plain PHP:**

Set up a cron job:

```bash
crontab -e
```

Add:

```cron
0 2 * * * cd /path/to/your/app && php cleanup.php
```

Create `cleanup.php`:

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

use PHPHealth\Monitor\Monitor;

$monitor = new Monitor();
$storage = $monitor->getStorage();
$deleted = $storage->cleanup(7); // 7 days

echo "Cleaned up {$deleted} old records\n";
```

---

## Verification

### Check List

- [ ] Package installed via Composer
- [ ] Configuration file published (Laravel/Symfony)
- [ ] Storage directory exists and is writable
- [ ] Dashboard accessible in browser
- [ ] Can login to dashboard
- [ ] Test requests appear in dashboard
- [ ] Queries are being logged
- [ ] Errors are being captured

### Troubleshooting Installation

If you encounter issues, see our [Troubleshooting Guide](Troubleshooting).

Common issues:

- **ServiceProvider not found** → Run `composer dump-autoload`
- **Dashboard shows 404** → Check routes with `php artisan route:list`
- **Permission denied** → Check storage directory permissions
- **Queries not showing** → Verify database collector is enabled

---

## Next Steps

Now that you're installed:

1. ✅ Read the [Configuration Reference](Configuration-Reference)
2. ✅ Check out [FAQ](FAQ) for common questions
3. ✅ Explore the dashboard
4. ✅ Start optimizing based on insights!

---

## Quick Reference Card

| Framework | Install Command | Config File | Dashboard URL |
|-----------|----------------|-------------|---------------|
| Laravel | `composer require` + `artisan install` | `config/health-monitor.php` | `/health-monitor` |
| Symfony | `composer require` | `config/packages/health_monitor.yaml` | `/health-monitor` |
| WordPress | Plugin install | WP Admin Settings | WP Admin Tools |
| Plain PHP | `composer require` + manual setup | Manual array | Custom setup |

---

**Need help?** [[Open an issue](https://github.com/Francielefernandes06/php-health-monitor/issues)](https://github.com/Francielefernandes06/php-health-monitor/issues) or check our [FAQ](FAQ).