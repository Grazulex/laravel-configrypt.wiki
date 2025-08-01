# 📦 Batch Operations

Comprehensive guide to bulk encryption, decryption, and automated secret management with Laravel Configrypt.

## Overview

Batch operations allow you to efficiently process multiple configuration values, migrate entire environment files, and perform bulk encryption/decryption tasks. This is essential for large applications with many secrets or when migrating existing projects to use encrypted configuration.

## Quick Reference

| Operation | Use Case | Command/Method |
|-----------|----------|----------------|
| **Bulk Encrypt** | Multiple values at once | `batchEncrypt($values)` |
| **Environment Migration** | Plain → Encrypted .env | `migrateEnvironmentFile()` |
| **Key Rotation** | Update encryption keys | `rotateKeys()` |
| **Batch Validation** | Verify encrypted values | `batchValidate()` |
| **Performance Testing** | Benchmark operations | `performanceTest()` |

## Bulk Encryption Operations

### Basic Batch Encryption

```php
use LaravelConfigrypt\Services\ConfigryptService;

class BatchEncryptionService
{
    private ConfigryptService $service;
    
    public function __construct(ConfigryptService $service)
    {
        $this->service = $service;
    }
    
    public function batchEncrypt(array $values): array
    {
        $encrypted = [];
        $errors = [];
        $startTime = microtime(true);
        
        foreach ($values as $key => $value) {
            try {
                $encrypted[$key] = $this->service->encrypt($value);
                echo "✓ Encrypted {$key}\n";
            } catch (Exception $e) {
                $errors[$key] = $e->getMessage();
                echo "✗ Failed to encrypt {$key}: " . $e->getMessage() . "\n";
            }
        }
        
        return [
            'encrypted' => $encrypted,
            'errors' => $errors,
            'duration' => microtime(true) - $startTime,
            'processed' => count($values),
            'successful' => count($encrypted),
            'failed' => count($errors),
        ];
    }
}
```

### Large-Scale Configuration Encryption

```php
// Example: Encrypting complete application configuration
$configValues = [
    // Database configurations
    'DB_PASSWORD' => 'primary-database-password',
    'DB_READONLY_PASSWORD' => 'readonly-database-password',
    'DB_ANALYTICS_PASSWORD' => 'analytics-database-password',
    
    // API keys and secrets
    'STRIPE_SECRET_KEY' => 'sk_live_1234567890abcdefghijklmnopqrstuvwxyz',
    'STRIPE_WEBHOOK_SECRET' => 'whsec_1234567890abcdefghijklmnopqrstuvwxyz',
    'PAYPAL_CLIENT_SECRET' => 'paypal-client-secret-here',
    'MAILGUN_API_KEY' => 'key-1234567890abcdef1234567890abcdef',
    'SENDGRID_API_KEY' => 'SG.1234567890abcdef.1234567890abcdefghijklmnopqrstuvwxyz',
    
    // Cloud service credentials
    'AWS_SECRET_ACCESS_KEY' => 'AWS-SECRET-ACCESS-KEY-1234567890ABCDEF',
    'GOOGLE_CLIENT_SECRET' => 'google-oauth-client-secret-here',
    'AZURE_CLIENT_SECRET' => 'azure-ad-client-secret-here',
    
    // Application secrets
    'JWT_SECRET' => 'your-jwt-signing-secret-key-here',
    'SESSION_ENCRYPT_KEY' => 'session-encryption-key-here',
    'WEBHOOK_SECRET' => 'webhook-validation-secret-here',
];

$batchService = new BatchEncryptionService($configryptService);
$result = $batchService->batchEncrypt($configValues);

echo "Batch encryption completed:\n";
echo "- Processed: {$result['processed']} values\n";
echo "- Successful: {$result['successful']} values\n";
echo "- Failed: {$result['failed']} values\n";
echo "- Duration: " . round($result['duration'] * 1000, 2) . "ms\n";
```

## Environment File Migration

### Plain Text to Encrypted Migration

