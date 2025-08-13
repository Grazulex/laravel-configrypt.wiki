# 💡 Basic Usage

This guide covers the fundamental usage patterns of Laravel Configrypt for encrypting and decrypting environment variables.

## Quick Start Options

Laravel Configrypt provides **multiple ways** to access decrypted values, each suited for different migration strategies and use cases.

### 🚨 Important: Configuration Files

**For Laravel configuration files** (like `config/database.php`), you must use `configrypt_value()` due to Laravel's bootstrap order. See [Configuration Files Integration](Configuration-Files-Integration) for details.

```php
// config/database.php - MUST use configrypt_value()
'password' => configrypt_value(env('DB_PASSWORD'), ''),
```

### Option 1: Auto-Decryption (Recommended for Application Code)

Enable automatic decryption to make encrypted environment variables work seamlessly with Laravel's `env()` function:

```env
# Add to .env file
CONFIGRYPT_AUTO_DECRYPT=true
```

With auto-decryption enabled, your existing code continues to work:

```php
// Your existing env() calls work normally
$dbPassword = env('DB_PASSWORD');        // Returns decrypted value
$apiKey = env('STRIPE_SECRET');         // Returns decrypted value
$jwtSecret = env('JWT_SECRET');         // Returns decrypted value
```

### Option 2: Helper Functions

Use the dedicated helper functions for explicit decryption:

```php
// Primary helper function
$dbPassword = configrypt_env('DB_PASSWORD');
$apiKey = configrypt_env('STRIPE_SECRET', 'default-fallback');

// Alias for consistency
$jwtSecret = encrypted_env('JWT_SECRET');
```

### Option 3: Str Macro (Easy Migration)

Use the `Str` macro for easy migration from existing `env()` calls:

```php
use Illuminate\Support\Str;

$dbPassword = Str::decryptEnv('DB_PASSWORD');
$apiKey = Str::decryptEnv('STRIPE_SECRET');
```

### Option 4: configrypt_value() for Configuration Files

For Laravel configuration files, use `configrypt_value()` to handle the bootstrap order issue:

```php
// config/database.php
'password' => configrypt_value(env('DB_PASSWORD'), ''),

// config/services.php
'stripe' => [
    'secret' => configrypt_value(env('STRIPE_SECRET'), ''),
],
```

**Why configrypt_value()?** Laravel loads config files before service providers register, so `configrypt_env()` isn't available yet. `configrypt_value()` creates a lazy-loaded value that decrypts only when accessed.

👉 **Learn more:** [Configuration Files Integration](Configuration-Files-Integration)

### Option 5: Facades

### Option 5: Facades

Use the facades for more control and additional functionality:

```php
use LaravelConfigrypt\Facades\ConfigryptEnv;
use LaravelConfigrypt\Facades\Configrypt;

// Environment-specific facade
$dbPassword = ConfigryptEnv::get('DB_PASSWORD');

// Main encryption facade  
$isEncrypted = Configrypt::isEncrypted($someValue);
$decrypted = Configrypt::decrypt($encryptedValue);
```

## Encrypting Values

### Using Artisan Command

The easiest way to encrypt a value is using the provided Artisan command:

```bash
php artisan configrypt:encrypt "my-secret-value"
```

Output:
```
Encrypted value:
ENC:gk9AvRZgx6Jyds7K2uFctw==

You can now use this encrypted value in your .env file:
SOME_SECRET=ENC:gk9AvRZgx6Jyds7K2uFctw==
```

### Encrypt Multiple Values

```bash
php artisan configrypt:encrypt "secret1" "secret2" "secret3"
```

### Using the Facade

You can also encrypt values programmatically:

```php
use LaravelConfigrypt\Facades\Configrypt;

$encrypted = Configrypt::encrypt('my-secret-value');
// Returns: ENC:gk9AvRZgx6Jyds7K2uFctw==
```

### Using the Service

Inject the service directly:

```php
use LaravelConfigrypt\Services\ConfigryptService;

class MyController extends Controller
{
    public function __construct(private ConfigryptService $configrypt)
    {
    }

    public function encryptValue()
    {
        $encrypted = $this->configrypt->encrypt('my-secret-value');
        return $encrypted;
    }
}
```

## Adding Encrypted Values to .env

Once you have an encrypted value, add it to your `.env` file:

```env
# Database credentials
DB_PASSWORD=ENC:gk9AvRZgx6Jyds7K2uFctw==

# API keys
STRIPE_SECRET=ENC:AbCdEfGhIjKlMnOpQrStUvWxYz==
MAILGUN_SECRET=ENC:XyZ123AbC456DeF789GhI012JkL==

# Other sensitive data
JWT_SECRET=ENC:MnOpQrStUvWxYzAbCdEfGhIjKl==
APP_SECRET=ENC:QrStUvWxYzAbCdEfGhIjKlMnOp==
```

## Using Encrypted Values

### Method 1: Auto-Decryption (Recommended)

With `CONFIGRYPT_AUTO_DECRYPT=true` in your `.env` file, encrypted values are automatically decrypted:

