# 🚨 Troubleshooting

Comprehensive guide to diagnose and resolve common issues with Laravel Configrypt.

## Quick Diagnostics

### Health Check Command

Create a quick diagnostic check:

```bash
# Check if Configrypt is working
php artisan tinker
>>> app(LaravelConfigrypt\Services\ConfigryptService::class)->encrypt('test')
>>> configrypt_env('CONFIGRYPT_KEY')
>>> config('configrypt')
```

### Verify Installation

```bash
# 1. Check package is installed
composer show grazulex/laravel-configrypt

# 2. Check commands are available
php artisan list | grep configrypt

# 3. Check configuration
php artisan config:show configrypt
```

## Common Issues

### Installation Issues

#### Composer Installation Problems

**Problem**: Package not found during installation

```bash
composer require grazulex/laravel-configrypt
# Error: Package not found
```

**Solutions:**

1. **Update Composer**:
```bash
composer self-update
```

2. **Clear Composer Cache**:
```bash
composer clear-cache
composer install
```

3. **Check Repository Access**:
```bash
composer show --available grazulex/laravel-configrypt
```

4. **Manual Installation**:
```json
{
    "require": {
        "grazulex/laravel-configrypt": "^1.0"
    }
}
```

#### Service Provider Not Registered

**Problem**: Commands not available or services not injected

**Symptoms:**
- `configrypt:encrypt` command not found
- Service injection fails
- Helper functions not available

**Solutions:**

1. **Check Laravel Version**:
```bash
php artisan --version
# Ensure Laravel 12.19+
```

2. **Manual Registration** (older Laravel versions):
```php
// config/app.php
'providers' => [
    LaravelConfigrypt\LaravelConfigryptServiceProvider::class,
],
```

3. **Clear All Caches**:
```bash
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

4. **Verify Registration**:
```bash
php artisan tinker
>>> app()->getProviders('LaravelConfigrypt\LaravelConfigryptServiceProvider')
```

### Configuration Issues

#### Missing Encryption Key

**Error Messages:**
```
InvalidArgumentException: Encryption key cannot be empty. Please set CONFIGRYPT_KEY or APP_KEY.
```

**Solutions:**

1. **Set Dedicated Key**:
```bash
# Generate secure key
CONFIGRYPT_KEY=$(openssl rand -base64 32)
echo "CONFIGRYPT_KEY=$CONFIGRYPT_KEY" >> .env
```

2. **Use APP_KEY Fallback**:
```bash
php artisan key:generate
```

3. **Verify Environment Loading**:
```bash
php artisan tinker
>>> env('CONFIGRYPT_KEY')
>>> env('APP_KEY')
>>> config('configrypt.key')
```

4. **Check .env File Location**:
```bash
# Ensure .env is in project root
ls -la .env
cat .env | grep CONFIGRYPT_KEY
```

#### Wrong Configuration Values

**Problem**: Configuration not working as expected

**Debug Configuration**:
```bash
# Check current configuration
php artisan config:show configrypt

