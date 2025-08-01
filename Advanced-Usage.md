# 🔧 Advanced Usage

Advanced usage patterns and integration techniques for Laravel Configrypt in complex scenarios.

## Service Container Integration

### Dependency Injection

Inject Laravel Configrypt services into any class resolved through Laravel's service container:

```php
use LaravelConfigrypt\Services\ConfigryptService;
use LaravelConfigrypt\Support\EnvironmentDecryptor;

class EncryptionController extends Controller
{
    public function __construct(
        private ConfigryptService $configrypt,
        private EnvironmentDecryptor $envDecryptor
    ) {}

    public function encrypt(Request $request)
    {
        $encrypted = $this->configrypt->encrypt($request->value);
        
        return response()->json([
            'encrypted' => $encrypted,
            'prefix' => $this->configrypt->getPrefix()
        ]);
    }
    
    public function getEnvironmentValue(string $key)
    {
        $value = $this->envDecryptor->get($key);
        return response()->json(['value' => $value]);
    }
}
```

### Service Resolution

Resolve services manually when needed:

```php
// Main encryption service
$configrypt = app(ConfigryptService::class);
$encrypted = $configrypt->encrypt('secret-value');

// Environment decryption service
$envDecryptor = app(EnvironmentDecryptor::class);
$dbPassword = $envDecryptor->get('DB_PASSWORD');

// Using service aliases
$configrypt = app('configrypt');
$envDecryptor = app('configrypt.env');
```

## Multiple Access Patterns

### Pattern 1: Auto-Decryption (Recommended)

Enable auto-decryption for seamless integration with existing code:

```php
// .env configuration
CONFIGRYPT_AUTO_DECRYPT=true
DB_PASSWORD=ENC:encrypted-password
STRIPE_SECRET=ENC:encrypted-stripe-key

// Your existing code works without changes
class DatabaseManager
{
    public function connect()
    {
        $config = [
            'host' => env('DB_HOST'),
            'password' => env('DB_PASSWORD'), // Automatically decrypted
            'username' => env('DB_USERNAME'),
        ];
        
        return new PDO($this->buildDsn($config), $config['username'], $config['password']);
    }
}

class PaymentService
{
    public function __construct()
    {
        // Works seamlessly with auto-decryption
        $this->stripeSecret = env('STRIPE_SECRET'); // Automatically decrypted
    }
}
```

### Pattern 2: Explicit Helpers (Recommended for New Code)

Use helper functions for explicit control and better code documentation:

```php
class ApiKeyManager
{
    public function getStripeSecret(): string
    {
        // Primary helper function with fallback
        return configrypt_env('STRIPE_SECRET', 'default-key');
    }
    
    public function getMailgunKey(): string
    {
        // Alias helper function
        return encrypted_env('MAILGUN_SECRET');
    }
    
    public function getJwtSecret(): string
    {
        // Str macro for easy migration from env()
        return Str::decryptEnv('JWT_SECRET');
    }
    
    public function validateApiKeys(): bool
    {
        $keys = [
            'stripe' => configrypt_env('STRIPE_SECRET'),
            'mailgun' => configrypt_env('MAILGUN_SECRET'),
            'jwt' => configrypt_env('JWT_SECRET'),
        ];
        
        return collect($keys)->every(fn($key) => !empty($key));
    }
}
```

### Pattern 3: Facade Usage

Use facades for advanced operations and programmatic encryption:

```php
use LaravelConfigrypt\Facades\Configrypt;
use LaravelConfigrypt\Facades\ConfigryptEnv;

class ConfigurationService
{
    public function encryptSensitiveConfig(array $config): array
    {
        $sensitiveKeys = ['password', 'secret', 'key', 'token'];
        
        foreach ($config as $key => $value) {
            if ($this->isSensitive($key, $sensitiveKeys)) {
                $config[$key] = Configrypt::encrypt($value);
            }
        }
        
        return $config;
    }
    
    public function getAllDecryptedEnvVars(): array
    {
        $env = [];
        foreach ($_ENV as $key => $value) {
            if (Configrypt::isEncrypted($value)) {
                $env[$key] = Configrypt::decrypt($value);
            } else {
                $env[$key] = $value;
            }
        }
        return $env;
    }
    
    private function isSensitive(string $key, array $sensitiveKeys): bool
    {
        return collect($sensitiveKeys)->some(fn($sensitive) => 
            Str::contains(strtolower($key), $sensitive)
        );
    }
}
```

## Advanced Auto-Decryption Features

### How Auto-Decryption Works

Auto-decryption is a sophisticated feature that modifies Laravel's environment handling:

