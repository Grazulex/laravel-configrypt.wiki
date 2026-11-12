# 🎓 Examples Collection

This collection contains practical examples demonstrating various use cases for Laravel Configrypt.

## 🚀 Getting Started Examples

Perfect for newcomers to Laravel Configrypt

### [📝 Basic Encryption/Decryption](Basic-Encryption-Examples)
Simple encrypt/decrypt operations with multiple approaches
```php
// Encrypt a value
$encrypted = Configrypt::encrypt('my-secret');

// Decrypt using helper
$decrypted = configrypt_env('SECRET_KEY');
```

### [🔧 Helper Functions & Str Macro](Helper-Functions-Examples)
Comprehensive guide to helper functions and Str macro
```php
// Helper functions
$secret = configrypt_env('API_KEY');
$secret = encrypted_env('API_KEY');

// Str macro for easy migration
$secret = Str::decryptEnv('API_KEY');
```

### [⚡ Auto-Decryption Feature](Auto-Decryption-Examples)
Advanced auto-decryption that bypasses Laravel's env cache
```env
CONFIGRYPT_AUTO_DECRYPT=true
# Now env() calls return decrypted values automatically
```

## 📚 Core Usage Examples

Essential patterns for daily development

### [🗄️ Database Configuration](Database-Configuration)
Encrypting database credentials
```env
DB_PASSWORD=ENC:encrypted-password-hash
DB_HOST=ENC:encrypted-host-value
```

### [🔑 API Keys Management](API-Keys-Management)
Managing third-party API keys securely
```env
STRIPE_SECRET=ENC:encrypted-stripe-key
MAILGUN_SECRET=ENC:encrypted-mailgun-key
OPENAI_API_KEY=ENC:encrypted-openai-key
```

### [📧 Environment Variables](Environment-Variables-Examples)
Working with various environment configurations
```env
# Production
MAIL_PASSWORD=ENC:prod-encrypted-password

# Staging  
MAIL_PASSWORD=ENC:staging-encrypted-password
```

## 🔧 Advanced Examples

For power users and complex scenarios

### [🔄 Multi-Environment Setup](Multi-Environment-Setup)
Different encryption keys per environment
```bash
# Production key
CONFIGRYPT_KEY=prod-32-char-encryption-key

# Staging key
CONFIGRYPT_KEY=staging-32-char-encryption-key
```

### [📦 Batch Operations](Batch-Operations)
Bulk encryption and decryption workflows
```bash
# Encrypt multiple values at once
php artisan configrypt:encrypt "secret1" "secret2" "secret3"
```

### [🔄 Migration Strategies](Migration-Guide)
Migrating from plain to encrypted values
```php
// Before
$api = env('API_KEY');

// After (with auto-decryption)
$api = env('API_KEY'); // Same code, now decrypted!
```

## 🎨 Specialized Use Cases

Domain-specific implementations

### [🔐 Key Rotation](Key-Rotation)
Best practices for rotating encryption keys
```bash
# Re-encrypt all .env values with a new key (backup + confirmation)
php artisan configrypt:rotate-keys --new-key="$NEW_KEY"

# Preview only
php artisan configrypt:rotate-keys --new-key="$NEW_KEY" --dry-run
```

### [🧪 Testing Configurations](Testing-Examples)
Test setup with encrypted values
```php
// TestCase setup
protected function setUp(): void
{
    parent::setUp();
    config(['configrypt.auto_decrypt' => true]);
}
```

### [🐳 Docker Integration](Docker-Examples)
Containerization with encrypted secrets
```dockerfile
# Dockerfile example with encrypted env vars
ENV CONFIGRYPT_KEY=${CONFIGRYPT_KEY}
ENV DB_PASSWORD=ENC:encrypted-value
```

## 🚀 Real-World Scenarios

Complete application examples

### [📱 Laravel Application](Laravel-App-Example)
Complete Laravel app with Configrypt integration
- Controller examples
- Service integration
- Middleware usage
- Testing setup

