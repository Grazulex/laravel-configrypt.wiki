# 🛠️ Artisan Commands

Laravel Configrypt provides powerful Artisan commands for encrypting and decrypting values from the command line.

## Available Commands

- [`configrypt:encrypt`](#configryptencrypt) - Encrypt values for use in .env files
- [`configrypt:decrypt`](#configryptdecrypt) - Decrypt encrypted values

## configrypt:encrypt

Encrypt values that can be used in your `.env` file.

### Syntax

```bash
php artisan configrypt:encrypt {value} {--key=} {--cipher=} {--prefix=}
```

### Parameters

- `value` (required) - The plain text value to encrypt
- `--key` (optional) - Use a specific encryption key
- `--cipher` (optional) - Use a specific cipher method
- `--prefix` (optional) - Use a specific prefix

### Basic Usage

#### Single Value Encryption

```bash
php artisan configrypt:encrypt "my-secret-password"
```

Output:
```
Encrypted value:
ENC:gk9AvRZgx6Jyds7K2uFctw==

You can now use this encrypted value in your .env file:
SOME_SECRET=ENC:gk9AvRZgx6Jyds7K2uFctw==
```

#### Multiple Values at Once

```bash
php artisan configrypt:encrypt "secret1" "secret2" "secret3"
```

Output:
```
Encrypted values:

secret1:
ENC:abc123def456...

secret2:
ENC:def456ghi789...

secret3:
ENC:ghi789jkl012...
```

### Common Use Cases

#### Database Credentials

```bash
# Database password
php artisan configrypt:encrypt "super-secret-db-password"
# Output: ENC:encrypted-db-password-hash

# Database host (if sensitive)
php artisan configrypt:encrypt "mysql.internal.company.com"
# Output: ENC:encrypted-host-hash
```

#### API Keys and Secrets

```bash
# Stripe API key
php artisan configrypt:encrypt "sk_live_1234567890abcdef"

# OAuth client secret
php artisan configrypt:encrypt "oauth2-client-secret-value"

# JWT secret
php artisan configrypt:encrypt "your-jwt-secret-key-here"

# Third-party API keys
php artisan configrypt:encrypt "mailgun-api-key"
php artisan configrypt:encrypt "twilio-auth-token"
```

#### Special Characters and Complex Values

```bash
# Values with spaces (use quotes)
php artisan configrypt:encrypt "password with spaces"

# Values with special characters
php artisan configrypt:encrypt "p@ssw0rd!#$%^&*()"

# JSON strings
php artisan configrypt:encrypt '{"api_key":"12345","secret":"abcdef"}'

# URLs with parameters
php artisan configrypt:encrypt "https://api.example.com/v1?key=secret&token=abc123"
```

#### Private Keys and Certificates

```bash
# Private keys (use heredoc or file input)
php artisan configrypt:encrypt "-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC...
-----END PRIVATE KEY-----"

# SSL certificates
php artisan configrypt:encrypt "-----BEGIN CERTIFICATE-----
MIIDXTCCAkWgAwIBAgIJAKoK/OvD..."
```

### Advanced Options

#### Custom Encryption Key

```bash
# Use a specific key (overrides config)
php artisan configrypt:encrypt "secret" --key="custom-32-character-key-here---"
```

#### Custom Cipher

```bash
# Use AES-128-CBC instead of default AES-256-CBC
php artisan configrypt:encrypt "secret" --cipher="AES-128-CBC"
```

#### Custom Prefix

```bash
# Use custom prefix instead of ENC:
php artisan configrypt:encrypt "secret" --prefix="SECURE:"
# Output: SECURE:encrypted-value
```

#### Combined Options

```bash
php artisan configrypt:encrypt "secret" \
  --key="my-custom-key-32-characters---" \
  --cipher="AES-256-CBC" \
  --prefix="CUSTOM:"
```

### Batch Operations

#### Encrypt Multiple Secrets

```bash
# Create a script for batch encryption
cat << 'EOF' > encrypt-secrets.sh
#!/bin/bash

secrets=(
  "database-password"
  "stripe-secret-key"
  "mailgun-api-key"
  "jwt-secret"
)

for secret in "${secrets[@]}"; do
  echo "Encrypting: $secret"
  php artisan configrypt:encrypt "$secret"
  echo "---"
done
EOF

chmod +x encrypt-secrets.sh
./encrypt-secrets.sh
```

#### Environment-Specific Encryption

```bash
# Production environment
CONFIGRYPT_KEY="prod-key-32-characters-here--" \
php artisan configrypt:encrypt "production-secret"

# Staging environment
CONFIGRYPT_KEY="staging-key-32-characters----" \
php artisan configrypt:encrypt "staging-secret"
```

## configrypt:decrypt

Decrypt encrypted values to see the original plain text.

### Syntax

```bash
php artisan configrypt:decrypt {value} {--key=} {--cipher=}
```

### Parameters

- `value` (required) - The encrypted value to decrypt
- `--key` (optional) - Use a specific decryption key
- `--cipher` (optional) - Use a specific cipher method

### Basic Usage

#### Single Value Decryption

```bash
php artisan configrypt:decrypt "ENC:gk9AvRZgx6Jyds7K2uFctw=="
```

Output:
```
Decrypted value:
my-secret-password
```

#### Multiple Values

```bash
php artisan configrypt:decrypt "ENC:value1" "ENC:value2" "ENC:value3"
```

#### Prefix Optional

```bash
# These are equivalent
php artisan configrypt:decrypt "ENC:gk9AvRZgx6Jyds7K2uFctw=="
php artisan configrypt:decrypt "gk9AvRZgx6Jyds7K2uFctw=="
```

### Verification and Debugging

#### Verify .env Values

```bash
# Test if your encrypted values work
DB_PASSWORD_ENCRYPTED="ENC:your-encrypted-password"
php artisan configrypt:decrypt "$DB_PASSWORD_ENCRYPTED"
```

#### Debug Decryption Issues

```bash
# Check if value decrypts correctly
php artisan configrypt:decrypt "ENC:problematic-value"

# Use specific key if different
php artisan configrypt:decrypt "ENC:value" --key="different-key-32-chars------"
```

#### Environment Testing

```bash
# Test production encrypted values in staging
CONFIGRYPT_KEY="$PRODUCTION_KEY" \
php artisan configrypt:decrypt "ENC:production-encrypted-value"
```

### Advanced Usage

#### Custom Keys

```bash
# Decrypt with specific key
php artisan configrypt:decrypt "ENC:encrypted-value" \
  --key="specific-decryption-key-32-chars"
```

#### Different Ciphers

```bash
# If encrypted with different cipher
php artisan configrypt:decrypt "ENC:encrypted-value" \
  --cipher="AES-128-CBC"
```

#### Batch Decryption

```bash
# Decrypt multiple values from .env
grep "^.*=ENC:" .env | while IFS='=' read -r key value; do
  echo "$key:"
  php artisan configrypt:decrypt "$value"
  echo "---"
done
```

## Error Handling

### Common Errors and Solutions

#### Empty Value Error

```bash
php artisan configrypt:encrypt ""
```
**Error:** Value cannot be empty  
**Solution:** Provide a non-empty value to encrypt

#### Missing Encryption Key

```bash
# If CONFIGRYPT_KEY and APP_KEY are not set
php artisan configrypt:encrypt "test"
```
**Error:** Encryption key cannot be empty  
**Solution:** Set `CONFIGRYPT_KEY` or `APP_KEY` in your `.env` file

#### Invalid Encrypted Value

```bash
php artisan configrypt:decrypt "invalid-encrypted-value"
```
**Error:** The payload is invalid  
**Solution:** Ensure the encrypted value is valid and was encrypted with the same key/cipher

#### Wrong Decryption Key

```bash
php artisan configrypt:decrypt "ENC:value-encrypted-with-different-key"
```
**Error:** The MAC is invalid  
**Solution:** Use the correct encryption key that was used to encrypt the value

### Debugging Commands

#### Verify Configuration

```bash
# Check current configuration
php artisan tinker
>>> config('configrypt')
```

#### Test Encryption/Decryption Flow

```bash
# Test full flow
ORIGINAL="test-secret"
ENCRYPTED=$(php artisan configrypt:encrypt "$ORIGINAL" | grep "ENC:" | head -1)
DECRYPTED=$(php artisan configrypt:decrypt "$ENCRYPTED")

echo "Original: $ORIGINAL"
echo "Encrypted: $ENCRYPTED"
echo "Decrypted: $DECRYPTED"

# Should match
[ "$ORIGINAL" = "$DECRYPTED" ] && echo "✅ Success" || echo "❌ Failed"
```

## Integration Examples

### CI/CD Pipeline Usage

#### GitHub Actions

```yaml
name: Deploy with Encrypted Secrets

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          
      - name: Install dependencies
        run: composer install
        
      - name: Encrypt production secrets
        env:
          CONFIGRYPT_KEY: ${{ secrets.CONFIGRYPT_KEY }}
        run: |
          php artisan configrypt:encrypt "${{ secrets.DB_PASSWORD }}" > encrypted_db_password.txt
          php artisan configrypt:encrypt "${{ secrets.API_KEY }}" > encrypted_api_key.txt
```

#### Docker Build

```dockerfile
# Dockerfile
FROM php:8.3-fpm

# Copy application
COPY . /var/www

# Encrypt secrets during build
ARG CONFIGRYPT_KEY
ENV CONFIGRYPT_KEY=${CONFIGRYPT_KEY}

RUN php artisan configrypt:encrypt "${DB_PASSWORD}" > /tmp/encrypted_db_password
```

### Shell Scripts

#### Environment Setup Script

```bash
#!/bin/bash
# setup-env.sh

echo "Setting up encrypted environment variables..."

# Read secrets from secure storage
DB_PASSWORD=$(vault kv get -field=password secret/db)
API_KEY=$(vault kv get -field=api_key secret/stripe)

# Encrypt them
ENCRYPTED_DB_PASSWORD=$(php artisan configrypt:encrypt "$DB_PASSWORD")
ENCRYPTED_API_KEY=$(php artisan configrypt:encrypt "$API_KEY")

# Update .env file
sed -i "s/^DB_PASSWORD=.*/DB_PASSWORD=$ENCRYPTED_DB_PASSWORD/" .env
sed -i "s/^STRIPE_SECRET=.*/STRIPE_SECRET=$ENCRYPTED_API_KEY/" .env

echo "Environment variables encrypted and updated!"
```

## Best Practices

### 1. Always Use Quotes

```bash
# Good - prevents shell interpretation
php artisan configrypt:encrypt "secret with spaces"

# Avoid - may cause issues
php artisan configrypt:encrypt secret with spaces
```

### 2. Store Encrypted Values Safely

```bash
# Good - store in .env file
php artisan configrypt:encrypt "secret" >> .env.encrypted

# Avoid - printing to console in production
php artisan configrypt:encrypt "secret"
```

### 3. Use Environment-Specific Keys

```bash
# Production
CONFIGRYPT_KEY="$PROD_KEY" php artisan configrypt:encrypt "prod-secret"

# Staging
CONFIGRYPT_KEY="$STAGING_KEY" php artisan configrypt:encrypt "staging-secret"
```

### 4. Document Your Encrypted Variables

```bash
# Create documentation while encrypting
echo "# Database password" >> .env.example
echo "DB_PASSWORD=ENC:$(php artisan configrypt:encrypt 'your-db-password' | grep ENC:)" >> .env.example
```

## Next Steps

- [💡 Basic Usage](Basic-Usage) - Learn how to use encrypted values
- [🔒 Security Guide](Security) - Security best practices
- [🎓 Examples Collection](Examples) - Practical examples

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
