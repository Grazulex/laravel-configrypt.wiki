# 📖 Installation

This guide will help you install and set up Laravel Configrypt in your Laravel application.

## Requirements

- PHP 8.3 or higher
- Laravel 12.19 or higher
- Composer

## Installation

### 1. Install via Composer

```bash
composer require grazulex/laravel-configrypt
```

### 2. Publish Configuration (Optional)

Laravel Configrypt works out of the box with sensible defaults, but you can publish the configuration file to customize the settings:

```bash
php artisan vendor:publish --tag=configrypt-config
```

This will create a `config/configrypt.php` file in your application.

### 3. Set Up Encryption Key

Laravel Configrypt can use your existing `APP_KEY` or a dedicated `CONFIGRYPT_KEY`. Add to your `.env` file:

```env
# Option 1: Use a dedicated key (recommended)
CONFIGRYPT_KEY=your-32-character-encryption-key-here

# Option 2: Will fallback to APP_KEY if CONFIGRYPT_KEY is not set
APP_KEY=base64:your-laravel-app-key-here
```

**Generate a dedicated key:**
```bash
php -r "echo base64_encode(random_bytes(32)) . PHP_EOL;"
```

### 4. Enable Auto-Decryption (Recommended)

For seamless integration with existing Laravel code, enable auto-decryption:

```env
# Add to your .env file
CONFIGRYPT_AUTO_DECRYPT=true
```

With auto-decryption enabled:
- Encrypted environment variables are automatically decrypted during bootstrap
- Your existing `env()` and `config()` calls work normally
- No code changes needed for basic usage

### 5. Verify Installation

Test that the installation is working:

```bash
php artisan configrypt:encrypt "test-value"
```

You should see output like:
```
Encrypted value:
ENC:AbCdEfGhIjKlMnOpQrStUvWxYz==

You can now use this encrypted value in your .env file:
SOME_SECRET=ENC:AbCdEfGhIjKlMnOpQrStUvWxYz==
```

### 6. Test Auto-Decryption (If Enabled)

Add the encrypted value to your `.env` file and test it:

```env
TEST_SECRET=ENC:AbCdEfGhIjKlMnOpQrStUvWxYz==
```

Test in artisan tinker:
```bash
php artisan tinker
>>> env('TEST_SECRET')  // Should return "test-value"
>>> configrypt_env('TEST_SECRET')  // Also returns "test-value"
```

## Package Auto-Discovery

Laravel Configrypt uses Laravel's package auto-discovery feature, so the service provider will be automatically registered. The package provides:

- **ConfigryptService**: Main encryption/decryption service
- **EnvironmentDecryptor**: Environment variable handling service  
- **Helper functions**: `configrypt_env()` and `encrypted_env()`
- **Str macro**: `Str::decryptEnv()` for easy migration
- **Artisan commands**: `configrypt:encrypt`, `configrypt:decrypt`, `configrypt:set`, `configrypt:rotate-keys` and `configrypt:check`
- **Auto-decryption**: Optional automatic environment decryption

No manual registration is required for Laravel 12.19+.

## Manual Registration (Laravel < 12.19)

If you're using Laravel < 12.19, add the service provider to `config/app.php`:

```php
'providers' => [
    // Other service providers...
    Grazulex\LaravelConfigrypt\ConfigryptServiceProvider::class,
],
```

## Troubleshooting Installation

### Common Issues

**1. Key Generation Error**
```bash
# If you get base64 errors, try:
php artisan key:generate  # For APP_KEY
# Or generate manually for CONFIGRYPT_KEY
```

**2. Permission Issues**
```bash
# Ensure storage directory is writable
chmod -R 755 storage/
```

**3. Composer Issues**
```bash
# Clear composer cache if installation fails
composer clear-cache
composer install
```

## Next Steps

After successful installation:

1. [⚙️ Configure your settings](Configuration)
2. [💡 Learn basic usage patterns](Basic-Usage)
3. [🎓 Explore examples](Examples)

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
