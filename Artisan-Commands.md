# 🛠️ Artisan Commands

Laravel Configrypt provides powerful Artisan commands for encrypting and decrypting values from the command line.

## Available Commands

- [`configrypt:encrypt`](#configryptencrypt) - Encrypt values for use in .env files
- [`configrypt:decrypt`](#configryptdecrypt) - Decrypt encrypted values
- [`configrypt:set`](#configryptset) - Encrypt a value and write it directly into a `.env` file
- [`configrypt:rotate-keys`](#configryptrotate-keys) - Re-encrypt the values of a `.env` file with a new key
- [`configrypt:check`](#configryptcheck) - Detect sensitive values left in plain text in a `.env` file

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

## configrypt:set

Encrypt a value and write it directly into an environment file, so it does not have to be copied by hand.

### Syntax

```bash
php artisan configrypt:set {key} {value?} {--file=} {--dry-run} {--force}
```

### Parameters

- `key` (required) - The name of the environment variable (letters, digits, underscores and dots, not starting with a digit)
- `value` (optional) - The plain text value to encrypt. When omitted, it is asked with hidden input, which keeps it out of the shell history
- `--file` (optional) - The environment file to update. Defaults to the application `.env` file
- `--dry-run` (optional) - Show the line that would be written without writing anything
- `--force` (optional) - Overwrite an existing variable without asking for confirmation (required with `--no-interaction` when the variable exists)

The value is encrypted with the configured key, prefix and cipher, like `configrypt:encrypt`.

### How It Works

1. The file must already exist; it is never created.
2. If the variable is not defined yet, `KEY=ENC:...` is appended at the end of the file.
3. If the variable is already defined, the command asks for confirmation (unless `--force` is given) and replaces its value. Every assignment of the variable is updated. `export KEY=...`, quoted values (including multi-line quoted values, replaced as a whole) and inline `# comments` are supported; the rest of the file is kept as is, including CRLF line endings.
4. The file is written atomically: the new content is written to a temporary file in the same directory, which then replaces the environment file in a single rename. A crash can never leave a half-written `.env`. The permissions of the file are kept and, if the path is a symbolic link, the file it points to is updated.
5. `APP_KEY`, `CONFIGRYPT_KEY` and `CONFIGRYPT_PREVIOUS_KEYS` are refused: they hold the keys themselves and must stay in plain text.

### Basic Usage

```bash
# Value asked with hidden input
php artisan configrypt:set DB_PASSWORD

# Value given as argument
php artisan configrypt:set STRIPE_SECRET "sk_live_1234567890abcdef"
```

**Output:**
```
STRIPE_SECRET added to /var/www/.env.
Clear the configuration cache (php artisan config:clear) if it is cached.
```

### Preview With --dry-run

```bash
php artisan configrypt:set DB_PASSWORD "new-password" --dry-run
```

**Output:**
```
DB_PASSWORD would be updated in /var/www/.env:
DB_PASSWORD=ENC:eyJpdiI6...
Dry run: no changes were made.
```

### Updating Another Environment File

```bash
php artisan configrypt:set DB_PASSWORD "$DB_PASSWORD" --file=.env.production --force
```

## configrypt:rotate-keys

Re-encrypt every encrypted value (`NAME=ENC:...`) of an environment file with a new key.

### Syntax

```bash
php artisan configrypt:rotate-keys {--old-key=} {--new-key=} {--file=} {--dry-run} {--no-backup} {--force}
```

### Parameters

- `--old-key` (optional) - The current key. Defaults to the configured key (`CONFIGRYPT_KEY`, falling back to `APP_KEY`)
- `--new-key` (optional) - The new key. When omitted, a random 32-character key is generated and printed
- `--file` (optional) - The environment file to rotate. Defaults to the application `.env` file
- `--dry-run` (optional) - List the values that would be rotated without writing anything
- `--no-backup` (optional) - Do not create a backup copy of the file
- `--force` (optional) - Skip the confirmation prompt (required with `--no-interaction`)

The configured prefix (`CONFIGRYPT_PREFIX`) and cipher (`CONFIGRYPT_CIPHER`) are used for both keys. `CONFIGRYPT_PREVIOUS_KEYS` is not used by this command: values are decrypted with the old key only.

To keep instances that have not been updated yet working during the rotation, add the old key to `CONFIGRYPT_PREVIOUS_KEYS` where the new key is deployed. See [Key Rotation](Key-Rotation#previous-keys-zero-downtime-rotation).

### How It Works

1. Every line holding an encrypted value is decrypted with the old key and encrypted again with the new key. `export NAME=...`, quoted values and inline `# comments` are supported; the rest of the file is kept as is.
2. If **any** value cannot be decrypted with the old key, the command stops and the file is left untouched.
3. A backup is written next to the file (`.env.backup-YYYYmmddHHiiss`) unless `--no-backup` is given.
4. If the file contains a `CONFIGRYPT_KEY=` line, it is updated to the new key. Otherwise the command reminds you to update the key where the application reads it (secret manager, server environment, ...).

### Basic Usage

```bash
# Preview what would be rotated
php artisan configrypt:rotate-keys --new-key="your-new-32-character-key......" --dry-run

# Rotate the application .env file (asks for confirmation)
php artisan configrypt:rotate-keys --new-key="your-new-32-character-key......"

# Let the command generate the new key
php artisan configrypt:rotate-keys
```

**Output:**
```
2 encrypted value(s) found in /var/www/.env:
  - DB_PASSWORD
  - STRIPE_SECRET

 Re-encrypt these values with the new key? (yes/no) [no]:
 > yes

Backup created: /var/www/.env.backup-20261111093000
Rotated 2 value(s).
CONFIGRYPT_KEY was updated in the environment file.
Clear the configuration cache (php artisan config:clear) if it is cached.
```

### Rotating Another Environment File

```bash
php artisan configrypt:rotate-keys \
    --file=.env.production \
    --old-key="$OLD_PRODUCTION_KEY" \
    --new-key="$NEW_PRODUCTION_KEY" \
    --force
```

### After Rotation

- Deploy the new key wherever `CONFIGRYPT_KEY` is read, otherwise decryption fails.
- Run `php artisan config:clear` (or `config:cache` again) if the configuration is cached.
- Delete the backup file once the rotation is validated: it holds values encrypted with the old key.

## configrypt:check

Detect sensitive values that are stored in plain text in an environment file. The command exits with code `1` when at least one is found and `0` otherwise, so it can be used in CI or as a pre-commit hook.

### Syntax

```bash
php artisan configrypt:check {--file=} {--all} {--pattern=*} {--ignore=*}
```

### Parameters

- `--file` (optional) - The environment file to check. Defaults to the application `.env` file
- `--all` (optional) - Report every non-empty plain-text value, not only the sensitive ones
- `--pattern` (optional, repeatable) - An extra variable name pattern to treat as sensitive, added to the configured ones (e.g. `--pattern="*_DSN"`)
- `--ignore` (optional, repeatable) - A variable name or pattern to skip, added to the configured ones

### How It Works

1. Every variable of the file is read. `export NAME=...`, quoted values (including multi-line quoted values), inline `# comments` and CRLF line endings are supported. Commented-out lines are skipped.
2. A variable is **sensitive** when its name matches one of the patterns of `configrypt.check.patterns` (or `--pattern`). Patterns are case-insensitive and use `*` as wildcard. The defaults are `*PASSWORD*`, `*PASSWD*`, `*_PASS`, `*SECRET*`, `*TOKEN*`, `*_KEY`, `*API_KEY*`, `*PRIVATE*` and `*CREDENTIAL*`.
3. Variables matching `configrypt.check.ignore` (or `--ignore`) are never reported. By default `APP_KEY`, `CONFIGRYPT_KEY` and `CONFIGRYPT_PREVIOUS_KEYS` are ignored, since they hold the keys themselves.
4. A sensitive value is reported when it does not start with the configured prefix (`CONFIGRYPT_PREFIX`, `ENC:` by default). Empty values, `null` and pure references to another variable (`${OTHER}`) are not reported.

Only variable names and line numbers are printed, never the values, so the output is safe for CI logs. The command does not check that encrypted values can be decrypted.

### Basic Usage

```bash
php artisan configrypt:check
```

**Output when plain-text values are found (exit code 1):**
```
2 plain-text sensitive value(s) found in /var/www/.env:
  - DB_PASSWORD (line 12)
  - STRIPE_SECRET (line 27)
Encrypt them with: php artisan configrypt:encrypt "<value>"
```

**Output when everything is encrypted (exit code 0):**
```
No plain-text sensitive values found in /var/www/.env.
```

### Customizing the Checked Variables

```bash
# Also require *_DSN variables to be encrypted, skip a public key
php artisan configrypt:check --pattern="*_DSN" --ignore=PUSHER_APP_KEY

# Require every non-empty value to be encrypted
php artisan configrypt:check --all --ignore="APP_*"
```

To share the rules across the team, set them in `config/configrypt.php` (see [Configuration](Configuration#plain-text-check)).

### Pre-commit Hook

```bash
#!/bin/sh
# .git/hooks/pre-commit
php artisan configrypt:check --file=.env.production || {
    echo "Encrypt the values listed above before committing."
    exit 1
}
```

### CI (GitHub Actions)

```yaml
- name: Check that secrets are encrypted
  run: php artisan configrypt:check --file=.env.production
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

#### Rotation With the Wrong Old Key

```bash
php artisan configrypt:rotate-keys --old-key="not-the-right-key" --new-key="$NEW_KEY"
```
**Error:** Unable to decrypt the following values with the current key: DB_PASSWORD  
**Solution:** Pass the key that encrypted the values with `--old-key`. Nothing is written when this error occurs.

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

# Encrypt them and update the .env file
php artisan configrypt:set DB_PASSWORD "$DB_PASSWORD" --force
php artisan configrypt:set STRIPE_SECRET "$API_KEY" --force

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
