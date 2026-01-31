<html><head></head><body><h1>Frequently Asked Questions (FAQ)</h1>
<p>Quick answers to common questions about PHP Health Monitor.</p>
<hr>
<h2>General Questions</h2>
<h3>What is PHP Health Monitor?</h3>
<p>PHP Health Monitor is a free, open-source Application Performance Monitoring (APM) tool for PHP applications. It tracks requests, database queries, errors, and performance metrics.</p>
<h3>How is it different from New Relic or Datadog?</h3>

Feature | New Relic/Datadog | PHP Health Monitor
-- | -- | --
Cost | $99-299/month | Free
Data | Stored on their servers | Your infrastructure
Privacy | Data leaves your network | Data stays with you
Setup | Complex agent installation | Simple Composer install
Frameworks | Multiple languages | PHP-focused


<p><strong>Use both?</strong> Yes! Sentry for error aggregation, Health Monitor for performance.</p>
<hr>
<h2>Getting Help</h2>
<h3>Documentation</h3>
<ul>
<li>📖 <a>Installation Guide</a></li>
<li>⚙️ <a>Configuration Reference</a></li>
<li>🐛 <a>Troubleshooting</a></li>
<li>🗺️ <a>Roadmap</a></li>
</ul>
<h3>Community</h3>
<ul>
<li>💬 <a href="https://github.com/Francielefernandes06/php-health-monitor/discussions">GitHub Discussions</a></li>
<li>🐛 <a href="https://github.com/Francielefernandes06/php-health-monitor/issues">Issue Tracker</a></li>
</ul>
<h3>Contact</h3>
<ul>
<li>📧 Email: support@phphealth.dev</li>
<li>🐦 Twitter: @phphealth</li>
</ul>
<hr>
<h2>Still Have Questions?</h2>
<p><strong>Didn't find your answer?</strong></p>
<ol>
<li>Search <a href="https://github.com/Francielefernandes06/php-health-monitor/issues">existing issues</a></li>
<li>Check <a href="https://github.com/Francielefernandes06/php-health-monitor/discussions">discussions</a></li>
<li><a href="https://github.com/Francielefernandes06/php-health-monitor/discussions/new">Ask a new question</a></li>
</ol>
<p>We're here to help! 🚀</p></body></html># Frequently Asked Questions (FAQ)

Quick answers to common questions about PHP Health Monitor.

---

## General Questions

### What is PHP Health Monitor?

PHP Health Monitor is a free, open-source Application Performance Monitoring (APM) tool for PHP applications. It tracks requests, database queries, errors, and performance metrics.

### How is it different from New Relic or Datadog?

| Feature | New Relic/Datadog | PHP Health Monitor |
|---------|-------------------|-------------------|
| **Cost** | $99-299/month | **Free** |
| **Data** | Stored on their servers | **Your infrastructure** |
| **Privacy** | Data leaves your network | **Data stays with you** |
| **Setup** | Complex agent installation | **Simple Composer install** |
| **Frameworks** | Multiple languages | **PHP-focused** |

### Is it production-ready?

Currently in **v1.0.0-dev**. Core features are stable:
- ✅ Request monitoring
- ✅ Query logging
- ✅ Error tracking
- 🚧 Alerts (coming soon)
- 🚧 Advanced analytics (planned)

**Recommendation:** Perfect for small-medium apps. Test thoroughly before using in high-traffic production.

### What's the license?

MIT License - completely free for commercial and personal use.

---

## Installation & Setup

### How do I install it?

```bash
composer require phphealth/monitor
```

For Laravel:
```bash
php artisan health-monitor:install
```

See [Installation Guide](Installation-Guide) for details.

### Do I need to modify my code?

**No!** Monitoring is automatic after installation. Just:
1. Install via Composer
2. Configure (optional)
3. Access dashboard

### Where does it store data?

By default: **SQLite file** in `storage/health-monitor/monitor.db`

You can also use:
- MySQL
- PostgreSQL

### Does it work with my framework?

- ✅ **Laravel** - Full integration
- ✅ **Symfony** - Bundle available
- ✅ **WordPress** - Plugin available
- ✅ **Plain PHP** - Manual setup
- ✅ **Any PHP framework** - Can be integrated

---

## Features & Capabilities

### What does it monitor?

**Automatically collected:**
- HTTP requests (method, URI, time, memory)
- SQL queries (with execution time)
- Errors and exceptions (with stack traces)
- Memory usage

**Coming soon:**
- Cache hit/miss rates
- API calls to external services
- Custom metrics

### Can it detect N+1 queries?

Yes! The database collector automatically detects N+1 query problems:

```php
// Bad code (N+1)
foreach ($users as $user) {
    $user->posts; // Query in loop!
}

// Dashboard shows:
// ⚠️ N+1 detected: 100 similar queries
```

