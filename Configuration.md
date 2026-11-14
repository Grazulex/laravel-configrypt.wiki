# ⚙️ Configuration

Laravel Configrypt provides several configuration options to customize its behavior according to your needs.

## Publishing Configuration

To publish the configuration file:

```bash
php artisan vendor:publish --tag=configrypt-config
```

This creates `config/configrypt.php` with the following default settings:

```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | Encryption Key
    |--------------------------------------------------------------------------
    |
    | This key is used to encrypt and decrypt values in your .env file.
    | You can use a dedicated CONFIGRYPT_KEY or fallback to APP_KEY.
    | Make sure this key is 32 characters long for AES-256-CBC.
    |
    */

    'key' => env('CONFIGRYPT_KEY', env('APP_KEY')),

    /*
    |--------------------------------------------------------------------------
    | Previous Encryption Keys
    |--------------------------------------------------------------------------
    |
    | Keys that were used before a key rotation. They are only used to
    | decrypt values: when the current key cannot decrypt a value, each
    | previous key is tried in order. New values are always encrypted with
    | the current key. Use a comma-separated list or an array of keys.
    |
    */

    'previous_keys' => env('CONFIGRYPT_PREVIOUS_KEYS', ''),

    /*
    |--------------------------------------------------------------------------
    | Encryption Prefix
    |--------------------------------------------------------------------------
    |
    | This prefix is used to identify encrypted values in your .env file.
    | Only values starting with this prefix will be decrypted.
    |
    */

    'prefix' => env('CONFIGRYPT_PREFIX', 'ENC:'),

    /*
    |--------------------------------------------------------------------------
    | Cipher Method
    |--------------------------------------------------------------------------
    |
    | The cipher method used for encryption and decryption.
    | Supported: "AES-256-CBC", "AES-128-CBC"
    |
    */

    'cipher' => env('CONFIGRYPT_CIPHER', 'AES-256-CBC'),

    /*
    |--------------------------------------------------------------------------
    | Auto Decrypt
    |--------------------------------------------------------------------------
    |
    | When enabled, encrypted environment variables will be automatically
    | decrypted during the application bootstrap process. This happens very
    | early during service provider registration and bypasses Laravel's
    | environment caching to ensure env() returns decrypted values.
    |
    | Set to false to disable auto-decryption and use manual helpers only.
    |
    */

    'auto_decrypt' => env('CONFIGRYPT_AUTO_DECRYPT', false),

    /*
    |--------------------------------------------------------------------------
    | Plain-Text Check
    |--------------------------------------------------------------------------
    |
    | Used by the configrypt:check command. Variables whose name matches one
    | of the "patterns" (case-insensitive, "*" as wildcard) must hold an
    | encrypted value. Variables listed in "ignore" are never reported.
    |
    */

    'check' => [
        'patterns' => [
            '*PASSWORD*',
            '*PASSWD*',
            '*_PASS',
            '*SECRET*',
            '*TOKEN*',
            '*_KEY',
            '*API_KEY*',
            '*PRIVATE*',
            '*CREDENTIAL*',
        ],
        'ignore' => [
            'APP_KEY',
            'CONFIGRYPT_KEY',
            'CONFIGRYPT_PREVIOUS_KEYS',
        ],
    ],

];
```

## Configuration Options

### Encryption Key

**Environment Variable**: `CONFIGRYPT_KEY`  
**Default**: Falls back to `APP_KEY`  
**Type**: String

The encryption key used to encrypt and decrypt values. For AES-256-CBC, this should be 32 characters long.

```env
# Dedicated key (recommended)
CONFIGRYPT_KEY=your-32-character-encryption-key

# Generate a key
php -r "echo base64_encode(random_bytes(32)) . PHP_EOL;"
```

### Previous Encryption Keys

**Environment Variable**: `CONFIGRYPT_PREVIOUS_KEYS`  
**Default**: empty (no previous keys)  
**Type**: Comma-separated string, or an array in the published config file

Old keys that are still accepted for decryption after a key rotation. When `CONFIGRYPT_KEY` cannot decrypt a value, each previous key is tried in the listed order. Values are always encrypted with `CONFIGRYPT_KEY`.

```env
CONFIGRYPT_KEY=new-key-here
CONFIGRYPT_PREVIOUS_KEYS=old-key-here,even-older-key-here
```