```php
class EnvironmentDecryptionService
{
    public function enableAutoDecryption(): void
    {
        // 1. Decrypt all ENC: prefixed environment variables
        $this->decryptEnvironmentVariables();
        
        // 2. Update PHP's environment arrays
        $this->updatePhpEnvironment();
        
        // 3. Clear Laravel's internal environment cache
        $this->clearLaravelEnvironmentCache();
    }
    
    private function decryptEnvironmentVariables(): void
    {
        foreach ($_ENV as $key => $value) {
            if ($this->configryptService->isEncrypted($value)) {
                $decrypted = $this->configryptService->decrypt($value);
                
                // Update all PHP environment sources
                $_ENV[$key] = $decrypted;
                $_SERVER[$key] = $decrypted;
                putenv("{$key}={$decrypted}");
            }
        }
    }
    
    private function clearLaravelEnvironmentCache(): void
    {
        // Use reflection to clear Laravel's internal env cache
        $repository = app()->make('env');
        if (method_exists($repository, 'clearCache')) {
            $repository->clearCache();
        }
    }
}
```

### Auto-Decryption Timing

```php
public function boot(): void
{
    // Auto-decryption happens very early in the boot process
    if (config('configrypt.auto_decrypt', false)) {
        $this->enableAutoDecryption();
    }
    
    // After this point, env() calls return decrypted values
}
```

## Custom Encryption Implementations

### Custom Cipher Support

Extend the service to support additional ciphers:

```php
class ExtendedConfigryptService extends ConfigryptService
{
    protected array $supportedCiphers = [
        'AES-256-CBC',
        'AES-128-CBC',
        'AES-256-GCM', // Custom addition
    ];
    
    public function encrypt(string $value): string
    {
        if ($this->cipher === 'AES-256-GCM') {
            return $this->encryptGCM($value);
        }
        
        return parent::encrypt($value);
    }
    
    public function decrypt(string $encryptedValue): string
    {
        $value = $this->removePrefix($encryptedValue);
        
        if ($this->cipher === 'AES-256-GCM') {
            return $this->decryptGCM($value);
        }
        
        return parent::decrypt($encryptedValue);
    }
    
    private function encryptGCM(string $value): string
    {
        $iv = random_bytes(16);
        $tag = '';
        
        $encrypted = openssl_encrypt(
            $value,
            'AES-256-GCM',
            $this->key,
            OPENSSL_RAW_DATA,
            $iv,
            $tag
        );
        
        return $this->prefix . base64_encode($iv . $tag . $encrypted);
    }
}
```

### Custom Service Registration

Register your custom implementation:

```php
// In AppServiceProvider
public function register(): void
{
    $this->app->singleton(ConfigryptService::class, function ($app) {
        return new ExtendedConfigryptService(
            key: config('configrypt.key'),
            cipher: config('configrypt.cipher'),
            prefix: config('configrypt.prefix')
        );
    });
}
```

## Batch Operations

### Batch Encryption Service

```php
class BatchEncryptionService
{
    public function __construct(
        private ConfigryptService $configrypt
    ) {}
    
    public function encryptEnvironmentFile(string $filePath): array
    {
        $content = file_get_contents($filePath);
        $lines = explode("\n", $content);
        $encrypted = [];
        $errors = [];
        
        foreach ($lines as $lineNumber => $line) {
            if ($this->shouldEncryptLine($line)) {
                try {
                    $newLine = $this->encryptLine($line);
                    $lines[$lineNumber] = $newLine;
                    $encrypted[] = $line;
                } catch (Exception $e) {
                    $errors[] = [
                        'line' => $lineNumber + 1,
                        'content' => $line,
                        'error' => $e->getMessage()
                    ];
                }
            }
        }
        
        // Write back to file
        file_put_contents($filePath, implode("\n", $lines));
        
        return [
            'encrypted_count' => count($encrypted),
            'errors' => $errors,
            'encrypted_lines' => $encrypted
        ];
    }
    
    private function shouldEncryptLine(string $line): bool
    {
        // Skip comments and empty lines
        if (empty(trim($line)) || str_starts_with(trim($line), '#')) {
            return false;
        }
        
        // Check if line contains sensitive variables
        $sensitivePatterns = [
            '/^.*PASSWORD=/i',
            '/^.*SECRET=/i',
            '/^.*KEY=/i',
            '/^.*TOKEN=/i',
            '/^.*PRIVATE=/i',
        ];
        
        foreach ($sensitivePatterns as $pattern) {
            if (preg_match($pattern, $line) && !str_contains($line, 'ENC:')) {
                return true;
            }
        }
        
        return false;
    }
    
    private function encryptLine(string $line): string
    {
        [$key, $value] = explode('=', $line, 2);
        $encrypted = $this->configrypt->encrypt($value);
        
        return $key . '=' . $encrypted;
    }
}
```

