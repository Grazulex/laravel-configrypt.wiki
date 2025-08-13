# ⚙️ Configuration Files Integration

**Using `configrypt_value()` for Encrypted Values in Laravel Configuration Files**

Complete guide to solving the bootstrap order issue and safely using encrypted values in Laravel config files.

## 🚨 Important: Bootstrap Order Issue

Laravel loads configuration files **before** service providers are registered, which means `configrypt_env()` returns `null` in config files. The `configrypt_value()` function solves this critical issue.

### Bootstrap Sequence Problem

```mermaid
graph TD
    A[Load Environment Variables] --> B[Load Configuration Files]
    B --> C[Register Service Providers]
    C --> D[Boot Service Providers]
    
    B2[Your config/database.php runs here] --> B
    C2[Configrypt package registers here] --> C
    
    style B2 fill:#ff6b6b
    style C2 fill:#51cf66
```

❌ **Problem**: `configrypt_env()` not available in step 2  
✅ **Solution**: `configrypt_value()` creates lazy-loaded values

## Quick Start

### ❌ Old Way (Broken)
```php
// config/database.php - This FAILS during bootstrap
'password' => configrypt_env('DB_PASSWORD', ''),
```

### ✅ New Way (Correct)
```php
// config/database.php - This WORKS during bootstrap
'password' => configrypt_value(env('DB_PASSWORD'), ''),
```

## The `configrypt_value()` Function

### Syntax
```php
configrypt_value($encryptedValue, $default = null)
```

### Parameters
- **`$encryptedValue`**: The encrypted value (usually from `env()`)
- **`$default`**: Fallback value if decryption fails (optional)

### How It Works

```php
$configValue = configrypt_value('ENC:encrypted_data', 'fallback');

// 1. No decryption happens here - just stores encrypted value
config(['database.password' => $configValue]);

// 2. Decryption happens only when accessed
$password = config('database.password'); // NOW it decrypts
```

## Real-World Examples

### Database Configuration

```php
// config/database.php
return [
    'connections' => [
        'mysql' => [
            'driver' => 'mysql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE', 'laravel'),
            'username' => env('DB_USERNAME', 'root'),
            'password' => configrypt_value(env('DB_PASSWORD'), ''),
        ],
        
        'pgsql' => [
            'driver' => 'pgsql',
            'host' => env('PGSQL_HOST', '127.0.0.1'),
            'database' => env('PGSQL_DATABASE', 'laravel'),
            'username' => env('PGSQL_USERNAME', 'postgres'),
            'password' => configrypt_value(env('PGSQL_PASSWORD'), ''),
        ],
    ],
    
    'redis' => [
        'default' => [
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'password' => configrypt_value(env('REDIS_PASSWORD'), null),
            'port' => env('REDIS_PORT', '6379'),
        ],
    ],
];
```

### Mail Configuration

```php
// config/mail.php
return [
    'mailers' => [
        'smtp' => [
            'transport' => 'smtp',
            'host' => env('MAIL_HOST', 'smtp.mailgun.org'),
            'port' => env('MAIL_PORT', 587),
            'username' => env('MAIL_USERNAME'),
            'password' => configrypt_value(env('MAIL_PASSWORD'), ''),
        ],
        
        'mailgun' => [
            'domain' => env('MAILGUN_DOMAIN'),
            'secret' => configrypt_value(env('MAILGUN_SECRET'), ''),
        ],
        
        'postmark' => [
            'token' => configrypt_value(env('POSTMARK_TOKEN'), ''),
        ],
    ],
];
```

### Services Configuration

```php
// config/services.php
return [
    'stripe' => [
        'model' => App\Models\User::class,
        'key' => env('STRIPE_KEY'),
        'secret' => configrypt_value(env('STRIPE_SECRET'), ''),
        'webhook' => [
            'secret' => configrypt_value(env('STRIPE_WEBHOOK_SECRET'), ''),
        ],
    ],
    
    'github' => [
        'client_id' => env('GITHUB_CLIENT_ID'),
        'client_secret' => configrypt_value(env('GITHUB_CLIENT_SECRET'), ''),
    ],
    
    'google' => [
        'client_id' => env('GOOGLE_CLIENT_ID'),
        'client_secret' => configrypt_value(env('GOOGLE_CLIENT_SECRET'), ''),
    ],
    
    'aws' => [
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => configrypt_value(env('AWS_SECRET_ACCESS_KEY'), ''),
        'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    ],
];
```