# Check environment variables
php artisan tinker
>>> config('configrypt')
>>> env('CONFIGRYPT_PREFIX')
>>> env('CONFIGRYPT_CIPHER')
>>> env('CONFIGRYPT_AUTO_DECRYPT')
```

**Common Fixes**:

1. **Publish Configuration**:
```bash
php artisan vendor:publish --tag=configrypt-config
```

2. **Reset to Defaults**:
```env
CONFIGRYPT_PREFIX=ENC:
CONFIGRYPT_CIPHER=AES-256-CBC
CONFIGRYPT_AUTO_DECRYPT=true
```

3. **Clear Config Cache**:
```bash
php artisan config:clear
```

### Encryption/Decryption Issues

#### Decryption Fails

**Error Messages:**
```
Illuminate\Contracts\Encryption\DecryptException: The payload is invalid.
Illuminate\Contracts\Encryption\DecryptException: The MAC is invalid.
```

**Diagnostic Steps:**

1. **Check Key Consistency**:
```bash
# Test with known values
php artisan configrypt:encrypt "test-value"
# Copy the output
php artisan configrypt:decrypt "ENC:paste-output-here"
```

2. **Verify Key**:
```bash
php artisan tinker
>>> config('configrypt.key')
>>> strlen(config('configrypt.key'))  // Should be 32 for AES-256
```

3. **Check Cipher Settings**:
```bash
>>> config('configrypt.cipher')  // Should match encryption cipher
```

**Common Solutions:**

1. **Key Mismatch**:
```env
# Ensure same key used for encryption/decryption
CONFIGRYPT_KEY=exact-same-key-32-characters--
```

2. **Corrupted Value**:
```bash
# Re-encrypt the original value
php artisan configrypt:encrypt "original-plain-value"
```

3. **Cipher Mismatch**:
```env
# Ensure cipher matches encryption method
CONFIGRYPT_CIPHER=AES-256-CBC
```

#### Auto-Decryption Not Working

**Problem**: `env()` calls don't return decrypted values

**Symptoms:**
- `env('DB_PASSWORD')` returns `ENC:...` instead of decrypted value
- Configuration values still encrypted

**Diagnostic Steps:**

1. **Check Auto-Decrypt Setting**:
```bash
php artisan tinker
>>> config('configrypt.auto_decrypt')  // Should be true
>>> env('CONFIGRYPT_AUTO_DECRYPT')     // Should be "true"
```

2. **Verify Timing**:
```bash
# Auto-decryption happens early in boot process
# Check if it's enabled before config is cached
>>> $_ENV['DB_PASSWORD']  // Should be decrypted
>>> env('DB_PASSWORD')    // Should be decrypted
```

**Solutions:**

1. **Enable Auto-Decryption**:
```env
CONFIGRYPT_AUTO_DECRYPT=true
```

2. **Clear Environment Cache**:
```bash
php artisan config:clear
# Restart your application
```

3. **Manual Decryption** (temporary workaround):
```php
// Use helper functions instead
$password = configrypt_env('DB_PASSWORD');
```

### Environment Variable Issues

#### Values Not Decrypting

**Problem**: Encrypted values remain encrypted in application

**Debug Process:**

1. **Check Value Format**:
```bash
# Ensure proper ENC: prefix
grep "ENC:" .env
```

2. **Test Manual Decryption**:
```bash
php artisan tinker
>>> configrypt_env('DB_PASSWORD')
>>> Configrypt::decrypt('ENC:your-encrypted-value')
```

3. **Verify Helper Functions**:
```bash
>>> function_exists('configrypt_env')  // Should be true
>>> function_exists('encrypted_env')   // Should be true
```

**Solutions:**

1. **Use Helper Functions**:
```php
// Instead of env()
$password = configrypt_env('DB_PASSWORD');
```

2. **Enable Auto-Decryption**:
```env
CONFIGRYPT_AUTO_DECRYPT=true
```

3. **Check Prefix Configuration**:
```env
CONFIGRYPT_PREFIX=ENC:  # Must match your encrypted values
```

#### Mixed Encrypted/Plain Values

**Problem**: Some values decrypt, others don't

**Common Causes:**

1. **Different Keys**: Values encrypted with different keys
2. **Different Prefixes**: Values using different prefixes
3. **Corrupted Values**: Some values corrupted during copy/paste

**Debugging:**

```bash
# Check each encrypted value individually
php artisan configrypt:decrypt "ENC:value1"
php artisan configrypt:decrypt "ENC:value2"
php artisan configrypt:decrypt "ENC:value3"
```

**Solutions:**

1. **Re-encrypt All Values** with same key:
```bash
# Get original values and re-encrypt
php artisan configrypt:encrypt "original-db-password"
php artisan configrypt:encrypt "original-api-key"
```

2. **Standardize Prefix**:
```env
# Ensure all use same prefix
DB_PASSWORD=ENC:encrypted-password
API_KEY=ENC:encrypted-api-key
```

### Performance Issues

#### Slow Decryption

**Problem**: Application startup is slow with many encrypted values

**Diagnostic:**

```bash
# Time the application boot
time php artisan tinker

# Check number of encrypted values
grep -c "ENC:" .env
```

**Solutions:**

1. **Enable Auto-Decryption** (faster than helpers):
```env
CONFIGRYPT_AUTO_DECRYPT=true
```

2. **Reduce Encrypted Values**:
```env
# Only encrypt truly sensitive values
DB_PASSWORD=ENC:encrypted     # Keep encrypted
DB_HOST=localhost            # Don't encrypt if not sensitive
```

3. **Use Caching**:
```php
// Cache decrypted values in custom service
class CachedConfigryptService {
    private array $cache = [];
    
    public function get(string $key) {
        if (!isset($this->cache[$key])) {
            $this->cache[$key] = configrypt_env($key);
        }
        return $this->cache[$key];
    }
}
```

#### Memory Usage

**Problem**: High memory usage with auto-decryption

**Monitor Memory**:
```bash
php artisan tinker
>>> memory_get_usage(true)  // Before
>>> // Trigger auto-decryption
>>> memory_get_usage(true)  // After
```

**Solutions:**

1. **Disable Auto-Decryption** for development:
```env
CONFIGRYPT_AUTO_DECRYPT=false
```

2. **Use Selective Helpers**:
```php
// Only decrypt when needed
$password = configrypt_env('DB_PASSWORD');
```

## Advanced Debugging

### Debug Mode

Enable detailed error reporting:

```php
// In AppServiceProvider::boot()
if (app()->environment('local')) {
    config(['configrypt.debug' => true]);
}
```

### Custom Debug Helper

```php
class ConfigryptDebugger
{
    public function diagnose(): array
    {
        return [
            'package_installed' => class_exists(ConfigryptService::class),
            'service_registered' => app()->bound(ConfigryptService::class),
            'helper_functions' => function_exists('configrypt_env'),
            'configuration' => config('configrypt'),
            'environment_variables' => [
                'CONFIGRYPT_KEY' => env('CONFIGRYPT_KEY') ? 'SET' : 'NOT SET',
                'CONFIGRYPT_AUTO_DECRYPT' => env('CONFIGRYPT_AUTO_DECRYPT'),
                'APP_KEY' => env('APP_KEY') ? 'SET' : 'NOT SET',
            ],
            'encrypted_values_count' => $this->countEncryptedValues(),
            'sample_encryption_test' => $this->testEncryption(),
        ];
    }
    
