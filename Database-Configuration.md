# 🗄️ Database Configuration

Complete guide to encrypting and using database credentials with Laravel Configrypt.

## Overview

Database credentials are among the most sensitive pieces of information in your application. Laravel Configrypt provides seamless encryption for all database-related secrets including passwords, hosts, and connection strings.

## Basic Database Encryption

### Step 1: Encrypt Database Credentials

```bash
# Encrypt your database password
php artisan configrypt:encrypt "your-database-password"
# Output: ENC:gk9AvRZgx6Jyds7K2uFctw==

# Encrypt host if sensitive
php artisan configrypt:encrypt "mysql.internal.company.com"
# Output: ENC:AbCdEfGhIjKlMnOpQrStUvWxYz==
```

### Step 2: Update .env File

```env
# Basic database configuration
DB_CONNECTION=mysql
DB_HOST=ENC:AbCdEfGhIjKlMnOpQrStUvWxYz==
DB_PORT=3306
DB_DATABASE=laravel_production
DB_USERNAME=laravel_user
DB_PASSWORD=ENC:gk9AvRZgx6Jyds7K2uFctw==

# Enable auto-decryption for seamless usage
CONFIGRYPT_AUTO_DECRYPT=true
```

### Step 3: Laravel Configuration

With auto-decryption enabled, your `config/database.php` remains unchanged:

```php
<?php

return [
    'default' => env('DB_CONNECTION', 'mysql'),
    
    'connections' => [
        'mysql' => [
            'driver' => 'mysql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE', 'forge'),
            'username' => env('DB_USERNAME', 'forge'),
            'password' => env('DB_PASSWORD', ''), // Automatically decrypted!
            'charset' => 'utf8mb4',
            'collation' => 'utf8mb4_unicode_ci',
            'prefix' => '',
            'strict' => true,
            'engine' => null,
        ],
    ],
];
```

## Multi-Database Setup

### Complete Multi-Database Example

```env
# Primary Database (MySQL)
DB_CONNECTION=mysql
DB_HOST=ENC:encrypted-primary-host
DB_PORT=3306
DB_DATABASE=laravel_production
DB_USERNAME=laravel_user
DB_PASSWORD=ENC:encrypted-primary-password

# Read-Only Replica Database
DB_READONLY_HOST=ENC:encrypted-readonly-host
DB_READONLY_PORT=3306
DB_READONLY_DATABASE=laravel_production
DB_READONLY_USERNAME=readonly_user
DB_READONLY_PASSWORD=ENC:encrypted-readonly-password

# Analytics Database (PostgreSQL)
DB_ANALYTICS_CONNECTION=pgsql
DB_ANALYTICS_HOST=ENC:encrypted-analytics-host
DB_ANALYTICS_PORT=5432
DB_ANALYTICS_DATABASE=analytics
DB_ANALYTICS_USERNAME=analytics_user
DB_ANALYTICS_PASSWORD=ENC:encrypted-analytics-password

# Testing Database
DB_TESTING_HOST=localhost
DB_TESTING_DATABASE=laravel_testing
DB_TESTING_USERNAME=testing_user
DB_TESTING_PASSWORD=ENC:encrypted-testing-password
```

### Multi-Database Configuration

```php
<?php
// config/database.php

return [
    'default' => env('DB_CONNECTION', 'mysql'),
    
    'connections' => [
        
        // Primary MySQL database
        'mysql' => [
            'driver' => 'mysql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE', 'forge'),
            'username' => env('DB_USERNAME', 'forge'),
            'password' => env('DB_PASSWORD', ''), // Auto-decrypted
            'charset' => 'utf8mb4',
            'collation' => 'utf8mb4_unicode_ci',
            'prefix' => '',
            'strict' => true,
            'engine' => null,
        ],

        // Read-only replica
        'mysql_readonly' => [
            'driver' => 'mysql',
            'host' => env('DB_READONLY_HOST', '127.0.0.1'),
            'port' => env('DB_READONLY_PORT', '3306'),
            'database' => env('DB_READONLY_DATABASE', 'forge'),
            'username' => env('DB_READONLY_USERNAME', 'forge'),
            'password' => env('DB_READONLY_PASSWORD', ''), // Auto-decrypted
            'charset' => 'utf8mb4',
            'collation' => 'utf8mb4_unicode_ci',
            'prefix' => '',
            'strict' => true,
            'engine' => null,
        ],

        // Analytics PostgreSQL database
        'analytics' => [
            'driver' => 'pgsql',
            'host' => env('DB_ANALYTICS_HOST', '127.0.0.1'),
            'port' => env('DB_ANALYTICS_PORT', '5432'),
            'database' => env('DB_ANALYTICS_DATABASE', 'forge'),
            'username' => env('DB_ANALYTICS_USERNAME', 'forge'),
            'password' => env('DB_ANALYTICS_PASSWORD', ''), // Auto-decrypted
            'charset' => 'utf8',
            'prefix' => '',
            'schema' => 'public',
            'sslmode' => 'prefer',
        ],

        // Testing database
        'testing' => [
            'driver' => 'mysql',
            'host' => env('DB_TESTING_HOST', '127.0.0.1'),
            'port' => env('DB_TESTING_PORT', '3306'),
            'database' => env('DB_TESTING_DATABASE', 'testing'),
            'username' => env('DB_TESTING_USERNAME', 'root'),
            'password' => env('DB_TESTING_PASSWORD', ''), // Auto-decrypted
            'charset' => 'utf8mb4',
            'collation' => 'utf8mb4_unicode_ci',
            'prefix' => '',
        ],
    ],
];
```

