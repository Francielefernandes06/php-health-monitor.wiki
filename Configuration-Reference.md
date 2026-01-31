<html><head></head><body><h1>Configuration Reference</h1>
<p>Complete reference for all configuration options in PHP Health Monitor.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="#basic-configuration">Basic Configuration</a></li>
<li><a href="#storage-options">Storage Options</a></li>
<li><a href="#collectors-configuration">Collectors Configuration</a></li>
<li><a href="#dashboard-settings">Dashboard Settings</a></li>
<li><a href="#alerts-configuration">Alerts Configuration</a></li>
<li><a href="#performance-settings">Performance Settings</a></li>
<li><a href="#privacy--security">Privacy &amp; Security</a></li>
<li><a href="#environment-variables">Environment Variables</a></li>
</ul>
<hr>
<h2>Basic Configuration</h2>
<h3>Enable/Disable Monitoring</h3>
<pre><code class="language-php">'enabled' =&gt; env('HEALTH_MONITOR_ENABLED', true),
</code></pre>
<p><strong>Type:</strong> <code>boolean</code><br>
<strong>Default:</strong> <code>true</code><br>
<strong>Environment:</strong> <code>HEALTH_MONITOR_ENABLED</code></p>
<p>Master switch to enable or disable all monitoring.</p>
<p><strong>Example:</strong></p>
<pre><code class="language-env"># Disable in testing
HEALTH_MONITOR_ENABLED=false
</code></pre>
<hr>
<h2>Storage Options</h2>
<h3>Driver Selection</h3>
<pre><code class="language-php">'storage' =&gt; [
    'driver' =&gt; 'sqlite', // 'sqlite', 'mysql', 'postgresql'
],
</code></pre>
<p><strong>Type:</strong> <code>string</code><br>
<strong>Options:</strong> <code>sqlite</code>, <code>mysql</code>, <code>postgresql</code><br>
<strong>Default:</strong> <code>sqlite</code></p>
<p>Choose which database to use for storing monitoring data.</p>
<h3>SQLite Configuration</h3>
<pre><code class="language-php">'storage' =&gt; [
    'driver' =&gt; 'sqlite',
    'database_path' =&gt; storage_path('health-monitor/monitor.db'),
],
</code></pre>
<p><strong>Options:</strong></p>

Key | Type | Default | Description
-- | -- | -- | --
database_path | string | storage_path('health-monitor/monitor.db') | Path to SQLite file


<p><strong>Examples:</strong></p>
<pre><code class="language-php">// IP: 192.168.1.100 → 192.168.1.xxx
'anonymize_ip' =&gt; true,

// SQL: SELECT * FROM users WHERE email = 'user@example.com'
//   →  SELECT * FROM users WHERE email = '[REDACTED]'
'sanitize_sql' =&gt; true,
</code></pre>
<hr>
<h2>Environment Variables</h2>
<h3>Complete List</h3>
<pre><code class="language-env"># General
HEALTH_MONITOR_ENABLED=true

# Storage
HEALTH_MONITOR_STORAGE_DRIVER=sqlite
HEALTH_MONITOR_DB_PATH=./storage/health-monitor.db

# MySQL/PostgreSQL
HEALTH_MONITOR_DB_HOST=127.0.0.1
HEALTH_MONITOR_DB_PORT=3306
HEALTH_MONITOR_DB_NAME=health_monitor
HEALTH_MONITOR_DB_USER=root
HEALTH_MONITOR_DB_PASS=secret

# Dashboard
HEALTH_MONITOR_DASHBOARD_ENABLED=true
HEALTH_MONITOR_DASHBOARD_PATH=/health-monitor
HEALTH_MONITOR_USERNAME=admin
HEALTH_MONITOR_PASSWORD=secure-password-here

# Alerts
HEALTH_MONITOR_ALERTS_ENABLED=false
HEALTH_MONITOR_ALERT_EMAIL=team@example.com
HEALTH_MONITOR_SLACK_WEBHOOK=https://hooks.slack.com/...
HEALTH_MONITOR_SLACK_CHANNEL=#monitoring