    private function countEncryptedValues(): int
    {
        return collect($_ENV)
            ->filter(fn($value) => is_string($value) && str_starts_with($value, 'ENC:'))
            ->count();
    }
    
    private function testEncryption(): array
    {
        try {
            $service = app(ConfigryptService::class);
            $encrypted = $service->encrypt('test');
            $decrypted = $service->decrypt($encrypted);
            
            return [
                'success' => true,
                'encrypted' => $encrypted,
                'decrypted' => $decrypted,
                'matches' => $decrypted === 'test'
            ];
        } catch (Exception $e) {
            return [
                'success' => false,
                'error' => $e->getMessage()
            ];
        }
    }
}
```

### Usage:

```bash
php artisan tinker
>>> $debugger = new ConfigryptDebugger();
>>> $debugger->diagnose();
```

### Environment Validation

```php
class ConfigryptValidator
{
    public function validateEnvironment(): array
    {
        $issues = [];
        
        // Check key presence
        if (!config('configrypt.key')) {
            $issues[] = 'No encryption key configured';
        }
        
        // Check key length
        $keyLength = strlen(config('configrypt.key'));
        if ($keyLength < 32) {
            $issues[] = "Key too short: {$keyLength} characters (recommended: 32)";
        }
        
        // Check cipher support
        $cipher = config('configrypt.cipher');
        if (!in_array($cipher, openssl_get_cipher_methods())) {
            $issues[] = "Unsupported cipher: {$cipher}";
        }
        
        // Check for common misconfigurations
        if (env('CONFIGRYPT_AUTO_DECRYPT') === 'false') {
            $issues[] = 'Auto-decrypt is disabled (string "false" instead of boolean)';
        }
        
        // Validate encrypted values
        foreach ($_ENV as $key => $value) {
            if (is_string($value) && str_starts_with($value, config('configrypt.prefix'))) {
                try {
                    app(ConfigryptService::class)->decrypt($value);
                } catch (Exception $e) {
                    $issues[] = "Cannot decrypt {$key}: " . $e->getMessage();
                }
            }
        }
        
        return [
            'valid' => empty($issues),
            'issues' => $issues,
            'recommendations' => $this->getRecommendations($issues)
        ];
    }
    
    private function getRecommendations(array $issues): array
    {
        $recommendations = [];
        
        foreach ($issues as $issue) {
            if (str_contains($issue, 'No encryption key')) {
                $recommendations[] = 'Set CONFIGRYPT_KEY in your .env file';
            }
            if (str_contains($issue, 'Key too short')) {
                $recommendations[] = 'Generate a 32-character key: openssl rand -base64 32';
            }
            if (str_contains($issue, 'Auto-decrypt')) {
                $recommendations[] = 'Set CONFIGRYPT_AUTO_DECRYPT=true (not "true")';
            }
        }
        
        return array_unique($recommendations);
    }
}
```

## Error Reference

### Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| `Encryption key cannot be empty` | No CONFIGRYPT_KEY or APP_KEY | Set encryption key in .env |
| `The payload is invalid` | Wrong key or corrupted value | Check key and re-encrypt value |
| `The MAC is invalid` | Key mismatch | Use same key for encrypt/decrypt |
| `Command "configrypt:encrypt" is not defined` | Service provider not registered | Clear cache or register manually |
| `Class 'ConfigryptService' not found` | Package not installed | Run composer install |

### Getting Help

1. **Check Logs**:
```bash
tail -f storage/logs/laravel.log
```

2. **Enable Debug Mode**:
```env
APP_DEBUG=true
LOG_LEVEL=debug
```

3. **Create Minimal Test**:
```php
// Test basic functionality
$service = new ConfigryptService('test-key-32-characters-long--');
$encrypted = $service->encrypt('test');
$decrypted = $service->decrypt($encrypted);
assert($decrypted === 'test');
```

4. **Community Support**:
- GitHub Issues: Report bugs and get help
- Laravel Community: Discord, Forums
- Stack Overflow: Tag with `laravel-configrypt`

## Next Steps

After troubleshooting:

- [🔒 Security Guide](Security) - Security best practices
- [🔧 Advanced Usage](Advanced-Usage) - Advanced patterns
- [💡 Basic Usage](Basic-Usage) - Review basic concepts

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