```php
class EnvironmentMigrationService
{
    private ConfigryptService $service;
    private array $secretPatterns;
    
    public function __construct(ConfigryptService $service)
    {
        $this->service = $service;
        $this->secretPatterns = [
            '/.*PASSWORD.*/',
            '/.*SECRET.*/',
            '/.*KEY.*/',
            '/.*TOKEN.*/',
            '/.*CREDENTIAL.*/',
        ];
    }
    
    public function migrateEnvironmentFile(string $content): array
    {
        $lines = explode("\n", $content);
        $migratedLines = [];
        $encrypted = [];
        
        foreach ($lines as $line) {
            $trimmedLine = trim($line);
            
            // Skip comments and empty lines
            if (empty($trimmedLine) || str_starts_with($trimmedLine, '#')) {
                $migratedLines[] = $line;
                continue;
            }
            
            // Process environment variables
            if (str_contains($line, '=')) {
                [$key, $value] = explode('=', $line, 2);
                $key = trim($key);
                $value = trim($value, '"\'');
                
                // Check if this key should be encrypted
                if ($this->shouldEncrypt($key) && !$this->service->isEncrypted($value)) {
                    $encryptedValue = $this->service->encrypt($value);
                    $migratedLines[] = "{$key}={$encryptedValue}";
                    $encrypted[] = $key;
                } else {
                    $migratedLines[] = $line;
                }
            } else {
                $migratedLines[] = $line;
            }
        }
        
        return [
            'content' => implode("\n", $migratedLines),
            'encrypted_keys' => $encrypted,
        ];
    }
    
    private function shouldEncrypt(string $key): bool
    {
        foreach ($this->secretPatterns as $pattern) {
            if (preg_match($pattern, strtoupper($key))) {
                return true;
            }
        }
        return false;
    }
}
```

### Migration Example

```php
// Example: Migrating existing .env file
$existingEnvContent = <<<'ENV'
# Existing .env file with plain text secrets
APP_NAME="My Laravel App"
APP_ENV=production
APP_DEBUG=false

# Database (plain text password)
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel_user
DB_PASSWORD=plain-text-password

# API Keys (plain text)
STRIPE_SECRET=sk_live_plain_text_key
MAILGUN_SECRET=key-plain-text-secret

# Non-sensitive values (keep as-is)
LOG_CHANNEL=stack
LOG_LEVEL=error
ENV;

$migrationService = new EnvironmentMigrationService($configryptService);
$result = $migrationService->migrateEnvironmentFile($existingEnvContent);

echo "Migration completed!\n";
echo "Encrypted keys: " . implode(', ', $result['encrypted_keys']) . "\n";

// Save migrated content
file_put_contents('.env.migrated', $result['content']);
```

## Automated Environment File Generation

### Template-Based Generation

```php
class EnvironmentGenerator
{
    private ConfigryptService $service;
    
    public function generateEnvironmentFile(array $encryptedValues, array $template = []): string
    {
        $envContent = [];
        
        // Add header
        $envContent[] = '# Laravel Application Configuration';
        $envContent[] = '# Generated on ' . date('Y-m-d H:i:s');
        $envContent[] = '';
        
        // Add template values (non-encrypted)
        foreach ($template as $section => $values) {
            $envContent[] = "# {$section}";
            foreach ($values as $key => $value) {
                $envContent[] = "{$key}={$value}";
            }
            $envContent[] = '';
        }
        
        // Add encrypted values in categories
        $categories = [
            'Database Configuration' => ['DB_'],
            'API Keys and Secrets' => ['STRIPE_', 'PAYPAL_', 'MAILGUN_', 'SENDGRID_'],
            'Cloud Services' => ['AWS_', 'GOOGLE_', 'AZURE_'],
            'Application Secrets' => ['JWT_', 'SESSION_', 'WEBHOOK_'],
        ];
        
        foreach ($categories as $category => $prefixes) {
            $categoryValues = $this->filterValuesByPrefixes($encryptedValues, $prefixes);
            
            if (!empty($categoryValues)) {
                $envContent[] = "# {$category}";
                foreach ($categoryValues as $key => $value) {
                    $envContent[] = "{$key}={$value}";
                }
                $envContent[] = '';
            }
        }
        
        return implode("\n", $envContent);
    }
    
    private function filterValuesByPrefixes(array $values, array $prefixes): array
    {
        $filtered = [];
        
        foreach ($values as $key => $value) {
            foreach ($prefixes as $prefix) {
                if (str_starts_with($key, $prefix)) {
                    $filtered[$key] = $value;
                    break;
                }
            }
        }
        
        return $filtered;
    }
}
```

## Bulk Validation and Testing

### Batch Validation Service