### Batch Decryption

```php
class BatchDecryptionService
{
    public function decryptMultipleValues(array $encryptedValues): array
    {
        $results = [];
        
        foreach ($encryptedValues as $key => $encryptedValue) {
            try {
                $results[$key] = [
                    'success' => true,
                    'decrypted' => $this->configrypt->decrypt($encryptedValue),
                    'original' => $encryptedValue
                ];
            } catch (Exception $e) {
                $results[$key] = [
                    'success' => false,
                    'error' => $e->getMessage(),
                    'original' => $encryptedValue
                ];
            }
        }
        
        return $results;
    }
    
    public function validateEnvironmentFile(string $filePath): array
    {
        $content = file_get_contents($filePath);
        $lines = explode("\n", $content);
        $validation = [];
        
        foreach ($lines as $lineNumber => $line) {
            if (str_contains($line, 'ENC:')) {
                [$key, $encryptedValue] = explode('=', $line, 2);
                
                try {
                    $this->configrypt->decrypt($encryptedValue);
                    $validation[] = [
                        'line' => $lineNumber + 1,
                        'key' => $key,
                        'status' => 'valid',
                        'encrypted_value' => $encryptedValue
                    ];
                } catch (Exception $e) {
                    $validation[] = [
                        'line' => $lineNumber + 1,
                        'key' => $key,
                        'status' => 'invalid',
                        'error' => $e->getMessage(),
                        'encrypted_value' => $encryptedValue
                    ];
                }
            }
        }
        
        return $validation;
    }
}
```

## Runtime Configuration Changes

### Dynamic Configuration

```php
class DynamicConfigryptService
{
    public function switchKey(string $newKey): void
    {
        // Create new service instance with new key
        $newService = new ConfigryptService(
            key: $newKey,
            cipher: config('configrypt.cipher'),
            prefix: config('configrypt.prefix')
        );
        
        // Replace in container
        app()->instance(ConfigryptService::class, $newService);
        app()->instance('configrypt', $newService);
        
        // Re-decrypt environment if auto-decrypt is enabled
        if (config('configrypt.auto_decrypt')) {
            $this->reDecryptEnvironment($newService);
        }
    }
    
    public function switchCipher(string $newCipher): void
    {
        config(['configrypt.cipher' => $newCipher]);
        
        $newService = new ConfigryptService(
            key: config('configrypt.key'),
            cipher: $newCipher,
            prefix: config('configrypt.prefix')
        );
        
        app()->instance(ConfigryptService::class, $newService);
    }
    
    private function reDecryptEnvironment(ConfigryptService $service): void
    {
        $decryptor = new EnvironmentDecryptor($service);
        
        foreach ($_ENV as $key => $value) {
            if ($service->isEncrypted($value)) {
                $decrypted = $service->decrypt($value);
                $_ENV[$key] = $decrypted;
                $_SERVER[$key] = $decrypted;
                putenv("{$key}={$decrypted}");
            }
        }
    }
}
```

## Integration with External Systems

### Vault Integration

```php
class VaultConfigryptIntegration
{
    public function __construct(
        private VaultClient $vault,
        private ConfigryptService $configrypt
    ) {}
    
    public function encryptAndStore(string $path, string $key, string $value): void
    {
        // Encrypt the value
        $encrypted = $this->configrypt->encrypt($value);
        
        // Store in Vault
        $this->vault->write($path, [$key => $encrypted]);
    }
    
    public function retrieveAndDecrypt(string $path, string $key): string
    {
        // Get from Vault
        $data = $this->vault->read($path);
        $encryptedValue = $data[$key];
        
        // Decrypt and return
        return $this->configrypt->decrypt($encryptedValue);
    }
    
    public function migrateToConfigrypt(string $vaultPath): array
    {
        $secrets = $this->vault->read($vaultPath);
        $migrated = [];
        
        foreach ($secrets as $key => $value) {
            $encrypted = $this->configrypt->encrypt($value);
            $migrated[$key] = $encrypted;
        }
        
        return $migrated;
    }
}
```

### AWS KMS Integration

