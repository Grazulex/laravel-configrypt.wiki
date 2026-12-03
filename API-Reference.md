# 📋 API Reference

Complete API documentation for Laravel Configrypt classes, helper functions, and methods.

## Helper Functions

Laravel Configrypt provides several global helper functions for easy access to decryption functionality.

### configrypt_env()

Primary helper function to get decrypted environment variables.

```php
function configrypt_env(string $key, mixed $default = null): mixed
```

**Parameters:**
- `$key` (string) - The environment variable key
- `$default` (mixed) - Default value if key doesn't exist or decryption fails

**Returns:**
- `mixed` - Decrypted value if encrypted, original value if not encrypted, or default on error

**Behavior:**
- Checks if the value has the encryption prefix
- Automatically decrypts encrypted values
- Returns original value if not encrypted
- Returns default value on decryption errors
- Errors are reported in debug mode, silently ignored in production

**Example:**
```php
// Basic usage
$dbPassword = configrypt_env('DB_PASSWORD');

// With default value
$apiKey = configrypt_env('API_KEY', 'default-key');

// Works with both encrypted and plain values
$encrypted = 'ENC:abc123';
$plain = 'plain-text';
configrypt_env('ENCRYPTED_VAR'); // Returns decrypted value
configrypt_env('PLAIN_VAR');     // Returns plain value
```

### encrypted_env()

Alias for `configrypt_env()` - provides a shorter name for consistency.

```php
function encrypted_env(string $key, mixed $default = null): mixed
```

**Parameters:**
- Same as `configrypt_env()`

**Returns:**
- Same as `configrypt_env()`

**Example:**
```php
// Identical to configrypt_env()
$password = encrypted_env('DB_PASSWORD');
$secret = encrypted_env('JWT_SECRET', 'fallback');
```

## Str Macro

Laravel Configrypt adds a macro to the `Str` class for easy migration from `env()` calls.

### Str::decryptEnv()

Macro added to `Illuminate\Support\Str` for decrypting environment variables.

```php
Str::macro('decryptEnv', function (string $key, $default = null))
```

**Parameters:**
- `$key` (string) - The environment variable key
- `$default` (mixed) - Default value if key doesn't exist

**Returns:**
- `mixed` - Decrypted value if encrypted, original value if not encrypted

**Example:**
```php
use Illuminate\Support\Str;

// Easy migration from env() calls
$password = Str::decryptEnv('DB_PASSWORD');
$apiKey = Str::decryptEnv('STRIPE_SECRET', 'default');

// Perfect for search & replace in codebase:
// Before: env('DB_PASSWORD')
// After:  Str::decryptEnv('DB_PASSWORD')
```

## ConfigryptService

Main service class for encryption and decryption operations.

### Class: `LaravelConfigrypt\Services\ConfigryptService`

#### Constructor

```php
public function __construct(
    protected ?string $key,
    protected string $prefix = 'ENC:',
    string $cipher = 'AES-256-CBC',
    array|string|null $previousKeys = null
)
```