```php
class BatchValidationService
{
    private ConfigryptService $service;
    
    public function batchValidate(array $encryptedValues): array
    {
        $results = [];
        $startTime = microtime(true);
        
        foreach ($encryptedValues as $key => $encryptedValue) {
            try {
                $decrypted = $this->service->decrypt($encryptedValue);
                $results[$key] = [
                    'status' => 'valid',
                    'length' => strlen($decrypted),
                    'preview' => substr($decrypted, 0, 10) . '...',
                    'is_encrypted' => $this->service->isEncrypted($encryptedValue),
                ];
            } catch (Exception $e) {
                $results[$key] = [
                    'status' => 'invalid',
                    'error' => $e->getMessage(),
                    'is_encrypted' => $this->service->isEncrypted($encryptedValue),
                ];
            }
        }
        
        return [
            'results' => $results,
            'duration' => microtime(true) - $startTime,
            'total' => count($encryptedValues),
            'valid' => count(array_filter($results, fn($r) => $r['status'] === 'valid')),
            'invalid' => count(array_filter($results, fn($r) => $r['status'] === 'invalid')),
        ];
    }
    
    public function generateValidationReport(array $validationResult): string
    {
        $report = "# Encryption Validation Report\n\n";
        $report .= "**Summary:**\n";
        $report .= "- Total values: {$validationResult['total']}\n";
        $report .= "- Valid: {$validationResult['valid']}\n";
        $report .= "- Invalid: {$validationResult['invalid']}\n";
        $report .= "- Duration: " . round($validationResult['duration'] * 1000, 2) . "ms\n\n";
        
        $report .= "**Detailed Results:**\n\n";
        
        foreach ($validationResult['results'] as $key => $result) {
            $status = $result['status'] === 'valid' ? '✅' : '❌';
            $report .= "- {$status} **{$key}**: {$result['status']}";
            
            if ($result['status'] === 'valid') {
                $report .= " (length: {$result['length']})";
            } else {
                $report .= " - {$result['error']}";
            }
            $report .= "\n";
        }
        
        return $report;
    }
}
```

## Bulk Key Rotation

### Key Rotation Service

```php
class KeyRotationService
{
    public function rotateKeys(
        ConfigryptService $oldService, 
        ConfigryptService $newService, 
        array $encryptedValues
    ): array {
        $rotated = [];
        $errors = [];
        $startTime = microtime(true);
        
        foreach ($encryptedValues as $key => $oldEncryptedValue) {
            try {
                // Decrypt with old key
                $plainText = $oldService->decrypt($oldEncryptedValue);
                
                // Encrypt with new key
                $newEncryptedValue = $newService->encrypt($plainText);
                
                $rotated[$key] = $newEncryptedValue;
                echo "✓ Rotated {$key}\n";
            } catch (Exception $e) {
                $errors[$key] = $e->getMessage();
                echo "✗ Failed to rotate {$key}: " . $e->getMessage() . "\n";
            }
        }
        
        return [
            'rotated' => $rotated,
            'errors' => $errors,
            'duration' => microtime(true) - $startTime,
            'total' => count($encryptedValues),
            'successful' => count($rotated),
            'failed' => count($errors),
        ];
    }
    
    public function rotateEnvironmentFile(string $envPath, string $oldKey, string $newKey): bool
    {
        if (!file_exists($envPath)) {
            throw new FileNotFoundException("Environment file not found: {$envPath}");
        }
        
        $oldService = new ConfigryptService($oldKey);
        $newService = new ConfigryptService($newKey);
        
        $content = file_get_contents($envPath);
        $lines = explode("\n", $content);
        $rotatedLines = [];
        
        foreach ($lines as $line) {
            if (str_contains($line, '=') && str_contains($line, 'ENC:')) {
                [$key, $encryptedValue] = explode('=', $line, 2);
                
                try {
                    $plainText = $oldService->decrypt($encryptedValue);
                    $newEncryptedValue = $newService->encrypt($plainText);
                    $rotatedLines[] = "{$key}={$newEncryptedValue}";
                } catch (Exception $e) {
                    // Keep original line if rotation fails
                    $rotatedLines[] = $line;
                }
            } else {
                $rotatedLines[] = $line;
            }
        }
        
        // Backup original file
        copy($envPath, $envPath . '.backup.' . date('Y-m-d-H-i-s'));
        
        // Write rotated content
        return file_put_contents($envPath, implode("\n", $rotatedLines)) !== false;
    }
}
```