### [🔄 CI/CD Pipeline Integration](CI-CD-Examples)
GitHub Actions and GitLab CI/CD examples
```yaml
# GitHub Actions example
- name: Deploy with encrypted secrets
  env:
    CONFIGRYPT_KEY: ${{ secrets.CONFIGRYPT_KEY }}
    DB_PASSWORD: ENC:encrypted-db-password
```

### [🌐 API Development](API-Examples)
RESTful API with encrypted configuration
```php
// API controller with encrypted config
class ApiController extends Controller
{
    public function __construct()
    {
        $this->apiKey = configrypt_env('THIRD_PARTY_API_KEY');
    }
}
```

## 🛠️ Utility Examples

Helper scripts and tools

### [🔄 Migration Script](Migration-Script-Example)
Script to migrate existing plain values to encrypted
```php
// Migration utility
php artisan configrypt:migrate-env-file
```

### [✅ Validation Script](Validation-Examples)
Validate encrypted environment variables
```php
// Validation helper
if (!Configrypt::isEncrypted(env('SECRET_KEY'))) {
    throw new Exception('Key must be encrypted');
}
```

### [🔍 Debugging Tools](Debugging-Examples)
Debug encryption/decryption issues
```php
// Debug helpers
Configrypt::debug(env('SECRET_KEY'));
```

## 📋 Quick Reference Examples

### Common Patterns

```php
// 1. Basic encryption
$encrypted = Configrypt::encrypt('secret');

// 2. Auto-decryption usage
$value = env('ENCRYPTED_VAR'); // Automatically decrypted

// 3. Helper function usage
$value = configrypt_env('ENCRYPTED_VAR', 'fallback');

// 4. Manual decryption
$value = Configrypt::decrypt($encryptedValue);

// 5. Check if encrypted
if (Configrypt::isEncrypted($value)) {
    $decrypted = Configrypt::decrypt($value);
}
```

### Environment File Examples

```env
# Basic setup
CONFIGRYPT_KEY=your-32-character-encryption-key
CONFIGRYPT_AUTO_DECRYPT=true

# Database
DB_PASSWORD=ENC:encrypted-database-password
DB_HOST=ENC:encrypted-database-host

# Mail
MAIL_PASSWORD=ENC:encrypted-mail-password
MAIL_USERNAME=ENC:encrypted-mail-username

# APIs
STRIPE_SECRET=ENC:encrypted-stripe-secret
TWILIO_TOKEN=ENC:encrypted-twilio-token
AWS_SECRET_ACCESS_KEY=ENC:encrypted-aws-secret

# Application
JWT_SECRET=ENC:encrypted-jwt-secret
APP_SECRET=ENC:encrypted-app-secret
```

### Configuration Examples

```php
// config/database.php
'mysql' => [
    'password' => env('DB_PASSWORD'), // Auto-decrypted
],

// config/mail.php
'mailers' => [
    'smtp' => [
        'password' => env('MAIL_PASSWORD'), // Auto-decrypted
    ],
],

// config/services.php
'stripe' => [
    'secret' => env('STRIPE_SECRET'), // Auto-decrypted
],
```

## 🎯 Use Case Matrix

| Use Case | Complexity | Auto-Decrypt | Helper Function | Manual |
|----------|------------|--------------|-----------------|--------|
| Database passwords | Basic | ✅ | ✅ | ✅ |
| API keys | Basic | ✅ | ✅ | ✅ |
| Multi-environment | Intermediate | ✅ | ✅ | ❌ |
| Batch operations | Advanced | ❌ | ✅ | ✅ |
| Key rotation | Advanced | ✅ | ✅ | ✅ |
| CI/CD integration | Intermediate | ✅ | ❌ | ❌ |

## 🚀 Ready to Explore?

Choose your path based on your experience level:

**👶 New to Laravel Configrypt?**
Start with [Basic Encryption Examples](Basic-Encryption-Examples)

**👨‍💻 Ready for real-world usage?**
Check out [Database Configuration](Database-Configuration) and [API Keys Management](API-Keys-Management)

**🚀 Need advanced patterns?**
Explore [Multi-Environment Setup](Multi-Environment-Setup) and [Batch Operations](Batch-Operations)

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