## Using Multiple Databases

### In Your Models

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class AnalyticsData extends Model
{
    // Use the analytics database connection
    protected $connection = 'analytics';
    protected $table = 'analytics_data';
}

class ReadOnlyReport extends Model
{
    // Use the read-only replica
    protected $connection = 'mysql_readonly';
    protected $table = 'reports';
}
```

### In Your Controllers

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;

class ReportController extends Controller
{
    public function generateReport()
    {
        // Use primary database for writes
        $user = DB::connection('mysql')->table('users')->find(1);
        
        // Use read-only replica for heavy reads
        $reports = DB::connection('mysql_readonly')
            ->table('reports')
            ->where('user_id', $user->id)
            ->get();
            
        // Use analytics database for analytics
        $analytics = DB::connection('analytics')
            ->table('analytics_data')
            ->where('user_id', $user->id)
            ->get();
            
        return view('reports.show', compact('reports', 'analytics'));
    }
}
```

## Redis Configuration

### Encrypted Redis Credentials

```env
# Redis Cache
REDIS_CACHE_HOST=ENC:encrypted-redis-cache-host
REDIS_CACHE_PORT=6379
REDIS_CACHE_PASSWORD=ENC:encrypted-redis-cache-password
REDIS_CACHE_DATABASE=0

# Redis Sessions
REDIS_SESSION_HOST=ENC:encrypted-redis-session-host
REDIS_SESSION_PORT=6379
REDIS_SESSION_PASSWORD=ENC:encrypted-redis-session-password
REDIS_SESSION_DATABASE=1

# Redis Queue
REDIS_QUEUE_HOST=ENC:encrypted-redis-queue-host
REDIS_QUEUE_PORT=6379
REDIS_QUEUE_PASSWORD=ENC:encrypted-redis-queue-password
REDIS_QUEUE_DATABASE=2
```

### Redis Configuration File

```php
<?php
// config/database.php

return [
    // ... other configuration
    
    'redis' => [
        'client' => env('REDIS_CLIENT', 'phpredis'),

        'options' => [
            'cluster' => env('REDIS_CLUSTER', 'redis'),
            'prefix' => env('REDIS_PREFIX', Str::slug(env('APP_NAME', 'laravel'), '_').'_database_'),
        ],

        'default' => [
            'url' => env('REDIS_URL'),
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'), // Auto-decrypted
            'port' => env('REDIS_PORT', '6379'),
            'database' => env('REDIS_DB', '0'),
        ],

        'cache' => [
            'url' => env('REDIS_CACHE_URL'),
            'host' => env('REDIS_CACHE_HOST', '127.0.0.1'),
            'username' => env('REDIS_CACHE_USERNAME'),
            'password' => env('REDIS_CACHE_PASSWORD'), // Auto-decrypted
            'port' => env('REDIS_CACHE_PORT', '6379'),
            'database' => env('REDIS_CACHE_DATABASE', '1'),
        ],

        'sessions' => [
            'url' => env('REDIS_SESSION_URL'),
            'host' => env('REDIS_SESSION_HOST', '127.0.0.1'),
            'username' => env('REDIS_SESSION_USERNAME'),
            'password' => env('REDIS_SESSION_PASSWORD'), // Auto-decrypted
            'port' => env('REDIS_SESSION_PORT', '6379'),
            'database' => env('REDIS_SESSION_DATABASE', '2'),
        ],

        'queue' => [
            'url' => env('REDIS_QUEUE_URL'),
            'host' => env('REDIS_QUEUE_HOST', '127.0.0.1'),
            'username' => env('REDIS_QUEUE_USERNAME'),
            'password' => env('REDIS_QUEUE_PASSWORD'), // Auto-decrypted
            'port' => env('REDIS_QUEUE_PORT', '6379'),
            'database' => env('REDIS_QUEUE_DATABASE', '3'),
        ],
    ],
];
```

## Environment-Specific Configurations

### Production Environment

```env
# .env.production
CONFIGRYPT_KEY=production-32-character-key-here
CONFIGRYPT_AUTO_DECRYPT=true

# Production Database
DB_HOST=ENC:prod-encrypted-mysql-host
DB_DATABASE=laravel_production
DB_USERNAME=prod_laravel_user
DB_PASSWORD=ENC:prod-encrypted-password

# Production Redis
REDIS_CACHE_HOST=ENC:prod-encrypted-redis-host
REDIS_CACHE_PASSWORD=ENC:prod-encrypted-redis-password
```