# Cleanup
HEALTH_MONITOR_CLEANUP_DAYS=7
</code></pre>
<hr>
<h2>Configuration Examples</h2>
<h3>Development Environment</h3>
<pre><code class="language-php">return [
    'enabled' =&gt; true,
    'storage' =&gt; [
        'driver' =&gt; 'sqlite',
        'cleanup_days' =&gt; 3,
    ],
    'collectors' =&gt; [
        'request' =&gt; [
            'slow_threshold' =&gt; 500,
        ],
        'database' =&gt; [
            'slow_query_threshold' =&gt; 50,
        ],
    ],
    'performance' =&gt; [
        'sampling_rate' =&gt; 100, // Monitor everything
    ],
];
</code></pre>
<h3>Production Environment</h3>
<pre><code class="language-php">return [
    'enabled' =&gt; env('HEALTH_MONITOR_ENABLED', true),
    'storage' =&gt; [
        'driver' =&gt; 'mysql',
        'cleanup_days' =&gt; 30,
    ],
    'collectors' =&gt; [
        'request' =&gt; [
            'slow_threshold' =&gt; 1000,
            'ignore_routes' =&gt; [
                'health-monitor/*',
                'api/webhooks/*',
            ],
        ],
        'database' =&gt; [
            'slow_query_threshold' =&gt; 100,
        ],
    ],
    'alerts' =&gt; [
        'enabled' =&gt; true,
        'channels' =&gt; ['slack', 'email'],
    ],
    'performance' =&gt; [
        'sampling_rate' =&gt; 10, // High traffic
        'async' =&gt; true,
    ],
    'privacy' =&gt; [
        'anonymize_ip' =&gt; true,
        'sanitize_sql' =&gt; true,
    ],
];
</code></pre>
<h3>High Traffic Configuration</h3>
<pre><code class="language-php">return [
    'storage' =&gt; [
        'driver' =&gt; 'postgresql',
        'cleanup_days' =&gt; 7,
    ],
    'performance' =&gt; [
        'sampling_rate' =&gt; 1, // Only 1%!
        'buffer_size' =&gt; 500,
        'async' =&gt; true,
    ],
    'collectors' =&gt; [
        'request' =&gt; [
            'slow_threshold' =&gt; 2000,
        ],
        'database' =&gt; [
            'slow_query_threshold' =&gt; 200,
        ],
    ],
];
</code></pre>
<hr>
<h2>Best Practices</h2>
<h3>1. Environment-Specific Config</h3>
<pre><code class="language-php">// Use environment variables
'enabled' =&gt; env('HEALTH_MONITOR_ENABLED', true),

// Different settings per environment
'storage' =&gt; [
    'cleanup_days' =&gt; app()-&gt;environment('production') ? 30 : 7,
],
</code></pre>
<h3>2. Security</h3>
<ul>
<li>✅ Always change default password</li>
<li>✅ Use HTTPS for dashboard access</li>
<li>✅ Enable IP whitelisting if possible</li>
<li>✅ Regularly rotate credentials</li>
</ul>
<h3>3. Performance</h3>
<ul>
<li>✅ Use MySQL/PostgreSQL for high traffic</li>
<li>✅ Enable sampling for &gt; 1000 req/min</li>
<li>✅ Increase cleanup frequency</li>
<li>✅ Monitor storage size</li>
</ul>
<h3>4. Privacy</h3>
<ul>
<li>✅ Anonymize IPs in production</li>
<li>✅ Sanitize sensitive SQL values</li>
<li>✅ Exclude authentication headers</li>
<li>✅ Review logged data regularly</li>
</ul>
<hr>
<h2>Next Steps</h2>
<ul>
<li>📖 <a>Installation Guide</a></li>
<li>🐛 <a>Troubleshooting</a></li>
<li>❓ <a>FAQ</a></li>
</ul>
<hr>
<p><strong>Questions?</strong> <a href="https://github.com/Francielefernandes06/php-health-monitor/issues">Open an issue</a></p></body></html>