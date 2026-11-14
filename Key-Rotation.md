# 🔑 Key Rotation

Advanced key management strategies for Laravel Configrypt, including secure key rotation, emergency procedures, and automated key lifecycle management.

## Overview

Key rotation is a critical security practice that involves regularly changing encryption keys to minimize the impact of potential key compromise. Laravel Configrypt provides robust tools and strategies for seamless key rotation without service disruption.

## Quick Reference

| Operation | Purpose | Risk Level |
|-----------|---------|------------|
| **Scheduled Rotation** | Regular security maintenance | Low |
| **Emergency Rotation** | Response to suspected compromise | High |
| **Migration Rotation** | Environment changes | Medium |
| **Compliance Rotation** | Regulatory requirements | Low |

For a single `.env` file, the built-in command is enough:

```bash
php artisan configrypt:rotate-keys --new-key="$NEW_KEY"
```

See [Artisan Commands](#artisan-commands) below for all options.

## Key Rotation Strategies

### 1. Blue-Green Key Rotation

Most secure approach with zero downtime:

```php
class BlueGreenKeyRotation
{
    private ConfigryptService $currentService;
    private ConfigryptService $newService;
    
    public function __construct(string $currentKey, string $newKey)
    {
        $this->currentService = new ConfigryptService($currentKey);
        $this->newService = new ConfigryptService($newKey);
    }
    
    public function rotateWithZeroDowntime(array $encryptedValues): array
    {
        $phases = [
            'prepare' => [],
            'migrate' => [],
            'validate' => [],
            'finalize' => []
        ];
        
        // Phase 1: Prepare new encrypted values
        $phases['prepare'] = $this->prepareNewValues($encryptedValues);
        
        // Phase 2: Deploy dual-key configuration
        $phases['migrate'] = $this->deployDualKeyConfig($phases['prepare']);
        
        // Phase 3: Validate new keys work
        $phases['validate'] = $this->validateNewKeys($phases['migrate']);
        
        // Phase 4: Remove old keys
        $phases['finalize'] = $this->finalizeRotation($phases['validate']);
        
        return $phases;
    }
    
    private function prepareNewValues(array $encryptedValues): array
    {
        $newValues = [];
        $errors = [];
        
        foreach ($encryptedValues as $key => $encryptedValue) {
            try {
                // Decrypt with current key
                $plainText = $this->currentService->decrypt($encryptedValue);
                
                // Encrypt with new key
                $newValues[$key] = $this->newService->encrypt($plainText);
                
                echo "✓ Prepared new value for {$key}\n";
            } catch (Exception $e) {
                $errors[$key] = $e->getMessage();
                echo "✗ Failed to prepare {$key}: " . $e->getMessage() . "\n";
            }
        }
        
        return ['values' => $newValues, 'errors' => $errors];
    }
    
    private function deployDualKeyConfig(array $preparedData): array
    {
        // Create configuration that supports both keys during transition
        $config = [
            'configrypt' => [
                'keys' => [
                    'current' => config('configrypt.key'),
                    'new' => $this->newService->getKey(),
                ],
                'rotation_mode' => true,
                'fallback_enabled' => true,
            ]
        ];
        
        return ['config' => $config, 'values' => $preparedData['values']];
    }
    
    private function validateNewKeys(array $migrationData): array
    {
        $validationResults = [];
        
        foreach ($migrationData['values'] as $key => $newEncryptedValue) {
            try {
                $decrypted = $this->newService->decrypt($newEncryptedValue);
                $validationResults[$key] = [
                    'status' => 'valid',
                    'length' => strlen($decrypted),
                    'checksum' => md5($decrypted)
                ];
            } catch (Exception $e) {
                $validationResults[$key] = [
                    'status' => 'invalid',
                    'error' => $e->getMessage()
                ];
            }
        }
        
        return $validationResults;
    }
    
    private function finalizeRotation(array $validationResults): array
    {
        $successful = array_filter($validationResults, fn($r) => $r['status'] === 'valid');
        
        if (count($successful) !== count($validationResults)) {
            throw new RuntimeException('Validation failed for some keys. Rotation aborted.');
        }
        
        // Update configuration to use only new key
        config(['configrypt.key' => $this->newService->getKey()]);
        config(['configrypt.rotation_mode' => false]);
        
        return ['status' => 'completed', 'rotated_keys' => array_keys($successful)];
    }
}
```

### 2. Rolling Key Rotation

Gradual rotation for large deployments:

```php
class RollingKeyRotation
{
    private array $keyHistory;
    private ConfigryptService $currentService;
    
    public function __construct(array $keyHistory = [])
    {
        $this->keyHistory = $keyHistory;
        $this->currentService = new ConfigryptService(end($keyHistory));
    }
    
    public function rotateKeysByBatch(array $encryptedValues, int $batchSize = 10): Generator
    {
        $newKey = $this->generateNewKey();
        $newService = new ConfigryptService($newKey);
        
        $batches = array_chunk($encryptedValues, $batchSize, true);
        
        foreach ($batches as $batchIndex => $batch) {
            yield $this->rotateBatch($batch, $newService, $batchIndex);
            
            // Optional: Add delay between batches
            if ($batchIndex < count($batches) - 1) {
                sleep(1); // 1 second delay
            }
        }
        
        // Update key history
        $this->keyHistory[] = $newKey;
        $this->currentService = $newService;
    }
    
    private function rotateBatch(array $batch, ConfigryptService $newService, int $batchIndex): array
    {
        $rotated = [];
        $errors = [];
        
        echo "Processing batch {$batchIndex} (" . count($batch) . " items)...\n";
        
        foreach ($batch as $key => $encryptedValue) {
            try {
                $plainText = $this->currentService->decrypt($encryptedValue);
                $rotated[$key] = $newService->encrypt($plainText);
                echo "  ✓ Rotated {$key}\n";
            } catch (Exception $e) {
                $errors[$key] = $e->getMessage();
                echo "  ✗ Failed {$key}: " . $e->getMessage() . "\n";
            }
        }
        
        return [
            'batch' => $batchIndex,
            'rotated' => $rotated,
            'errors' => $errors,
            'timestamp' => now()->toISOString()
        ];
    }
    
    private function generateNewKey(): string
    {
        return base64_encode(random_bytes(32));
    }
}
```

## Emergency Key Rotation

### Immediate Response Protocol

```php
class EmergencyKeyRotation
{
    private LoggerInterface $logger;
    private NotificationService $notifications;
    
    public function emergencyRotate(string $compromisedKey, array $affectedEnvironments): array
    {
        $emergencyKey = $this->generateEmergencyKey();
        $rotationLog = [];
        
        $this->logger->critical('Emergency key rotation initiated', [
            'compromised_key_id' => substr(md5($compromisedKey), 0, 8),
            'affected_environments' => $affectedEnvironments,
            'emergency_key_id' => substr(md5($emergencyKey), 0, 8),
        ]);
        
        foreach ($affectedEnvironments as $environment) {
            try {
                $result = $this->rotateEnvironment($environment, $compromisedKey, $emergencyKey);
                $rotationLog[$environment] = $result;
                
                $this->notifications->sendUrgent([
                    'subject' => "Emergency Key Rotation Complete: {$environment}",
                    'message' => "Environment {$environment} has been secured with new encryption key.",
                ]);
                
            } catch (Exception $e) {
                $rotationLog[$environment] = ['status' => 'failed', 'error' => $e->getMessage()];
                
                $this->notifications->sendCritical([
                    'subject' => "Emergency Key Rotation FAILED: {$environment}",
                    'message' => "CRITICAL: Failed to rotate keys for {$environment}. Manual intervention required.",
                    'error' => $e->getMessage(),
                ]);
            }
        }
        
        return $rotationLog;
    }
    
    private function rotateEnvironment(string $environment, string $oldKey, string $newKey): array
    {
        $oldService = new ConfigryptService($oldKey);
        $newService = new ConfigryptService($newKey);
        
        $envFile = ".env.{$environment}";
        
        if (!file_exists($envFile)) {
            throw new RuntimeException("Environment file not found: {$envFile}");
        }
        
        // Create emergency backup
        $emergencyBackup = $envFile . '.emergency-backup.' . time();
        copy($envFile, $emergencyBackup);
        
        $content = file_get_contents($envFile);
        $lines = explode("\n", $content);
        $rotatedLines = [];
        $rotatedCount = 0;
        
        foreach ($lines as $line) {
            if (str_contains($line, '=') && str_contains($line, 'ENC:')) {
                [$key, $encryptedValue] = explode('=', $line, 2);
                
                try {
                    $plainText = $oldService->decrypt($encryptedValue);
                    $newEncryptedValue = $newService->encrypt($plainText);
                    $rotatedLines[] = "{$key}={$newEncryptedValue}";
                    $rotatedCount++;
                } catch (Exception $e) {
                    // In emergency, log but continue
                    $this->logger->error("Failed to rotate {$key} in {$environment}", [
                        'error' => $e->getMessage(),
                        'environment' => $environment,
                    ]);
                    $rotatedLines[] = $line;
                }
            } else {
                // Update CONFIGRYPT_KEY line
                if (str_starts_with($line, 'CONFIGRYPT_KEY=')) {
                    $rotatedLines[] = "CONFIGRYPT_KEY={$newKey}";
                } else {
                    $rotatedLines[] = $line;
                }
            }
        }
        
        // Write rotated content atomically
        file_put_contents($envFile, implode("\n", $rotatedLines));
        
        return [
            'status' => 'success',
            'rotated_values' => $rotatedCount,
            'backup_file' => $emergencyBackup,
            'duration' => microtime(true),
        ];
    }
    
    private function generateEmergencyKey(): string
    {
        // Use cryptographically secure random generation
        return base64_encode(random_bytes(32));
    }
}
```

### Emergency Response Checklist

```php
class EmergencyResponseChecklist
{
    public function executeEmergencyProtocol(): array
    {
        $steps = [
            'immediate_containment' => $this->immediateContainment(),
            'impact_assessment' => $this->assessImpact(),
            'key_rotation' => $this->performEmergencyRotation(),
            'system_validation' => $this->validateSystems(),
            'incident_documentation' => $this->documentIncident(),
            'team_notification' => $this->notifyTeam(),
        ];
        
        return $steps;
    }
    
    private function immediateContainment(): array
    {
        return [
            'revoke_api_access' => $this->revokeApiAccess(),
            'disable_compromised_services' => $this->disableCompromisedServices(),
            'isolate_affected_systems' => $this->isolateAffectedSystems(),
        ];
    }
    
    private function assessImpact(): array
    {
        return [
            'identify_affected_environments' => $this->identifyAffectedEnvironments(),
            'catalog_encrypted_data' => $this->catalogEncryptedData(),
            'estimate_exposure_window' => $this->estimateExposureWindow(),
        ];
    }
}
```

## Automated Key Rotation

### Scheduled Rotation Service

```php
class ScheduledKeyRotation
{
    private CacheInterface $cache;
    private LoggerInterface $logger;
    
    public function __construct(CacheInterface $cache, LoggerInterface $logger)
    {
        $this->cache = $cache;
        $this->logger = $logger;
    }
    
    public function scheduleRotation(string $environment, \DateTime $rotationTime): void
    {
        $job = new KeyRotationJob($environment, $rotationTime);
        
        dispatch($job)->delay($rotationTime);
        
        $this->cache->set("key_rotation_scheduled_{$environment}", [
            'scheduled_at' => now()->toISOString(),
            'rotation_time' => $rotationTime->format('c'),
            'status' => 'scheduled',
        ], 86400); // 24 hours
    }
    
    public function executeScheduledRotation(string $environment): array
    {
        try {
            $rotationId = uniqid('rotation_', true);
            
            $this->logger->info('Starting scheduled key rotation', [
                'environment' => $environment,
                'rotation_id' => $rotationId,
            ]);
            
            // Get current configuration
            $currentKey = $this->getCurrentKey($environment);
            $newKey = $this->generateNewKey();
            
            // Perform rotation
            $rotation = new BlueGreenKeyRotation($currentKey, $newKey);
            $result = $rotation->rotateWithZeroDowntime(
                $this->getEncryptedValues($environment)
            );
            
            // Update key storage
            $this->updateKeyStorage($environment, $newKey);
            
            // Schedule next rotation
            $nextRotation = $this->calculateNextRotation($environment);
            $this->scheduleRotation($environment, $nextRotation);
            
            $this->logger->info('Scheduled key rotation completed', [
                'environment' => $environment,
                'rotation_id' => $rotationId,
                'next_rotation' => $nextRotation->format('c'),
            ]);
            
            return [
                'status' => 'success',
                'rotation_id' => $rotationId,
                'environment' => $environment,
                'next_rotation' => $nextRotation,
                'details' => $result,
            ];
            
        } catch (Exception $e) {
            $this->logger->error('Scheduled key rotation failed', [
                'environment' => $environment,
                'error' => $e->getMessage(),
                'trace' => $e->getTraceAsString(),
            ]);
            
            // Schedule retry
            $retryTime = now()->addMinutes(30);
            $this->scheduleRotation($environment, $retryTime);
            
            throw $e;
        }
    }
    
    private function calculateNextRotation(string $environment): \DateTime
    {
        $rotationInterval = config("configrypt.rotation_intervals.{$environment}", 30); // days
        return now()->addDays($rotationInterval);
    }
}
```

### Laravel Queue Job for Rotation

```php
class KeyRotationJob implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    
    public $tries = 3;
    public $timeout = 300; // 5 minutes
    
    private string $environment;
    private \DateTime $scheduledTime;
    
    public function __construct(string $environment, \DateTime $scheduledTime)
    {
        $this->environment = $environment;
        $this->scheduledTime = $scheduledTime;
    }
    
    public function handle(ScheduledKeyRotation $rotationService): void
    {
        if (now()->lt($this->scheduledTime)) {
            // Too early, reschedule
            $this->release($this->scheduledTime->diffInSeconds(now()));
            return;
        }
        
        $rotationService->executeScheduledRotation($this->environment);
    }
    
    public function failed(Throwable $exception): void
    {
        Log::critical('Key rotation job failed', [
            'environment' => $this->environment,
            'scheduled_time' => $this->scheduledTime->format('c'),
            'error' => $exception->getMessage(),
        ]);
        
        // Send critical alert
        Notification::route('slack', config('notifications.critical_channel'))
            ->notify(new KeyRotationFailedNotification(
                $this->environment,
                $exception->getMessage()
            ));
    }
}
```

## Key Versioning and History

### Key Version Management

```php
class KeyVersionManager
{
    private array $keyHistory = [];
    private string $currentVersion;
    
    public function addKeyVersion(string $key, array $metadata = []): string
    {
        $version = $this->generateVersion();
        
        $this->keyHistory[$version] = [
            'key' => $key,
            'created_at' => now()->toISOString(),
            'metadata' => $metadata,
            'status' => 'active',
        ];
        
        $this->currentVersion = $version;
        return $version;
    }
    
    public function rotateToNewVersion(string $newKey, array $metadata = []): array
    {
        $oldVersion = $this->currentVersion;
        $newVersion = $this->addKeyVersion($newKey, $metadata);
        
        // Mark old version as deprecated
        if (isset($this->keyHistory[$oldVersion])) {
            $this->keyHistory[$oldVersion]['status'] = 'deprecated';
            $this->keyHistory[$oldVersion]['deprecated_at'] = now()->toISOString();
        }
        
        return [
            'old_version' => $oldVersion,
            'new_version' => $newVersion,
            'rotation_timestamp' => now()->toISOString(),
        ];
    }
    
    public function getKeyByVersion(string $version): ?string
    {
        return $this->keyHistory[$version]['key'] ?? null;
    }
    
    public function getCurrentKey(): string
    {
        return $this->keyHistory[$this->currentVersion]['key'];
    }
    
    public function getKeyHistory(): array
    {
        return $this->keyHistory;
    }
    
    public function cleanupOldVersions(int $retentionDays = 90): array
    {
        $cutoffDate = now()->subDays($retentionDays);
        $removed = [];
        
        foreach ($this->keyHistory as $version => $keyData) {
            if ($keyData['status'] === 'deprecated' && 
                isset($keyData['deprecated_at']) &&
                Carbon::parse($keyData['deprecated_at'])->lt($cutoffDate)) {
                
                $removed[] = $version;
                unset($this->keyHistory[$version]);
            }
        }
        
        return $removed;
    }
    
    private function generateVersion(): string
    {
        return 'v' . date('Y.m.d.His') . '.' . substr(uniqid(), -4);
    }
}
```

## Compliance and Auditing

### Rotation Audit Trail

```php
class KeyRotationAuditor
{
    private LoggerInterface $auditLogger;
    
    public function logRotationEvent(string $event, array $context = []): void
    {
        $auditEntry = [
            'event' => $event,
            'timestamp' => now()->toISOString(),
            'user' => auth()->user()?->email ?? 'system',
            'ip_address' => request()->ip(),
            'user_agent' => request()->userAgent(),
            'context' => $context,
            'audit_id' => uniqid('audit_', true),
        ];
        
        $this->auditLogger->info('Key rotation audit event', $auditEntry);
    }
    
    public function generateComplianceReport(string $environment, \DateTime $from, \DateTime $to): array
    {
        $events = $this->getRotationEvents($environment, $from, $to);
        
        return [
            'environment' => $environment,
            'reporting_period' => [
                'from' => $from->format('c'),
                'to' => $to->format('c'),
            ],
            'total_rotations' => count(array_filter($events, fn($e) => $e['event'] === 'rotation_completed')),
            'emergency_rotations' => count(array_filter($events, fn($e) => $e['event'] === 'emergency_rotation')),
            'failed_rotations' => count(array_filter($events, fn($e) => $e['event'] === 'rotation_failed')),
            'compliance_status' => $this->assessCompliance($events),
            'events' => $events,
        ];
    }
    
    private function assessCompliance(array $events): string
    {
        $rotationEvents = array_filter($events, fn($e) => $e['event'] === 'rotation_completed');
        
        if (empty($rotationEvents)) {
            return 'non_compliant';
        }
        
        $lastRotation = max(array_column($rotationEvents, 'timestamp'));
        $daysSinceLastRotation = now()->diffInDays(Carbon::parse($lastRotation));
        
        $maxDays = config('configrypt.compliance.max_days_between_rotations', 90);
        
        return $daysSinceLastRotation <= $maxDays ? 'compliant' : 'non_compliant';
    }
}
```

## Artisan Commands

### configrypt:rotate-keys

The package ships a `configrypt:rotate-keys` command that re-encrypts every encrypted value of an environment file with a new key:

```bash
# 1. Preview the values that will be rotated
php artisan configrypt:rotate-keys --new-key="$NEW_KEY" --dry-run

# 2. Rotate (a backup of the file is created first)
php artisan configrypt:rotate-keys --new-key="$NEW_KEY"

# Rotate another file with an explicit old key, without prompting
php artisan configrypt:rotate-keys \
    --file=.env.production \
    --old-key="$OLD_KEY" \
    --new-key="$NEW_KEY" \
    --force
```

| Option | Description |
|--------|-------------|
| `--old-key=` | Current key (defaults to the configured key) |
| `--new-key=` | New key (a random 32-character key is generated and printed when omitted) |
| `--file=` | Environment file to rotate (defaults to the application `.env`) |
| `--dry-run` | List the values that would be rotated without writing anything |
| `--no-backup` | Do not create a `.backup-YYYYmmddHHiiss` copy of the file |
| `--force` | Skip the confirmation prompt |

Behavior:

- All values are decrypted before anything is written. If one value cannot be decrypted with the old key, the command fails and the file is left untouched.
- A `CONFIGRYPT_KEY=` line in the file is updated to the new key. If there is none, update the key where the application reads it.
- Clear the configuration cache afterwards (`php artisan config:clear`) and delete the backup once the rotation is validated.

The same logic is available in PHP through `ConfigryptService::reEncrypt()`:

```php
$old = new ConfigryptService($oldKey);
$new = new ConfigryptService($newKey);

$rotated = $old->reEncrypt(env('DB_PASSWORD'), $new);
```

The classes shown in the other sections of this page (blue-green, rolling, emergency, scheduled rotation) are application-level patterns you can build around this command; they are not part of the package.

## Previous Keys (Zero-Downtime Rotation)

During a rotation, some instances may still read values encrypted with the old key while others already use the new key. To keep every instance working, list the old keys in `CONFIGRYPT_PREVIOUS_KEYS`:

```env
CONFIGRYPT_KEY=new-key-here
CONFIGRYPT_PREVIOUS_KEYS=old-key-here,even-older-key-here
```

- Decryption tries `CONFIGRYPT_KEY` first, then each previous key in the listed order.
- Encryption always uses `CONFIGRYPT_KEY`. Previous keys never encrypt anything.
- Separate the keys with commas. Spaces around a key and empty entries are ignored, and so is a key equal to the current key.
- When no key can decrypt a value, the error from the current key is thrown, or the helpers return the default value.
- Previous keys apply everywhere the package decrypts: `Configrypt::decrypt()`, `configrypt_env()` / `encrypted_env()`, `ConfigryptEnv`, `configrypt_value()` and `ConfigryptService::reEncrypt()`.

Recommended sequence:

1. Deploy the new key with the old key in `CONFIGRYPT_PREVIOUS_KEYS`. Instances can now read values encrypted with either key.
2. Run `php artisan configrypt:rotate-keys` to re-encrypt the values with the new key, and roll the new values out.
3. Once every value has been re-encrypted, remove the old key from `CONFIGRYPT_PREVIOUS_KEYS`.

If you publish the configuration, the `previous_keys` option also accepts an array:

```php
'previous_keys' => [
    env('CONFIGRYPT_OLD_KEY'),
],
```

In PHP, pass the previous keys as the fourth constructor argument:

```php
$service = new ConfigryptService($newKey, 'ENC:', 'AES-256-CBC', [$oldKey]);

$service->decrypt($valueEncryptedWithOldKey); // works
$service->getPreviousKeys();                  // [$oldKey]
```

> Keep the list short and remove old keys once the rotation is complete: a compromised key stays usable for decryption as long as it is listed.

## Best Practices

### 1. Test Rotation Process

```php
// Always test rotation in non-production first
public function testRotationProcess(): void
{
    $testEnvironment = 'testing';
    $rotation = new BlueGreenKeyRotation($currentKey, $newKey);
    
    // Test with sample data
    $testData = ['TEST_SECRET' => $this->service->encrypt('test-value')];
    $result = $rotation->rotateWithZeroDowntime($testData);
    
    if ($result['finalize']['status'] !== 'completed') {
        throw new RuntimeException('Rotation test failed');
    }
}
```

### 2. Monitor During Rotation

```php
// Monitor application health during rotation
public function monitorDuringRotation(callable $rotationProcess): array
{
    $healthCheck = new HealthMonitor();
    
    $healthCheck->startMonitoring();
    
    try {
        $result = $rotationProcess();
        
        if (!$healthCheck->isHealthy()) {
            throw new RuntimeException('Health check failed during rotation');
        }
        
        return $result;
    } finally {
        $healthCheck->stopMonitoring();
    }
}
```

### 3. Always Have Rollback Plan

```php
public function rotateWithRollback(string $newKey): array
{
    $originalKey = config('configrypt.key');
    $backupFile = $this->createConfigBackup();
    
    try {
        $result = $this->performRotation($newKey);
        
        // Validate rotation success
        if (!$this->validateRotation($result)) {
            throw new RuntimeException('Rotation validation failed');
        }
        
        return $result;
    } catch (Exception $e) {
        // Rollback on failure
        $this->rollbackFromBackup($backupFile);
        config(['configrypt.key' => $originalKey]);
        
        throw new RuntimeException('Rotation failed, rolled back: ' . $e->getMessage());
    }
}
```

## Next Steps

- [🔄 Multi-Environment Setup](Multi-Environment-Setup) - Environment-specific key management
- [📦 Batch Operations](Batch-Operations) - Bulk key rotation operations
- [🚨 Troubleshooting](Troubleshooting) - Debug rotation issues

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
