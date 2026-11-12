# 🔄 Multi-Environment Setup

Complete guide to managing Laravel Configrypt across multiple environments with different encryption keys and configurations.

## Overview

Multi-environment setups require careful management of encryption keys and encrypted values. Laravel Configrypt supports environment-specific configurations, allowing you to use different encryption keys and values for development, staging, and production environments.

## Environment Strategy

### Key Principles

1. **Unique keys per environment** - Never share encryption keys between environments
2. **Environment-specific values** - Different secrets for different environments
3. **Consistent configuration** - Same configuration structure across environments
4. **Secure key distribution** - Safe deployment of keys to each environment

## Environment Configuration

### Development Environment

```env
# .env.local / .env.development
APP_ENV=local
APP_DEBUG=true

# Development Configrypt settings
CONFIGRYPT_KEY=dev-key-32-characters-long-----
CONFIGRYPT_AUTO_DECRYPT=true
CONFIGRYPT_PREFIX=ENC:
CONFIGRYPT_CIPHER=AES-256-CBC

# Development database (encrypted)
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=laravel_dev
DB_USERNAME=root
DB_PASSWORD=ENC:dev-encrypted-db-password

# Development API keys (test keys, still encrypted for practice)
STRIPE_SECRET=ENC:dev-encrypted-stripe-test-key
MAILGUN_SECRET=ENC:dev-encrypted-mailgun-test-key
JWT_SECRET=ENC:dev-encrypted-jwt-secret
```

### Staging Environment

```env
# .env.staging
APP_ENV=staging
APP_DEBUG=false

# Staging Configrypt settings
CONFIGRYPT_KEY=staging-key-32-characters-long-
CONFIGRYPT_AUTO_DECRYPT=true
CONFIGRYPT_PREFIX=ENC:
CONFIGRYPT_CIPHER=AES-256-CBC

# Staging database (encrypted)
DB_CONNECTION=mysql
DB_HOST=ENC:staging-encrypted-db-host
DB_PORT=3306
DB_DATABASE=laravel_staging
DB_USERNAME=staging_user
DB_PASSWORD=ENC:staging-encrypted-db-password

# Staging API keys (test keys but production-like)
STRIPE_SECRET=ENC:staging-encrypted-stripe-test-key
MAILGUN_SECRET=ENC:staging-encrypted-mailgun-test-key
JWT_SECRET=ENC:staging-encrypted-jwt-secret

# Additional staging services
REDIS_HOST=ENC:staging-encrypted-redis-host
REDIS_PASSWORD=ENC:staging-encrypted-redis-password
```

### Production Environment

```env
# .env.production
APP_ENV=production
APP_DEBUG=false

# Production Configrypt settings
CONFIGRYPT_KEY=prod-key-32-characters-long----
CONFIGRYPT_AUTO_DECRYPT=true
CONFIGRYPT_PREFIX=ENC:
CONFIGRYPT_CIPHER=AES-256-CBC

# Production database (encrypted)
DB_CONNECTION=mysql
DB_HOST=ENC:prod-encrypted-db-host
DB_PORT=3306
DB_DATABASE=laravel_production
DB_USERNAME=prod_user
DB_PASSWORD=ENC:prod-encrypted-db-password

# Production API keys (live keys, highly sensitive)
STRIPE_SECRET=ENC:prod-encrypted-stripe-live-key
MAILGUN_SECRET=ENC:prod-encrypted-mailgun-live-key
JWT_SECRET=ENC:prod-encrypted-jwt-secret

# Production infrastructure
REDIS_HOST=ENC:prod-encrypted-redis-host
REDIS_PASSWORD=ENC:prod-encrypted-redis-password
AWS_SECRET_ACCESS_KEY=ENC:prod-encrypted-aws-secret
```

### Testing Environment

```env
# .env.testing
APP_ENV=testing
APP_DEBUG=true

# Testing Configrypt settings
CONFIGRYPT_KEY=test-key-32-characters-long----
CONFIGRYPT_AUTO_DECRYPT=true
CONFIGRYPT_PREFIX=ENC:
CONFIGRYPT_CIPHER=AES-256-CBC

# Testing database (in-memory or separate test DB)
DB_CONNECTION=sqlite
DB_DATABASE=:memory:

# Testing API keys (mock values, encrypted for consistency)
STRIPE_SECRET=ENC:test-encrypted-stripe-mock-key
MAILGUN_SECRET=ENC:test-encrypted-mailgun-mock-key
JWT_SECRET=ENC:test-encrypted-jwt-secret
```