```php
// Your existing env() calls work normally - no code changes needed!
$dbPassword = env('DB_PASSWORD');           // Returns decrypted value
$stripeSecret = env('STRIPE_SECRET');       // Returns decrypted value

// Also works with config files
$dbPassword = config('database.connections.mysql.password');
```

### Method 2: Helper Functions

Use helper functions for explicit control:

```php
// Primary helper function with fallback
$dbPassword = configrypt_env('DB_PASSWORD', 'fallback-password');

// Alias function
$apiKey = encrypted_env('STRIPE_SECRET');

// Check if value exists
if (configrypt_env('OPTIONAL_SECRET')) {
    // Handle optional encrypted value
}
```

### Method 3: Manual Decryption

For fine-grained control:

```php
use LaravelConfigrypt\Facades\Configrypt;

// Get raw encrypted value
$encrypted = env('DB_PASSWORD'); // Returns: ENC:gk9AvRZgx6Jyds7K2uFctw==

// Check if it's encrypted
if (Configrypt::isEncrypted($encrypted)) {
    $decrypted = Configrypt::decrypt($encrypted);
}
```

## Common Usage Patterns

### Database Configuration

```env
# In .env
DB_PASSWORD=ENC:gk9AvRZgx6Jyds7K2uFctw==
```

```php
// In config/database.php
'mysql' => [
    'driver' => 'mysql',
    'host' => env('DB_HOST', '127.0.0.1'),
    'port' => env('DB_PORT', '3306'),
    'database' => env('DB_DATABASE', 'forge'),
    'username' => env('DB_USERNAME', 'forge'),
    'password' => env('DB_PASSWORD', ''), // Automatically decrypted
],
```

### Mail Configuration

```env
# In .env
MAIL_PASSWORD=ENC:AbCdEfGhIjKlMnOpQrStUvWxYz==
```

```php
// In config/mail.php
'mailers' => [
    'smtp' => [
        'transport' => 'smtp',
        'host' => env('MAIL_HOST', 'smtp.mailgun.org'),
        'port' => env('MAIL_PORT', 587),
        'username' => env('MAIL_USERNAME'),
        'password' => env('MAIL_PASSWORD'), // Automatically decrypted
    ],
],
```

### API Keys in Services

```php
class StripeService
{
    private string $secretKey;

    public function __construct()
    {
        // Auto-decryption approach
        $this->secretKey = env('STRIPE_SECRET');
        
        // Or explicit helper approach
        $this->secretKey = configrypt_env('STRIPE_SECRET');
    }
}
```

### Custom Configuration Files

```php
// In config/services.php
return [
    'stripe' => [
        'model' => env('STRIPE_MODEL', App\Models\User::class),
        'key' => env('STRIPE_KEY'),
        'secret' => env('STRIPE_SECRET'), // Automatically decrypted
    ],
    
    'mailgun' => [
        'domain' => env('MAILGUN_DOMAIN'),
        'secret' => env('MAILGUN_SECRET'), // Automatically decrypted
    ],
];
```

## Error Handling

### Graceful Fallbacks

```php
// With fallback values
$apiKey = configrypt_env('API_KEY', 'default-key');

// Check for existence
if (!configrypt_env('OPTIONAL_KEY')) {
    // Handle missing key
    throw new Exception('Required API key not found');
}
```

### Validation

```php
use LaravelConfigrypt\Facades\Configrypt;

$encrypted = env('DB_PASSWORD');

if (!Configrypt::isEncrypted($encrypted)) {
    throw new Exception('Database password must be encrypted');
}
```

## Best Practices

### 1. Use Auto-Decryption for Simplicity

```env
CONFIGRYPT_AUTO_DECRYPT=true
```

This allows your existing code to work without changes.

### 2. Encrypt All Sensitive Values

```env
# Good - all secrets encrypted
DB_PASSWORD=ENC:encrypted-value
API_SECRET=ENC:encrypted-value
JWT_SECRET=ENC:encrypted-value

# Avoid - mixed encrypted/plain values
DB_PASSWORD=ENC:encrypted-value
API_SECRET=plain-text-secret  # Security risk
```

### 3. Use Meaningful Variable Names

```env
# Good - clear naming
STRIPE_SECRET_KEY=ENC:encrypted-value
MAILGUN_API_SECRET=ENC:encrypted-value

# Avoid - unclear naming
SECRET1=ENC:encrypted-value
KEY2=ENC:encrypted-value
```

### 4. Document Your Encrypted Variables

```env
# Database credentials
DB_PASSWORD=ENC:encrypted-db-password

# Third-party API keys
STRIPE_SECRET=ENC:encrypted-stripe-secret
MAILGUN_SECRET=ENC:encrypted-mailgun-secret

# Application secrets
JWT_SECRET=ENC:encrypted-jwt-secret
```

## Next Steps

Now that you understand basic usage:

1. [⚙️ Configuration Files Integration](Configuration-Files-Integration) - **Essential for Laravel config files**
2. [🔧 Explore advanced patterns](Advanced-Usage)
3. [🛠️ Learn Artisan commands](Artisan-Commands)
4. [🎓 Check out examples](Examples)
5. [🔒 Review security guide](Security)

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