### Does it slow down my application?

**Overhead:** < 5ms per request on average

**Tips to minimize impact:**
- Use sampling for high traffic
- Disable collectors you don't need
- Use MySQL/PostgreSQL for better performance

### Can I export data?

Yes! Via:
1. **API endpoints** - JSON data
2. **Direct database access** - Query SQLite/MySQL
3. **CSV export** (coming soon)

---

## Dashboard

### Where is the dashboard?

Default: `http://your-app.com/health-monitor`

Customize in config:
```php
'dashboard' => [
    'path' => '/my-custom-path',
],
```

### How do I change the login credentials?

In `.env`:
```env
HEALTH_MONITOR_USERNAME=your_username
HEALTH_MONITOR_PASSWORD=your_secure_password
```

⚠️ **Important:** Always change from default `admin/admin`!

### Can I disable authentication?

Yes, but **not recommended** for production:

```php
'dashboard' => [
    'auth' => [
        'enabled' => false,
    ],
],
```

### Does it auto-refresh?

Yes! Every 30 seconds by default.

Configure in:
```php
'dashboard' => [
    'auto_refresh' => 60, // seconds (0 = disabled)
],
```

---

## Data & Privacy

### Where is my data stored?

**Locally on your server** - never sent to external services.

- SQLite: `storage/health-monitor/monitor.db`
- MySQL/PostgreSQL: Your database server

### Can I anonymize IP addresses?

Yes:

```php
'privacy' => [
    'anonymize_ip' => true, // 192.168.1.100 → 192.168.1.xxx
],
```

### How long is data kept?

Default: **7 days**

Configure:
```php
'storage' => [
    'cleanup_days' => 30, // Keep 30 days
],
```

Auto-cleanup runs daily.

### Can I exclude sensitive data?

Yes:

```php
'privacy' => [
    'sanitize_sql' => true, // Remove values from queries
    'exclude_headers' => [
        'Authorization',
        'Cookie',
        'X-API-Key',
    ],
],
```

---

## Performance

### My app is slow after installing - why?

Possible causes:
1. **Too much data** - Enable cleanup or sampling
2. **SQLite locks** - Switch to MySQL/PostgreSQL
3. **All collectors enabled** - Disable unused ones

**Quick fix:**
```php
'performance' => [
    'sampling_rate' => 10, // Monitor only 10%
],
```

### What's sampling?

**Sampling** = monitoring only a percentage of requests.

Example: `sampling_rate => 10` means:
- Monitor 10% of requests
- Ignore 90%
- Reduces overhead dramatically

**When to use:**
- High traffic (> 100 req/min)
- Performance-critical applications
- During traffic spikes

### Does it affect database performance?

Minimal impact if configured properly:

**Good setup:**
- ✅ Use MySQL/PostgreSQL for high traffic
- ✅ Enable cleanup
- ✅ Use sampling
- ✅ Disable unneeded collectors

**Bad setup:**
- ❌ SQLite with 1000+ req/min
- ❌ No cleanup (database grows indefinitely)
- ❌ Monitor 100% of high traffic

---

## Troubleshooting

### Dashboard shows 404