## Key Management Per Environment

### Generating Environment-Specific Keys

```bash
#!/bin/bash
# generate-env-keys.sh

environments=("development" "staging" "production" "testing")

echo "Generating environment-specific encryption keys..."

for env in "${environments[@]}"; do
    key=$(openssl rand -base64 32)
    echo "Environment: $env"
    echo "CONFIGRYPT_KEY=$key"
    echo "---"
done
```

### Secure Key Distribution

#### Using Environment Variables (Recommended)

```bash
# Set keys via infrastructure/deployment system
export CONFIGRYPT_KEY="$PRODUCTION_CONFIGRYPT_KEY"

# Or via CI/CD
export CONFIGRYPT_KEY="${{ secrets.PROD_CONFIGRYPT_KEY }}"
```

#### Using Secret Management Systems

```bash
# AWS Secrets Manager
aws secretsmanager get-secret-value \
  --secret-id "prod/configrypt/key" \
  --query SecretString --output text

# HashiCorp Vault
vault kv get -field=key secret/prod/configrypt

# Azure Key Vault
az keyvault secret show \
  --name configrypt-key \
  --vault-name prod-vault \
  --query value --output tsv
```

## Environment-Specific Encryption

### Setting Up Secrets Per Environment

#### Step 1: Generate Keys for Each Environment

```bash
# Development
DEV_KEY=$(openssl rand -base64 32)
echo "Development key: $DEV_KEY"

# Staging
STAGING_KEY=$(openssl rand -base64 32)
echo "Staging key: $STAGING_KEY"

# Production
PROD_KEY=$(openssl rand -base64 32)
echo "Production key: $PROD_KEY"
```

#### Step 2: Encrypt Secrets with Environment Keys

```bash
# Development environment
CONFIGRYPT_KEY="$DEV_KEY" php artisan configrypt:encrypt "dev-db-password"
CONFIGRYPT_KEY="$DEV_KEY" php artisan configrypt:encrypt "dev-stripe-test-key"

# Staging environment
CONFIGRYPT_KEY="$STAGING_KEY" php artisan configrypt:encrypt "staging-db-password"
CONFIGRYPT_KEY="$STAGING_KEY" php artisan configrypt:encrypt "staging-stripe-test-key"

# Production environment
CONFIGRYPT_KEY="$PROD_KEY" php artisan configrypt:encrypt "prod-db-password"
CONFIGRYPT_KEY="$PROD_KEY" php artisan configrypt:encrypt "prod-stripe-live-key"
```

#### Step 3: Create Environment Files

Create separate `.env` files for each environment with their respective encrypted values.

### Automated Environment Setup

```php
class EnvironmentSetupService
{
    private array $environments = ['development', 'staging', 'production'];
    
    public function setupAllEnvironments(array $secrets): void
    {
        foreach ($this->environments as $environment) {
            $this->setupEnvironment($environment, $secrets);
        }
    }
    
    private function setupEnvironment(string $environment, array $secrets): void
    {
        $key = $this->getEnvironmentKey($environment);
        $service = new ConfigryptService($key);
        
        $envContent = "# Environment: {$environment}\n";
        $envContent .= "APP_ENV={$environment}\n";
        $envContent .= "CONFIGRYPT_KEY={$key}\n";
        $envContent .= "CONFIGRYPT_AUTO_DECRYPT=true\n\n";
        
        foreach ($secrets as $secretKey => $secretValue) {
            $environmentValue = $secretValue[$environment] ?? $secretValue['default'];
            $encrypted = $service->encrypt($environmentValue);
            $envContent .= "{$secretKey}={$encrypted}\n";
        }
        
        file_put_contents(".env.{$environment}", $envContent);
    }
    
    private function getEnvironmentKey(string $environment): string
    {
        // In real implementation, get from secure storage
        return match($environment) {
            'development' => 'dev-key-32-characters-long-----',
            'staging' => 'staging-key-32-characters-long-',
            'production' => 'prod-key-32-characters-long----',
            default => throw new InvalidArgumentException("Unknown environment: {$environment}")
        };
    }
}
```

## Deployment Strategies

### CI/CD Pipeline Setup

#### GitHub Actions