## Performance Testing and Optimization

### Performance Benchmarking

```php
class PerformanceTester
{
    private ConfigryptService $service;
    
    public function performanceTest(int $iterations = 100): array
    {
        $testValue = 'performance-test-value-' . str_repeat('x', 50);
        
        // Encryption performance
        $encryptStart = microtime(true);
        $encrypted = [];
        for ($i = 0; $i < $iterations; $i++) {
            $encrypted[] = $this->service->encrypt($testValue . $i);
        }
        $encryptDuration = microtime(true) - $encryptStart;
        
        // Decryption performance
        $decryptStart = microtime(true);
        $decrypted = [];
        foreach ($encrypted as $encValue) {
            $decrypted[] = $this->service->decrypt($encValue);
        }
        $decryptDuration = microtime(true) - $decryptStart;
        
        return [
            'iterations' => $iterations,
            'encrypt_total' => $encryptDuration,
            'encrypt_avg' => $encryptDuration / $iterations,
            'decrypt_total' => $decryptDuration,
            'decrypt_avg' => $decryptDuration / $iterations,
            'total_time' => $encryptDuration + $decryptDuration,
            'ops_per_second' => $iterations / ($encryptDuration + $decryptDuration),
        ];
    }
    
    public function generatePerformanceReport(array $perfResult): string
    {
        $report = "# Performance Test Report\n\n";
        $report .= "**Test Configuration:**\n";
        $report .= "- Iterations: {$perfResult['iterations']}\n\n";
        
        $report .= "**Encryption Performance:**\n";
        $report .= "- Total time: " . round($perfResult['encrypt_total'] * 1000, 2) . "ms\n";
        $report .= "- Average per operation: " . round($perfResult['encrypt_avg'] * 1000, 4) . "ms\n\n";
        
        $report .= "**Decryption Performance:**\n";
        $report .= "- Total time: " . round($perfResult['decrypt_total'] * 1000, 2) . "ms\n";
        $report .= "- Average per operation: " . round($perfResult['decrypt_avg'] * 1000, 4) . "ms\n\n";
        
        $report .= "**Overall Performance:**\n";
        $report .= "- Total time: " . round($perfResult['total_time'] * 1000, 2) . "ms\n";
        $report .= "- Operations per second: " . round($perfResult['ops_per_second']) . "\n";
        
        return $report;
    }
}
```

## Artisan Commands for Batch Operations

### Custom Artisan Commands

```php
// app/Console/Commands/BatchEncryptCommand.php
class BatchEncryptCommand extends Command
{
    protected $signature = 'configrypt:batch-encrypt 
                            {--file= : JSON file with key-value pairs to encrypt}
                            {--output= : Output file for encrypted values}';
    
    protected $description = 'Encrypt multiple values from a JSON file';
    
    public function handle(ConfigryptService $service): int
    {
        $file = $this->option('file');
        $output = $this->option('output') ?? 'encrypted-values.json';
        
        if (!$file || !file_exists($file)) {
            $this->error('Input file not found or not specified');
            return 1;
        }
        
        $values = json_decode(file_get_contents($file), true);
        
        if (!$values) {
            $this->error('Invalid JSON in input file');
            return 1;
        }
        
        $this->info("Encrypting " . count($values) . " values...");
        
        $batchService = new BatchEncryptionService($service);
        $result = $batchService->batchEncrypt($values);
        
        // Save encrypted values
        file_put_contents($output, json_encode($result['encrypted'], JSON_PRETTY_PRINT));
        
        $this->info("✅ Encryption completed!");
        $this->table(
            ['Metric', 'Value'],
            [
                ['Processed', $result['processed']],
                ['Successful', $result['successful']],
                ['Failed', $result['failed']],
                ['Duration', round($result['duration'] * 1000, 2) . 'ms'],
            ]
        );
        
        if (!empty($result['errors'])) {
            $this->error('Errors occurred:');
            foreach ($result['errors'] as $key => $error) {
                $this->error("- {$key}: {$error}");
            }
        }
        
        return 0;
    }
}
```