**Parameters:**
- `$key` (string) - Encryption key
- `$prefix` (string) - Prefix for encrypted values
- `$cipher` (string) - Encryption cipher method
- `$previousKeys` (array|string|null) - Keys used only for decryption after a key rotation, as an array or a comma-separated string. See [Key Rotation](Key-Rotation#previous-keys-zero-downtime-rotation).

#### encrypt()

Encrypt a value and add the configured prefix.

```php
public function encrypt(string $value): string
```

**Parameters:**
- `$value` (string) - The value to encrypt

**Returns:**
- `string` - Encrypted value with prefix

**Example:**
```php
$service = app(ConfigryptService::class);
$encrypted = $service->encrypt('my-secret');
// Returns: "ENC:base64encodedencryptedvalue"
```

#### decrypt()

Decrypt a value, automatically removing the prefix if present.

```php
public function decrypt(string $encryptedValue): string
```

**Parameters:**
- `$encryptedValue` (string) - The encrypted value with or without prefix

**Returns:**
- `string` - Decrypted value

**Behavior:**
- The current key is tried first, then each previous key in order

**Throws:**
- `DecryptException` - If decryption fails with the current key and every previous key

**Example:**
```php
$service = app(ConfigryptService::class);
$decrypted = $service->decrypt('ENC:base64encodedvalue');
// Returns: "my-secret"
```

#### reEncrypt()

Decrypt a value with the current service and encrypt it again with another service. Used for key rotation.

```php
public function reEncrypt(string $encryptedValue, ConfigryptService $target): string
```

**Parameters:**
- `$encryptedValue` (string) - Value encrypted with the key of the current service
- `$target` (ConfigryptService) - Service configured with the new key

**Returns:**
- `string` - The value encrypted with the target key, including the target prefix

**Throws:**
- `DecryptException` - If the value cannot be decrypted with the current key

**Example:**
```php
$old = new ConfigryptService($oldKey);
$new = new ConfigryptService($newKey);

$rotated = $old->reEncrypt('ENC:base64encodedvalue', $new);
```

#### isEncrypted()

Check if a value appears to be encrypted (has the prefix).

```php
public function isEncrypted(mixed $value): bool
```

**Parameters:**
- `$value` (mixed) - Value to check

**Returns:**
- `bool` - True if value appears encrypted

**Example:**
```php
$service = app(ConfigryptService::class);
$service->isEncrypted('ENC:abc123'); // true
$service->isEncrypted('plain-text'); // false
```

#### getPreviousKeys()

Get the previous keys accepted for decryption, in the order they are tried. Empty entries, duplicates and the current key are removed.

```php
public function getPreviousKeys(): array
```

**Returns:**
- `array<int, string>` - The previous keys (empty when none are configured)

**Example:**
```php
$service = new ConfigryptService($newKey, 'ENC:', 'AES-256-CBC', "{$oldKey},{$olderKey}");
$service->getPreviousKeys(); // [$oldKey, $olderKey]
```

## EnvironmentDecryptor

Service class for handling environment variable decryption operations.

### Class: `LaravelConfigrypt\Support\EnvironmentDecryptor`

#### Constructor

```php
public function __construct(
    protected ConfigryptService $configryptService,
    protected string $prefix = 'ENC:'
)
```

**Parameters:**
- `$configryptService` (ConfigryptService) - The main encryption service
- `$prefix` (string) - The prefix for encrypted values

#### get()

Get and decrypt an environment variable if needed.

```php
public function get(string $key, mixed $default = null): mixed
```

**Parameters:**
- `$key` (string) - Environment variable key
- `$default` (mixed) - Default value on error or missing key

**Returns:**
- `mixed` - Decrypted value, original value, or default

**Example:**
```php
$decryptor = app(EnvironmentDecryptor::class);
$password = $decryptor->get('DB_PASSWORD');
```

## Facades

Laravel Configrypt provides convenient facades for accessing services.

### Configrypt Facade

Main facade for encryption/decryption operations.

```php
use LaravelConfigrypt\Facades\Configrypt;

// Encrypt values
$encrypted = Configrypt::encrypt('secret');

// Decrypt values
$decrypted = Configrypt::decrypt('ENC:encrypted-value');

// Check if encrypted
$isEncrypted = Configrypt::isEncrypted($value);
```

### ConfigryptEnv Facade

Facade specifically for environment variable operations.

```php
use LaravelConfigrypt\Facades\ConfigryptEnv;

// Get decrypted environment variable
$value = ConfigryptEnv::get('DB_PASSWORD');
$valueWithDefault = ConfigryptEnv::get('API_KEY', 'default');
```

## Service Provider

### ConfigryptServiceProvider

Main service provider that registers all services and configurations.

#### Key Registrations:

1. **ConfigryptService** - Main encryption service
2. **EnvironmentDecryptor** - Environment handling service
3. **Helper functions** - Global helper functions
4. **Str macro** - Str::decryptEnv() macro
5. **Auto-decryption** - Automatic environment decryption (if enabled)

#### Boot Process:

```php
public function boot(): void
{
    // Publish configuration
    $this->publishes([
        __DIR__.'/../config/configrypt.php' => config_path('configrypt.php'),
    ], 'configrypt-config');

    // Register commands
    if ($this->app->runningInConsole()) {
        $this->commands([
            EncryptCommand::class,
            DecryptCommand::class,
            RotateKeysCommand::class,
        ]);
    }

    // Auto-decryption (if enabled)
    if (config('configrypt.auto_decrypt', false)) {
        $this->enableAutoDecryption();
    }
}
```

## Artisan Commands

### configrypt:encrypt

Encrypt values from the command line.

```bash
php artisan configrypt:encrypt "value-to-encrypt"
php artisan configrypt:encrypt "value1" "value2" "value3"
```

**Options:**
- `--key=KEY` - Use specific encryption key
- `--cipher=CIPHER` - Use specific cipher
- `--prefix=PREFIX` - Use specific prefix

### configrypt:decrypt

Decrypt values from the command line.

```bash
php artisan configrypt:decrypt "ENC:encrypted-value"
php artisan configrypt:decrypt "ENC:value1" "ENC:value2"
```

**Options:**
- `--key=KEY` - Use specific decryption key
- `--cipher=CIPHER` - Use specific cipher

### configrypt:rotate-keys

Re-encrypt every encrypted value of an environment file with a new key.

```bash
php artisan configrypt:rotate-keys --new-key="new-32-character-key-here......"
php artisan configrypt:rotate-keys --file=.env.production --old-key="$OLD_KEY" --new-key="$NEW_KEY" --force
```

**Options:**
- `--old-key=KEY` - Current key (defaults to the configured key)
- `--new-key=KEY` - New key (a random 32-character key is generated when omitted)
- `--file=PATH` - Environment file to rotate (defaults to the application `.env`)
- `--dry-run` - List the values that would be rotated without writing anything
- `--no-backup` - Do not create a `.backup-YYYYmmddHHiiss` copy of the file
- `--force` - Skip the confirmation prompt

See [Artisan Commands](Artisan-Commands#configryptrotate-keys) for details.

### configrypt:check

Detect sensitive values stored in plain text in an environment file. Exits with code `1` when at least one is found, `0` otherwise.

```bash
php artisan configrypt:check
php artisan configrypt:check --file=.env.production --pattern="*_DSN" --ignore=PUSHER_APP_KEY
```

**Options:**
- `--file=PATH` - Environment file to check (defaults to the application `.env`)
- `--all` - Report every non-empty plain-text value, not only sensitive ones
- `--pattern=PATTERN` - Additional sensitive variable name pattern (repeatable)
- `--ignore=NAME` - Variable name or pattern to skip (repeatable)

See [Artisan Commands](Artisan-Commands#configryptcheck) for details.

### configrypt:set

Encrypt a value and write it into an environment file, replacing the variable when it already exists. The file is written atomically.

```bash
php artisan configrypt:set DB_PASSWORD            # value asked with hidden input
php artisan configrypt:set DB_PASSWORD "secret" --file=.env.production --force
```

**Arguments and options:**
- `key` - Name of the environment variable
- `value` - Value to encrypt (asked with hidden input when omitted)
- `--file=PATH` - Environment file to update (defaults to the application `.env`)
- `--dry-run` - Show the line that would be written without writing anything
- `--force` - Overwrite an existing variable without confirmation

See [Artisan Commands](Artisan-Commands#configryptset) for details.

## Configuration

### Configuration Options

The package configuration is located in `config/configrypt.php`:

```php
return [
    'key' => env('CONFIGRYPT_KEY', env('APP_KEY')),
    'previous_keys' => env('CONFIGRYPT_PREVIOUS_KEYS', ''),
    'prefix' => env('CONFIGRYPT_PREFIX', 'ENC:'),
    'cipher' => env('CONFIGRYPT_CIPHER', 'AES-256-CBC'),
    'auto_decrypt' => env('CONFIGRYPT_AUTO_DECRYPT', false),
];
```

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `CONFIGRYPT_KEY` | `APP_KEY` | Encryption key |
| `CONFIGRYPT_PREVIOUS_KEYS` | _(empty)_ | Comma-separated old keys, used only for decryption |
| `CONFIGRYPT_PREFIX` | `ENC:` | Encrypted value prefix |
| `CONFIGRYPT_CIPHER` | `AES-256-CBC` | Encryption cipher |
| `CONFIGRYPT_AUTO_DECRYPT` | `false` | Enable auto-decryption |

## Error Handling

### Exceptions

**DecryptException** - Thrown when decryption fails
```php
use Illuminate\Contracts\Encryption\DecryptException;

try {
    $decrypted = Configrypt::decrypt('invalid-encrypted-value');
} catch (DecryptException $e) {
    // Handle decryption failure
}
```

**InvalidArgumentException** - Thrown for invalid parameters
```php
try {
    $service = new ConfigryptService(''); // Empty key
} catch (InvalidArgumentException $e) {
    // Handle invalid configuration
}
```

### Error Behavior

- **Production**: Errors are logged but don't break execution
- **Debug mode**: Detailed error information is displayed
- **Helper functions**: Return default values on error
- **Service methods**: Throw exceptions on error

## Testing

### Testing Helpers

```php
// In tests, you can mock the service
$this->mock(ConfigryptService::class, function ($mock) {
    $mock->shouldReceive('decrypt')
         ->with('ENC:test')
         ->andReturn('decrypted-value');
});

// Or use the real service with test configuration
config(['configrypt.key' => 'test-key-32-characters-long---']);
```

### Test Configuration

```php
// TestCase setup
protected function setUp(): void
{
    parent::setUp();
    
    config([
        'configrypt.key' => 'test-encryption-key-32-chars----',
        'configrypt.auto_decrypt' => true,
    ]);
}
```

## Performance Considerations

### Auto-Decryption Performance

- **Bootstrap time**: Minimal impact during app boot
- **Memory usage**: Decrypted values stored in memory
- **CPU usage**: One-time decryption per app lifecycle

### Optimization Tips

1. **Use auto-decryption** for better performance than manual calls
2. **Cache results** if making repeated calls to the same encrypted value
3. **Minimize encrypted values** - only encrypt truly sensitive data

## Security Notes

### Key Management

- **Never commit keys** to version control
- **Use different keys** per environment
- **Rotate keys regularly** using proper procedures

### Encryption Details

- **Algorithm**: AES-256-CBC (default)
- **Key derivation**: PBKDF2 when needed
- **IV generation**: Cryptographically secure random
- **Base64 encoding**: For safe text storage

## Next Steps

- [🛠️ Artisan Commands](Artisan-Commands) - Command-line interface
- [💡 Basic Usage](Basic-Usage) - Usage examples
- [🔒 Security Guide](Security) - Security best practices

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