```yaml
name: Multi-Environment Deploy

on:
  push:
    branches: [main, staging, develop]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        environment: [development, staging, production]
        include:
          - environment: development
            branch: develop
            configrypt_key: ${{ secrets.DEV_CONFIGRYPT_KEY }}
          - environment: staging
            branch: staging
            configrypt_key: ${{ secrets.STAGING_CONFIGRYPT_KEY }}
          - environment: production
            branch: main
            configrypt_key: ${{ secrets.PROD_CONFIGRYPT_KEY }}
    
    environment: ${{ matrix.environment }}
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          
      - name: Install dependencies
        run: composer install --no-dev --optimize-autoloader
        
      - name: Setup environment
        env:
          CONFIGRYPT_KEY: ${{ matrix.configrypt_key }}
        run: |
          cp .env.${{ matrix.environment }} .env
          php artisan config:cache
          
      - name: Test encrypted values
        env:
          CONFIGRYPT_KEY: ${{ matrix.configrypt_key }}
        run: |
          php artisan tinker --execute="
            echo 'Testing decryption: ';
            echo configrypt_env('DB_PASSWORD') ? 'OK' : 'FAILED';
          "
          
      - name: Deploy to ${{ matrix.environment }}
        run: |
          # Your deployment script here
          ./deploy.sh ${{ matrix.environment }}
```

#### GitLab CI

```yaml
stages:
  - test
  - deploy

variables:
  COMPOSER_CACHE_DIR: "$CI_PROJECT_DIR/.composer-cache"

.deploy_template: &deploy_template
  stage: deploy
  script:
    - composer install --no-dev --optimize-autoloader
    - cp .env.$ENVIRONMENT .env
    - php artisan config:cache
    - ./deploy.sh $ENVIRONMENT
  cache:
    paths:
      - .composer-cache/

deploy_development:
  <<: *deploy_template
  variables:
    ENVIRONMENT: development
    CONFIGRYPT_KEY: $DEV_CONFIGRYPT_KEY
  only:
    - develop

deploy_staging:
  <<: *deploy_template
  variables:
    ENVIRONMENT: staging
    CONFIGRYPT_KEY: $STAGING_CONFIGRYPT_KEY
  only:
    - staging

deploy_production:
  <<: *deploy_template
  variables:
    ENVIRONMENT: production
    CONFIGRYPT_KEY: $PROD_CONFIGRYPT_KEY
  only:
    - main
```

### Docker Multi-Environment

```dockerfile
# Dockerfile
FROM php:8.3-fpm as base

COPY . /var/www
WORKDIR /var/www

RUN composer install --no-dev --optimize-autoloader

# Development stage
FROM base as development
ENV APP_ENV=development
ENV CONFIGRYPT_AUTO_DECRYPT=true
COPY .env.development .env

# Staging stage
FROM base as staging
ENV APP_ENV=staging
ENV CONFIGRYPT_AUTO_DECRYPT=true
COPY .env.staging .env

# Production stage
FROM base as production
ENV APP_ENV=production
ENV CONFIGRYPT_AUTO_DECRYPT=true
COPY .env.production .env

# Key provided at runtime via environment variable
ENV CONFIGRYPT_KEY=""
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  app-dev:
    build:
      context: .
      target: development
    environment:
      - CONFIGRYPT_KEY=${DEV_CONFIGRYPT_KEY}
    ports:
      - "8000:8000"
      
  app-staging:
    build:
      context: .
      target: staging
    environment:
      - CONFIGRYPT_KEY=${STAGING_CONFIGRYPT_KEY}
    ports:
      - "8001:8000"
      
  app-prod:
    build:
      context: .
      target: production
    environment:
      - CONFIGRYPT_KEY=${PROD_CONFIGRYPT_KEY}
    ports:
      - "8002:8000"
```

## Environment Migration

### Migrating Between Environments

```php
class EnvironmentMigrationService
{
    public function migrateSecrets(string $fromEnv, string $toEnv): array
    {
        $fromKey = $this->getEnvironmentKey($fromEnv);
        $toKey = $this->getEnvironmentKey($toEnv);
        
        $fromService = new ConfigryptService($fromKey);
        $toService = new ConfigryptService($toKey);
        
        $migrated = [];
        $envFile = ".env.{$fromEnv}";
        
        if (!file_exists($envFile)) {
            throw new FileNotFoundException("Environment file not found: {$envFile}");
        }
        
        $lines = file($envFile, FILE_IGNORE_NEW_LINES);
        
        foreach ($lines as $line) {
            if (str_contains($line, 'ENC:')) {
                [$key, $encryptedValue] = explode('=', $line, 2);
                
                try {
                    // Decrypt with source environment key
                    $decrypted = $fromService->decrypt($encryptedValue);
                    
                    // Re-encrypt with target environment key
                    $reEncrypted = $toService->encrypt($decrypted);
                    
                    $migrated[$key] = $reEncrypted;
                } catch (Exception $e) {
                    throw new MigrationException("Failed to migrate {$key}: " . $e->getMessage());
                }
            }
        }
        
        return $migrated;
    }
}
```