### Custom Configuration

```php
// config/api.php
return [
    'third_party' => [
        'payment_gateway' => [
            'merchant_id' => env('PAYMENT_MERCHANT_ID'),
            'api_key' => configrypt_value(env('PAYMENT_API_KEY'), ''),
            'webhook_secret' => configrypt_value(env('PAYMENT_WEBHOOK_SECRET'), ''),
        ],
        
        'analytics' => [
            'tracking_id' => env('ANALYTICS_TRACKING_ID'),
            'api_secret' => configrypt_value(env('ANALYTICS_API_SECRET'), ''),
        ],
    ],
];
```

## Security Benefits

### 🔒 Config Cache Security

The most important security benefit is during `php artisan config:cache`:

#### ❌ Before (Unsafe)
```php
// Using regular helper - DANGEROUS with config:cache
'password' => configrypt_env('DB_PASSWORD'),
```

**Cache file contains:**
```php
'password' => 'my-secret-password', // ❌ Plain text exposed!
```

#### ✅ After (Secure)
```php
// Using configrypt_value() - SAFE with config:cache
'password' => configrypt_value(env('DB_PASSWORD'), ''),
```

**Cache file contains:**
```php
'password' => ConfigValue::__set_state([
    'encryptedValue' => 'ENC:encrypted_data...',
    'default' => '',
]), // ✅ Still encrypted!
```

### Key Security Features

1. **Lazy Decryption** - Values only decrypt when accessed
2. **Cache Safety** - Encrypted values remain encrypted in config cache
3. **Memory Protection** - No sensitive data in memory until needed
4. **Serialization Safety** - Handles `config:cache` properly

## Advanced Usage Patterns

### Conditional Defaults

```php
// Different defaults based on environment
'api_key' => configrypt_value(
    env('THIRD_PARTY_API_KEY'),
    app()->environment('local') ? 'dev-key' : null
),

// Database password with environment-specific fallback
'password' => configrypt_value(
    env('DB_PASSWORD'),
    app()->environment('testing') ? 'test' : ''
),
```

### Multiple Environment Support

```php
// config/database.php
$connections = [];

// Production database
$connections['mysql'] = [
    'driver' => 'mysql',
    'host' => env('DB_HOST', '127.0.0.1'),
    'database' => env('DB_DATABASE', 'laravel'),
    'username' => env('DB_USERNAME', 'root'),
    'password' => configrypt_value(env('DB_PASSWORD'), ''),
];

// Read-only replica
if (env('DB_READONLY_HOST')) {
    $connections['mysql_readonly'] = [
        'driver' => 'mysql',
        'host' => env('DB_READONLY_HOST'),
        'database' => env('DB_READONLY_DATABASE', env('DB_DATABASE')),
        'username' => env('DB_READONLY_USERNAME', env('DB_USERNAME')),
        'password' => configrypt_value(env('DB_READONLY_PASSWORD'), ''),
    ];
}

// Analytics database
if (env('ANALYTICS_DB_HOST')) {
    $connections['analytics'] = [
        'driver' => 'mysql',
        'host' => env('ANALYTICS_DB_HOST'),
        'database' => env('ANALYTICS_DB_DATABASE'),
        'username' => env('ANALYTICS_DB_USERNAME'),
        'password' => configrypt_value(env('ANALYTICS_DB_PASSWORD'), ''),
    ];
}

return ['connections' => $connections];
```

## Error Handling and Debugging

### Graceful Error Handling

```php
// Fail silently with empty password
'password' => configrypt_value(env('OPTIONAL_PASSWORD'), ''),

// Fail with null (will cause connection error if required)
'password' => configrypt_value(env('REQUIRED_PASSWORD'), null),

// Provide development fallback
'api_secret' => configrypt_value(
    env('API_SECRET'),
    app()->environment('local') ? 'dev-secret' : null
),
```

### Debugging ConfigValue Objects

```php
// In tinker or debugging
$configValue = configrypt_value('ENC:data...', 'fallback');

// Inspect the object
dump($configValue);

// Get the decrypted value manually
$decrypted = $configValue->getValue();

// Check if it's encrypted
$isEncrypted = str_starts_with((string)$configValue, 'ENC:');
```

### Common Error Messages