```php
class KmsConfigryptIntegration
{
    public function __construct(
        private KmsClient $kms,
        private ConfigryptService $configrypt
    ) {}
    
    public function encryptWithKms(string $value, string $keyId): string
    {
        // First encrypt with Configrypt
        $configryptEncrypted = $this->configrypt->encrypt($value);
        
        // Then encrypt with KMS for additional security
        $result = $this->kms->encrypt([
            'KeyId' => $keyId,
            'Plaintext' => $configryptEncrypted
        ]);
        
        return base64_encode($result['CiphertextBlob']);
    }
    
    public function decryptWithKms(string $encryptedValue): string
    {
        // First decrypt with KMS
        $result = $this->kms->decrypt([
            'CiphertextBlob' => base64_decode($encryptedValue)
        ]);
        
        $configryptEncrypted = $result['Plaintext'];
        
        // Then decrypt with Configrypt
        return $this->configrypt->decrypt($configryptEncrypted);
    }
}
```

## Performance Optimization

### Caching Decrypted Values

```php
class CachedConfigryptService
{
    private array $cache = [];
    
    public function __construct(
        private ConfigryptService $configrypt
    ) {}
    
    public function decrypt(string $encryptedValue): string
    {
        $hash = hash('sha256', $encryptedValue);
        
        if (!isset($this->cache[$hash])) {
            $this->cache[$hash] = $this->configrypt->decrypt($encryptedValue);
        }
        
        return $this->cache[$hash];
    }
    
    public function clearCache(): void
    {
        $this->cache = [];
    }
    
    public function getCacheStats(): array
    {
        return [
            'cached_values' => count($this->cache),
            'memory_usage' => memory_get_usage(),
            'cache_keys' => array_keys($this->cache)
        ];
    }
}
```

### Lazy Loading

```php
class LazyConfigryptService
{
    private ?ConfigryptService $service = null;
    
    public function encrypt(string $value): string
    {
        return $this->getService()->encrypt($value);
    }
    
    public function decrypt(string $encryptedValue): string
    {
        return $this->getService()->decrypt($encryptedValue);
    }
    
    private function getService(): ConfigryptService
    {
        if ($this->service === null) {
            $this->service = app(ConfigryptService::class);
        }
        
        return $this->service;
    }
}
```

## Testing Advanced Features

### Test Helpers

```php
trait ConfigryptTestHelpers
{
    protected function setTestKey(string $key): void
    {
        config(['configrypt.key' => $key]);
        
        // Recreate service with test key
        $service = new ConfigryptService(
            key: $key,
            cipher: config('configrypt.cipher'),
            prefix: config('configrypt.prefix')
        );
        
        app()->instance(ConfigryptService::class, $service);
    }
    
    protected function encryptForTest(string $value): string
    {
        return app(ConfigryptService::class)->encrypt($value);
    }
    
    protected function assertEncrypted(string $value): void
    {
        $this->assertTrue(
            app(ConfigryptService::class)->isEncrypted($value),
            "Value is not encrypted: {$value}"
        );
    }
    
    protected function assertDecrypts(string $encrypted, string $expected): void
    {
        $decrypted = app(ConfigryptService::class)->decrypt($encrypted);
        $this->assertEquals($expected, $decrypted);
    }
}
```

### Advanced Test Cases

```php
class AdvancedConfigryptTest extends TestCase
{
    use ConfigryptTestHelpers;
    
    public function test_multiple_encryption_keys()
    {
        $key1 = 'test-key-1-32-characters-long--';
        $key2 = 'test-key-2-32-characters-long--';
        
        // Encrypt with first key
        $this->setTestKey($key1);
        $encrypted1 = $this->encryptForTest('secret1');
        
        // Encrypt with second key
        $this->setTestKey($key2);
        $encrypted2 = $this->encryptForTest('secret2');
        
        // Verify decryption with correct keys
        $this->setTestKey($key1);
        $this->assertDecrypts($encrypted1, 'secret1');
        
        $this->setTestKey($key2);
        $this->assertDecrypts($encrypted2, 'secret2');
    }
    
    public function test_batch_operations()
    {
        $batchService = new BatchEncryptionService(
            app(ConfigryptService::class)
        );
        
        $values = ['secret1', 'secret2', 'secret3'];
        $encrypted = [];
        
        foreach ($values as $value) {
            $encrypted[] = $this->encryptForTest($value);
        }
        
        $batchDecryptor = new BatchDecryptionService(
            app(ConfigryptService::class)
        );
        
        $results = $batchDecryptor->decryptMultipleValues($encrypted);
        
        $this->assertCount(3, $results);
        foreach ($results as $result) {
            $this->assertTrue($result['success']);
        }
    }
}
```

## Next Steps

- [📦 Batch Operations](Batch-Operations) - Bulk encryption workflows
- [🔐 Key Rotation](Key-Rotation) - Advanced key management
- [🚨 Troubleshooting](Troubleshooting) - Advanced debugging techniques

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