### Key Rotation Across Environments

```bash
#!/bin/bash
# rotate-environment-keys.sh

environments=("development" "staging" "production")

for env in "${environments[@]}"; do
    echo "Rotating keys for $env environment..."
    
    # Generate new key
    new_key=$(openssl rand -hex 16)
    
    # Get old key from secure storage
    old_key=$(vault kv get -field=key "secret/$env/configrypt")
    
    # Re-encrypt all values of the environment file with the new key
    php artisan configrypt:rotate-keys \
        --file=".env.$env" \
        --old-key="$old_key" \
        --new-key="$new_key" \
        --force
    
    # Update key in secure storage
    vault kv put "secret/$env/configrypt" key="$new_key"
    
    echo "✅ $env environment key rotated successfully"
done
```

## Testing Multi-Environment Setup

### Environment-Specific Tests

```php
class MultiEnvironmentTest extends TestCase
{
    /** @test */
    public function test_development_environment_configuration()
    {
        $this->setupEnvironment('development');
        
        $this->assertEquals('development', app()->environment());
        $this->assertTrue(config('configrypt.auto_decrypt'));
        $this->assertNotEmpty(configrypt_env('DB_PASSWORD'));
    }
    
    /** @test */
    public function test_production_environment_configuration()
    {
        $this->setupEnvironment('production');
        
        $this->assertEquals('production', app()->environment());
        $this->assertTrue(config('configrypt.auto_decrypt'));
        $this->assertNotEmpty(configrypt_env('STRIPE_SECRET'));
    }
    
    /** @test */
    public function test_secrets_differ_between_environments()
    {
        $devKey = 'dev-key-32-characters-long-----';
        $prodKey = 'prod-key-32-characters-long----';
        
        $devService = new ConfigryptService($devKey);
        $prodService = new ConfigryptService($prodKey);
        
        $secret = 'shared-secret-value';
        
        $devEncrypted = $devService->encrypt($secret);
        $prodEncrypted = $prodService->encrypt($secret);
        
        // Different keys produce different encrypted values
        $this->assertNotEquals($devEncrypted, $prodEncrypted);
        
        // But both decrypt to the same value
        $this->assertEquals($secret, $devService->decrypt($devEncrypted));
        $this->assertEquals($secret, $prodService->decrypt($prodEncrypted));
    }
    
    private function setupEnvironment(string $environment): void
    {
        config(['app.env' => $environment]);
        
        $key = match($environment) {
            'development' => 'dev-key-32-characters-long-----',
            'staging' => 'staging-key-32-characters-long-',
            'production' => 'prod-key-32-characters-long----',
        };
        
        config(['configrypt.key' => $key]);
    }
}
```

## Best Practices

### 1. Environment Isolation

```env
# ✅ Good - complete isolation
# .env.production
CONFIGRYPT_KEY=unique-prod-key-here
DB_PASSWORD=ENC:prod-encrypted-password

# .env.staging  
CONFIGRYPT_KEY=unique-staging-key-here
DB_PASSWORD=ENC:staging-encrypted-password
```

### 2. Consistent Structure

```env
# Same variable names across all environments
DB_PASSWORD=ENC:environment-specific-encrypted-value
STRIPE_SECRET=ENC:environment-specific-encrypted-value
JWT_SECRET=ENC:environment-specific-encrypted-value
```

### 3. Secure Key Storage

```bash
# Use environment-specific secret storage
vault kv put secret/prod/configrypt key="$PROD_KEY"
vault kv put secret/staging/configrypt key="$STAGING_KEY"
vault kv put secret/dev/configrypt key="$DEV_KEY"
```

### 4. Automated Deployment

```yaml
# Environment-specific deployment pipelines
- name: Deploy to staging
  if: github.ref == 'refs/heads/staging'
  env:
    CONFIGRYPT_KEY: ${{ secrets.STAGING_CONFIGRYPT_KEY }}
```

## Next Steps

- [🔐 Key Rotation](Key-Rotation) - Advanced key management strategies
- [📦 Batch Operations](Batch-Operations) - Bulk environment operations
- [🚨 Troubleshooting](Troubleshooting) - Environment-specific issues

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