Remove the old keys once all values have been re-encrypted. See [Key Rotation](Key-Rotation#previous-keys-zero-downtime-rotation).

### Encryption Prefix

**Environment Variable**: `CONFIGRYPT_PREFIX`  
**Default**: `ENC:`  
**Type**: String

The prefix used to identify encrypted values in your environment variables.

```env
# Default prefix
CONFIGRYPT_PREFIX=ENC:

# Custom prefix
CONFIGRYPT_PREFIX=ENCRYPTED:
```

Examples with different prefixes:
```env
# With default ENC: prefix
DB_PASSWORD=ENC:AbCdEfGhIjKlMnOpQrStUvWxYz==

# With custom ENCRYPTED: prefix  
DB_PASSWORD=ENCRYPTED:AbCdEfGhIjKlMnOpQrStUvWxYz==
```

### Cipher Method

**Environment Variable**: `CONFIGRYPT_CIPHER`  
**Default**: `AES-256-CBC`  
**Type**: String  
**Supported Values**: `AES-256-CBC`, `AES-128-CBC`

The encryption cipher method to use. AES-256-CBC is recommended for maximum security.

```env
# AES-256-CBC (recommended)
CONFIGRYPT_CIPHER=AES-256-CBC

# AES-128-CBC (faster, less secure)
CONFIGRYPT_CIPHER=AES-128-CBC
```

### Auto Decrypt

**Environment Variable**: `CONFIGRYPT_AUTO_DECRYPT`  
**Default**: `false`  
**Type**: Boolean

When enabled, encrypted environment variables will be automatically decrypted during the Laravel application bootstrap process.

```env
# Enable auto-decryption (recommended for most use cases)
CONFIGRYPT_AUTO_DECRYPT=true

# Disable auto-decryption (use helper functions only)
CONFIGRYPT_AUTO_DECRYPT=false
```

**How Auto-Decryption Works:**

1. **Early Decryption**: Happens during service provider registration
2. **Environment Update**: Updates `$_ENV`, `$_SERVER`, and `putenv()` with decrypted values
3. **Cache Clearing**: Clears Laravel's internal environment cache
4. **Transparent Operation**: `env()` calls return decrypted values seamlessly

### Plain-Text Check

**Config Keys**: `check.patterns`, `check.ignore`  
**Type**: Array of variable name patterns (case-insensitive, `*` as wildcard)

Rules used by the [`configrypt:check`](Artisan-Commands#configryptcheck) command. Variables matching `check.patterns` must hold an encrypted value; variables matching `check.ignore` are never reported. The `--pattern` and `--ignore` options of the command add to these lists.

```php
'check' => [
    'patterns' => ['*PASSWORD*', '*SECRET*', '*TOKEN*', '*_KEY', '*_DSN'],
    'ignore' => ['APP_KEY', 'CONFIGRYPT_KEY', 'CONFIGRYPT_PREVIOUS_KEYS', 'PUSHER_APP_KEY'],
],
```

When the published config file has no `check` entry, the defaults shown above are used.

## Environment Configuration Examples

### Basic Setup

```env
# .env file
CONFIGRYPT_KEY=your-32-character-encryption-key-here
CONFIGRYPT_AUTO_DECRYPT=true

# Your encrypted values
DB_PASSWORD=ENC:AbCdEfGhIjKlMnOpQrStUvWxYz==
MAIL_PASSWORD=ENC:XyZaBcDeFgHiJkLmNoPqRsTuVw==
API_SECRET=ENC:123456789AbCdEfGhIjKlMnOpQr==
```

### Multi-Environment Setup

```env
# .env.production
CONFIGRYPT_KEY=production-encryption-key-32-chars
CONFIGRYPT_AUTO_DECRYPT=true
CONFIGRYPT_PREFIX=ENC:

# .env.staging
CONFIGRYPT_KEY=staging-encryption-key-32-chars-x
CONFIGRYPT_AUTO_DECRYPT=true
CONFIGRYPT_PREFIX=ENC:

# .env.development
CONFIGRYPT_KEY=development-encryption-key-32-ch
CONFIGRYPT_AUTO_DECRYPT=false  # Use helpers for debugging
CONFIGRYPT_PREFIX=DEV_ENC:
```

### Security-Focused Setup

```env
# Maximum security configuration
CONFIGRYPT_KEY=your-unique-32-character-key-here
CONFIGRYPT_CIPHER=AES-256-CBC
CONFIGRYPT_PREFIX=SECURE:
CONFIGRYPT_AUTO_DECRYPT=true
```

## Configuration Best Practices

### 1. Key Management

- **Use dedicated keys**: Don't rely on `APP_KEY` for production
- **Key rotation**: Rotate encryption keys regularly
- **Environment-specific keys**: Use different keys per environment

### 2. Security Considerations

- **Secure key storage**: Store keys securely (e.g., AWS Secrets Manager)
- **Access control**: Limit access to encryption keys
- **Audit trails**: Monitor key usage and rotation

### 3. Performance Optimization

- **Auto-decryption**: Enable for production simplicity
- **Cipher choice**: Use AES-256-CBC unless performance is critical
- **Prefix optimization**: Use short prefixes to reduce file size

## Advanced Configuration

### Custom Service Configuration

You can bind custom implementations in your service provider:

```php
// In AppServiceProvider::register()
$this->app->bind(ConfigryptService::class, function ($app) {
    return new ConfigryptService(
        key: config('configrypt.key'),
        cipher: config('configrypt.cipher'),
        prefix: config('configrypt.prefix')
    );
});
```

### Runtime Configuration Changes

```php
// Dynamically change configuration
config(['configrypt.auto_decrypt' => false]);

// Clear configuration cache
php artisan config:clear
```

## Validation

Laravel Configrypt validates your configuration on boot:

- **Key length**: Ensures proper key length for chosen cipher
- **Cipher support**: Validates cipher is supported by OpenSSL
- **Prefix format**: Ensures prefix doesn't conflict with Laravel syntax

## Next Steps

After configuring Laravel Configrypt:

1. [💡 Learn basic usage patterns](Basic-Usage)
2. [🛠️ Explore Artisan commands](Artisan-Commands)
3. [🎓 Check out examples](Examples)

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