See [Troubleshooting - Dashboard Issues](Troubleshooting#dashboard-shows-404)

Quick fix:
```bash
php artisan route:clear
php artisan config:clear
```

### Queries not showing

See [Troubleshooting - Queries Not Being Logged](Troubleshooting#queries-not-being-logged)

Quick fix:
```php
// config/health-monitor.php
'collectors' => [
    'database' => ['enabled' => true],
],
```

### ServiceProvider not found

See [Troubleshooting - ServiceProvider Not Found](Troubleshooting#serviceprovider-not-found)

Quick fix:
```bash
composer dump-autoload
php artisan config:clear
```

---

## Configuration

### Can I monitor only certain routes?

Yes, by ignoring others:

```php
'collectors' => [
    'request' => [
        'ignore_routes' => [
            'admin/*',
            'api/webhooks/*',
        ],
    ],
],
```

### How do I change slow query threshold?

```php
'collectors' => [
    'database' => [
        'slow_query_threshold' => 50, // milliseconds
    ],
],
```

### Can I disable monitoring temporarily?

Yes:

```env
# In .env
HEALTH_MONITOR_ENABLED=false
```

Or:
```bash
php artisan down --render="errors::503"
```

---

## Alerts

### Are alerts available?

🚧 **Coming in v1.1.0**

Planned features:
- Email alerts
- Slack integration
- Webhook support
- Custom alert rules

### How can I be notified of issues now?

Currently:
1. Check dashboard regularly
2. Use cron to check metrics via API
3. Integrate with external monitoring

Example cron script:
```bash
#!/bin/bash
# Check every 5 minutes
response=$(curl -s http://your-app/health-monitor/api/stats)
error_rate=$(echo $response | jq '.data.error_rate')

if (( $(echo "$error_rate > 5" | bc -l) )); then
    # Send email or notification
    echo "High error rate: $error_rate%" | mail -s "Alert" you@example.com
fi
```

---

## Integration

### Does it work with Laravel Telescope?

Yes! They can run together:

```php
'collectors' => [
    'request' => [
        'ignore_routes' => [
            'telescope/*', // Don't monitor Telescope
        ],
    ],
],
```

### Can I use it with Docker?

Yes! Works perfectly in containerized environments.

Example `docker-compose.yml`:
```yaml
services:
  app:
    volumes:
      - ./storage:/var/www/html/storage
    environment:
      - HEALTH_MONITOR_ENABLED=true
```

### How do I integrate with CI/CD?

Example GitHub Actions:
```yaml
- name: Check Application Health
  run: |
    php artisan health-monitor:status
    # Fail if error rate > 5%
```

---

## Advanced Usage

### Can I create custom collectors?

Yes! Implement `CollectorInterface`:

```php
use PHPHealth\Monitor\Contracts\CollectorInterface;

class CustomCollector implements CollectorInterface
{
    public function start(): void { }
    public function stop(): void { }
    public function collect(): array { return []; }
    public function reset(): void { }
}
```

Register in config:
```php
'collectors' => [
    'custom' => [
        'class' => CustomCollector::class,
        'enabled' => true,
    ],
],
```

### Can I query data programmatically?

Yes, via the API:

```php
use PHPHealth\Monitor\Monitor;

$monitor = app(Monitor::class);
$storage = $monitor->getStorage();

// Get last 100 requests
$requests = $storage->retrieve(['limit' => 100]);

// Get statistics
$stats = $storage->getStats('response_time', [
    'start_date' => strtotime('-24 hours'),
]);
```

### Can I extend the dashboard?

Currently: Limited customization

**Coming soon:**
- Plugin system
- Custom widgets
- Themes

**Current workarounds:**
- Fork and modify
- Use API to build custom dashboard

---

## Contribution

### How can I contribute?

See [[CONTRIBUTING.md](https://github.com/Francielefernandes06/php-health-monitor/blob/main/CONTRIBUTING.md)](https://github.com/Francielefernandes06/php-health-monitor/blob/main/CONTRIBUTING.md)

Ways to help:
- 🐛 Report bugs
- 💡 Suggest features
- 📝 Improve documentation
- 💻 Submit pull requests
- ⭐ Star the repo!

### Where's the roadmap?

See [Roadmap](Roadmap) page.

---

## Comparison

### vs Laravel Telescope

| Feature | Telescope | PHP Health Monitor |
|---------|-----------|-------------------|
| Framework | Laravel only | Any PHP |
| Purpose | Development debugging | Production monitoring |
| Storage | Database | SQLite/MySQL/PostgreSQL |
| Data retention | Manual | Automatic cleanup |
| Performance impact | Higher | Lower (with sampling) |

**Use both?** Yes! Telescope for development, Health Monitor for production.

### vs Sentry

| Feature | Sentry | PHP Health Monitor |
|---------|--------|-------------------|
| Focus | Error tracking | Full APM |
| Cost | Free tier limited | Completely free |
| Data | Their servers | Your infrastructure |
| Setup | Simple | Simple |
| Features | Rich error context | Request/query/error monitoring |

**Use both?** Yes! Sentry for error aggregation, Health Monitor for performance.

---

## Getting Help

### Documentation

- 📖 [Installation Guide](Installation-Guide)
- ⚙️ [Configuration Reference](Configuration-Reference)
- 🐛 [Troubleshooting](Troubleshooting)
- 🗺️ [Roadmap](Roadmap)

### Community

- 💬 [[GitHub Discussions](https://github.com/Francielefernandes06/php-health-monitor/discussions)](https://github.com/Francielefernandes06/php-health-monitor/discussions)
- 🐛 [[Issue Tracker](https://github.com/Francielefernandes06/php-health-monitor/issues)](https://github.com/Francielefernandes06/php-health-monitor/issues)

### Contact

- 📧 Email: support@phphealth.dev
- 🐦 Twitter: @phphealth

---

## Still Have Questions?

**Didn't find your answer?**

1. Search [[existing issues](https://github.com/Francielefernandes06/php-health-monitor/issues)](https://github.com/Francielefernandes06/php-health-monitor/issues)
2. Check [[discussions](https://github.com/Francielefernandes06/php-health-monitor/discussions)](https://github.com/Francielefernandes06/php-health-monitor/discussions)
3. [[Ask a new question](https://github.com/Francielefernandes06/php-health-monitor/discussions/new)](https://github.com/Francielefernandes06/php-health-monitor/discussions/new)

We're here to help! 🚀