### Staging Environment

```env
# .env.staging
CONFIGRYPT_KEY=staging-32-character-key-here
CONFIGRYPT_AUTO_DECRYPT=true

# Staging Database
DB_HOST=ENC:staging-encrypted-mysql-host
DB_DATABASE=laravel_staging
DB_USERNAME=staging_laravel_user
DB_PASSWORD=ENC:staging-encrypted-password

# Staging Redis
REDIS_CACHE_HOST=ENC:staging-encrypted-redis-host
REDIS_CACHE_PASSWORD=ENC:staging-encrypted-redis-password
```

## Testing with Encrypted Databases

### Test Configuration

```php
<?php
// tests/TestCase.php

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
    use CreatesApplication;

    protected function setUp(): void
    {
        parent::setUp();
        
        // Enable auto-decryption for tests
        config(['configrypt.auto_decrypt' => true]);
        
        // Use testing database connection
        config(['database.default' => 'testing']);
    }
}
```

### Database Test Example

```php
<?php
// tests/Feature/DatabaseConfigTest.php

namespace Tests\Feature;

use Tests\TestCase;
use Illuminate\Support\Facades\DB;
use LaravelConfigrypt\Facades\Configrypt;

class DatabaseConfigTest extends TestCase
{
    public function test_encrypted_database_credentials_work()
    {
        // Verify database connection works with encrypted credentials
        $this->assertTrue(DB::connection('mysql')->getPdo() instanceof \PDO);
    }
    
    public function test_multiple_database_connections()
    {
        // Test primary database
        $users = DB::connection('mysql')->table('users')->count();
        $this->assertIsInt($users);
        
        // Test read-only database (if configured)
        if (config('database.connections.mysql_readonly')) {
            $reports = DB::connection('mysql_readonly')->table('reports')->count();
            $this->assertIsInt($reports);
        }
    }
    
    public function test_encrypted_values_are_properly_decrypted()
    {
        $password = config('database.connections.mysql.password');
        
        // Should not be encrypted format in config after auto-decryption
        $this->assertFalse(Configrypt::isEncrypted($password));
    }
}
```

## Migration Strategy

### Step-by-Step Migration

1. **Backup current configuration**
```bash
cp .env .env.backup
```

2. **Encrypt existing passwords**
```bash
# Get current password
DB_CURRENT_PASSWORD=$(grep DB_PASSWORD .env | cut -d'=' -f2)

# Encrypt it
php artisan configrypt:encrypt "$DB_CURRENT_PASSWORD"
```

3. **Update .env file**
```env
# Replace plain password with encrypted version
DB_PASSWORD=ENC:your-encrypted-password-here

# Enable auto-decryption
CONFIGRYPT_AUTO_DECRYPT=true
```

4. **Test the connection**
```bash
php artisan tinker
>>> DB::connection()->getPdo()
```

5. **Deploy gradually**
```bash
# Test in staging first
# Then deploy to production
```

## Best Practices

### 1. Encrypt All Sensitive Database Information

```env
# Good - comprehensive encryption
DB_HOST=ENC:encrypted-host
DB_PASSWORD=ENC:encrypted-password
DB_USERNAME=ENC:encrypted-username  # If sensitive

# Avoid - mixed encryption
DB_HOST=plain-host  # Security risk if internal
DB_PASSWORD=ENC:encrypted-password
```

### 2. Use Environment-Specific Keys

```env
# Different keys per environment
# Production
CONFIGRYPT_KEY=prod-key-32-chars-here

# Staging  
CONFIGRYPT_KEY=staging-key-32-chars-here
```

### 3. Monitor Database Connections

```php
// Add to service provider
DB::listen(function ($query) {
    if (app()->environment('local')) {
        logger()->info('Database query executed', [
            'connection' => $query->connection->getName(),
            'time' => $query->time
        ]);
    }
});
```

## Troubleshooting

### Common Issues

**1. Connection Refused**
```bash
# Check if auto-decryption is enabled
grep CONFIGRYPT_AUTO_DECRYPT .env

# Verify decryption works
php artisan tinker
>>> configrypt_env('DB_PASSWORD')
```

**2. Wrong Database**
```bash
# Verify connection name
php artisan tinker
>>> config('database.default')
>>> config('database.connections.mysql.host')
```

**3. Redis Connection Issues**
```bash
# Test Redis connection
php artisan tinker
>>> Redis::ping()
```

## Next Steps

- [🔑 API Keys Management](API-Keys-Management) - Secure API credentials
- [🔄 Multi-Environment Setup](Multi-Environment-Setup) - Environment-specific configs
- [🔒 Security Guide](Security) - Database security best practices

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