#### "Encryption key cannot be empty"
```bash
# Ensure you have encryption key set
CONFIGRYPT_KEY=your-32-character-key-here
# OR
APP_KEY=base64:your-laravel-app-key
```

#### ConfigValue object instead of string
```php
// ❌ This shows ConfigValue object
$value = configrypt_value(env('SECRET'), '');
var_dump($value);

// ✅ This shows decrypted string
$value = (string) configrypt_value(env('SECRET'), '');
var_dump($value);

// ✅ Laravel handles this automatically in config
$secret = config('services.stripe.secret'); // Auto-converts to string
```

## Performance Considerations

### Lazy Loading Benefits

```php
// These ConfigValue objects are lightweight
$db_password = configrypt_value(env('DB_PASSWORD'), '');
$api_key = configrypt_value(env('API_KEY'), '');
$webhook_secret = configrypt_value(env('WEBHOOK_SECRET'), '');

// Decryption only happens when accessed
$actualPassword = config('database.connections.mysql.password');
// Only $db_password decrypts here, others remain encrypted
```

### Caching Strategy

```php
// Values are cached after first decryption
$password1 = config('database.connections.mysql.password'); // Decrypts
$password2 = config('database.connections.mysql.password'); // Uses cache
```

### Memory Efficiency

- ✅ Minimal memory footprint during bootstrap
- ✅ Decryption only when needed
- ✅ Automatic garbage collection of unused values
- ✅ No performance impact on unused encrypted config

## Migration Guide

### Step 1: Identify Config Files Using configrypt_env()

```bash
# Find config files using configrypt_env()
grep -r "configrypt_env" config/
```

### Step 2: Replace with configrypt_value()

```php
// Before
'password' => configrypt_env('DB_PASSWORD', ''),

// After  
'password' => configrypt_value(env('DB_PASSWORD'), ''),
```

### Step 3: Test with Config Cache

```bash
# Clear existing cache
php artisan config:clear

# Test without cache
php artisan tinker
> config('database.connections.mysql.password')

# Test with cache
php artisan config:cache
> config('database.connections.mysql.password')

# Verify cache contents
cat bootstrap/cache/config.php | grep -A5 -B5 "ConfigValue"
```

### Step 4: Update Documentation

Update your team's documentation to use `configrypt_value()` in config files and `configrypt_env()` in application code.

## Best Practices

### 1. Always Use env() as Input

```php
// ✅ Good - Get encrypted value from environment
'password' => configrypt_value(env('DB_PASSWORD'), ''),

// ❌ Bad - Don't hardcode encrypted values
'password' => configrypt_value('ENC:hardcoded...', ''),
```

### 2. Provide Appropriate Defaults

```php
// ✅ Empty string for optional secrets
'password' => configrypt_value(env('REDIS_PASSWORD'), ''),

// ✅ Null for required secrets (will fail if missing)
'api_key' => configrypt_value(env('REQUIRED_API_KEY'), null),

// ✅ Development fallback
'webhook_secret' => configrypt_value(
    env('WEBHOOK_SECRET'),
    app()->environment('local') ? 'dev-webhook' : null
),
```

### 3. Test Config Caching

```php
// Always test your configuration with caching enabled
php artisan config:cache

// Verify encrypted values work correctly
php artisan tinker
> config('services.stripe.secret') // Should return decrypted value
```

### 4. Use in Application Code

```php
// In controllers, services, jobs, etc. - both work:
class PaymentController extends Controller
{
    public function process()
    {
        // Method 1: Via config (recommended)
        $stripeSecret = config('services.stripe.secret');
        
        // Method 2: Direct helper (also works)
        $stripeSecret = configrypt_env('STRIPE_SECRET');
        
        // Both return the same decrypted value
    }
}
```

## Hardware Security Considerations

For ultra-high security environments:

- ✅ Encrypted values never written to disk (even in config cache)
- ✅ Runtime-only decryption minimizes exposure window
- ✅ Suitable for environments where filesystem access is a concern
- ✅ Compatible with hardware security modules (HSMs)

For even higher security, consider compiled extensions that handle decryption outside PHP userland.

## Next Steps

- [🗄️ Database Configuration](Database-Configuration) - Specific database credential examples
- [🔑 API Keys Management](API-Keys-Management) - Third-party service integration
- [⚙️ Configuration](Configuration) - Complete package configuration
- [🚨 Troubleshooting](Troubleshooting) - Common configuration issues

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