```php
// app/Console/Commands/MigrateEnvCommand.php
class MigrateEnvCommand extends Command
{
    protected $signature = 'configrypt:migrate-env 
                            {--file=.env : Environment file to migrate}
                            {--backup : Create backup of original file}';
    
    protected $description = 'Migrate .env file from plain text to encrypted values';
    
    public function handle(ConfigryptService $service): int
    {
        $file = $this->option('file');
        
        if (!file_exists($file)) {
            $this->error("File not found: {$file}");
            return 1;
        }
        
        if ($this->option('backup')) {
            $backup = $file . '.backup.' . date('Y-m-d-H-i-s');
            copy($file, $backup);
            $this->info("✅ Backup created: {$backup}");
        }
        
        $content = file_get_contents($file);
        $migrationService = new EnvironmentMigrationService($service);
        $result = $migrationService->migrateEnvironmentFile($content);
        
        // Write migrated content
        file_put_contents($file, $result['content']);
        
        $this->info("✅ Migration completed!");
        $this->info("Encrypted keys: " . implode(', ', $result['encrypted_keys']));
        
        return 0;
    }
}
```

## Automation Scripts

### Bash Script for Batch Operations

```bash
#!/bin/bash
# batch-encrypt.sh - Encrypt multiple values at once

if [ $# -eq 0 ]; then
    echo "Usage: $0 <value1> <value2> ..."
    echo "Example: $0 'secret1' 'secret2' 'secret3'"
    exit 1
fi

echo "Encrypting $# values..."
echo "========================"

for value in "$@"; do
    encrypted=$(php artisan configrypt:encrypt "$value" | grep 'ENC:' | head -1)
    echo "Value: $value"
    echo "Encrypted: $encrypted"
    echo
done

echo "Batch encryption completed!"
```

### PHP Migration Script

```php
#!/usr/bin/env php
<?php
// migrate-env.php - Migrate .env file from plain to encrypted

require_once 'vendor/autoload.php';

use LaravelConfigrypt\Services\ConfigryptService;

$envFile = $argv[1] ?? '.env';

if (!file_exists($envFile)) {
    echo "Error: .env file not found: {$envFile}\n";
    exit(1);
}

$service = app(ConfigryptService::class);
$content = file_get_contents($envFile);

$migrationService = new EnvironmentMigrationService($service);
$result = $migrationService->migrateEnvironmentFile($content);

// Backup original
$backup = $envFile . '.backup.' . date('Y-m-d-H-i-s');
copy($envFile, $backup);
echo "✅ Backup created: {$backup}\n";

// Write migrated content
file_put_contents($envFile, $result['content']);

echo "✅ Migration complete!\n";
echo "Encrypted keys: " . implode(', ', $result['encrypted_keys']) . "\n";
```

## Best Practices

### 1. Always Create Backups

```php
// Always backup before bulk operations
public function safelyMigrateEnvironment(string $envFile): array
{
    $backup = $envFile . '.backup.' . date('Y-m-d-H-i-s');
    
    if (!copy($envFile, $backup)) {
        throw new RuntimeException("Failed to create backup: {$backup}");
    }
    
    // Proceed with migration
    return $this->migrateEnvironmentFile(file_get_contents($envFile));
}
```

### 2. Validate After Operations

```php
// Always validate encrypted values after bulk operations
public function encryptAndValidate(array $values): array
{
    $encrypted = $this->batchEncrypt($values);
    
    if ($encrypted['failed'] > 0) {
        throw new RuntimeException('Some values failed to encrypt');
    }
    
    $validation = $this->batchValidate($encrypted['encrypted']);
    
    if ($validation['invalid'] > 0) {
        throw new RuntimeException('Some encrypted values failed validation');
    }
    
    return $encrypted;
}
```

### 3. Use Transactions for File Operations

```php
public function atomicEnvironmentUpdate(string $envFile, callable $operation): bool
{
    $tempFile = $envFile . '.tmp';
    
    try {
        // Perform operation on temporary file
        $result = $operation(file_get_contents($envFile));
        file_put_contents($tempFile, $result);
        
        // Validate temporary file
        if (!$this->validateEnvironmentFile($tempFile)) {
            throw new RuntimeException('Validation failed');
        }
        
        // Atomic move
        return rename($tempFile, $envFile);
    } catch (Exception $e) {
        if (file_exists($tempFile)) {
            unlink($tempFile);
        }
        throw $e;
    }
}
```

## Next Steps

- [🔄 Multi-Environment Setup](Multi-Environment-Setup) - Environment-specific configurations
- [🔑 Key Rotation](Key-Rotation) - Advanced key management
- [🚨 Troubleshooting](Troubleshooting) - Debug batch operation issues

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
