# 🔑 API Keys Management

Complete guide to securely managing third-party API keys and service credentials with Laravel Configrypt.

## Overview

API keys and service credentials are among the most sensitive data in modern applications. Laravel Configrypt provides robust encryption for all types of third-party service authentication, from payment processors to cloud services.

## Common API Key Types

### Payment Processors

#### Stripe

```bash
# Encrypt Stripe credentials
php artisan configrypt:encrypt "sk_live_51234567890abcdefghijklmnopqrstuvwxyz"
php artisan configrypt:encrypt "whsec_1234567890abcdefghijklmnopqrstuvwxyz"
```

```env
# .env configuration
STRIPE_KEY=pk_live_your_publishable_key_here  # Public key (not encrypted)
STRIPE_SECRET=ENC:encrypted-stripe-secret-key
STRIPE_WEBHOOK_SECRET=ENC:encrypted-webhook-secret
```

```php
// config/services.php
return [
    'stripe' => [
        'model' => App\Models\User::class,
        'key' => env('STRIPE_KEY'),
        'secret' => env('STRIPE_SECRET'), // Auto-decrypted
        'webhook' => [
            'secret' => env('STRIPE_WEBHOOK_SECRET'), // Auto-decrypted
            'tolerance' => env('STRIPE_WEBHOOK_TOLERANCE', 300),
        ],
    ],
];
```

#### PayPal

```bash
# Encrypt PayPal credentials
php artisan configrypt:encrypt "paypal-client-secret-here"
```

```env
PAYPAL_MODE=live
PAYPAL_CLIENT_ID=your_paypal_client_id  # Public (not encrypted)
PAYPAL_CLIENT_SECRET=ENC:encrypted-paypal-secret
```

### Email Services

#### Mailgun

```bash
# Encrypt Mailgun API key
php artisan configrypt:encrypt "key-1234567890abcdef1234567890abcdef"
```

```env
MAILGUN_DOMAIN=mg.yourdomain.com
MAILGUN_SECRET=ENC:encrypted-mailgun-api-key
MAILGUN_ENDPOINT=api.mailgun.net
```

```php
// config/mail.php
'mailgun' => [
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'), // Auto-decrypted
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.mailgun.net'),
    'scheme' => 'https',
],
```

#### SendGrid

```bash
# Encrypt SendGrid API key
php artisan configrypt:encrypt "SG.1234567890abcdef.1234567890abcdefghijklmnopqrstuvwxyz"
```

```env
SENDGRID_API_KEY=ENC:encrypted-sendgrid-api-key
```

#### Postmark

```bash
# Encrypt Postmark token
php artisan configrypt:encrypt "12345678-1234-1234-1234-123456789012"
```

```env
POSTMARK_TOKEN=ENC:encrypted-postmark-token
```

### Cloud Services

#### AWS

```bash
# Encrypt AWS credentials
php artisan configrypt:encrypt "AWS-SECRET-ACCESS-KEY-1234567890ABCDEF"
php artisan configrypt:encrypt "temporary-session-token-here"
```

```env
AWS_ACCESS_KEY_ID=AKIA1234567890ABCDEF  # Public (not encrypted)
AWS_SECRET_ACCESS_KEY=ENC:encrypted-aws-secret-key
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=your-s3-bucket
AWS_SESSION_TOKEN=ENC:encrypted-session-token  # If using temporary credentials
```

#### Google Cloud

```bash
# Encrypt Google credentials
php artisan configrypt:encrypt "google-oauth-client-secret-here"
```

```env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=ENC:encrypted-google-client-secret
GOOGLE_REDIRECT_URI=https://yourdomain.com/auth/google/callback
```

#### Azure

```bash
# Encrypt Azure credentials
php artisan configrypt:encrypt "azure-ad-client-secret-here"
```

```env
AZURE_CLIENT_ID=your-azure-client-id
AZURE_CLIENT_SECRET=ENC:encrypted-azure-client-secret
AZURE_TENANT_ID=your-azure-tenant-id
```

### Social Media APIs

#### Twitter/X

```bash
# Encrypt Twitter credentials
php artisan configrypt:encrypt "twitter-bearer-token-here"
php artisan configrypt:encrypt "twitter-consumer-secret-here"
```

```env
TWITTER_CONSUMER_KEY=your-twitter-consumer-key
TWITTER_CONSUMER_SECRET=ENC:encrypted-twitter-consumer-secret
TWITTER_BEARER_TOKEN=ENC:encrypted-twitter-bearer-token
```

#### Facebook

```bash
# Encrypt Facebook app secret
php artisan configrypt:encrypt "facebook-app-secret-here"
```

```env
FACEBOOK_APP_ID=your-facebook-app-id
FACEBOOK_APP_SECRET=ENC:encrypted-facebook-app-secret
FACEBOOK_REDIRECT_URI=https://yourdomain.com/auth/facebook/callback
```

### Communication Services

#### Slack

```bash
# Encrypt Slack webhook URL (contains sensitive token)
php artisan configrypt:encrypt "https://hooks.slack.com/services/SECRET/PATH/HERE"
```

```env
SLACK_WEBHOOK_URL=ENC:encrypted-slack-webhook-url
SLACK_BOT_TOKEN=ENC:encrypted-slack-bot-token
```

#### Twilio

```bash
# Encrypt Twilio auth token
php artisan configrypt:encrypt "twilio-auth-token-here"
```

```env
TWILIO_SID=your-twilio-account-sid
TWILIO_TOKEN=ENC:encrypted-twilio-auth-token
TWILIO_FROM=+1234567890
```

#### Pusher

```bash
# Encrypt Pusher app secret
php artisan configrypt:encrypt "pusher-app-secret-here"
```

```env
PUSHER_APP_ID=your-pusher-app-id
PUSHER_APP_KEY=your-pusher-app-key
PUSHER_APP_SECRET=ENC:encrypted-pusher-app-secret
PUSHER_APP_CLUSTER=mt1
```

## Service Integration Patterns

### Service Container Registration

```php
// In AppServiceProvider::register()
public function register(): void
{
    // Register API services with encrypted credentials
    $this->app->singleton(StripeService::class, function () {
        return new StripeService(
            secretKey: configrypt_env('STRIPE_SECRET'),
            webhookSecret: configrypt_env('STRIPE_WEBHOOK_SECRET')
        );
    });
    
    $this->app->singleton(MailgunService::class, function () {
        return new MailgunService(
            apiKey: configrypt_env('MAILGUN_SECRET'),
            domain: env('MAILGUN_DOMAIN')
        );
    });
}
```

### Custom Service Classes

#### Stripe Service

```php
class StripeService
{
    private string $secretKey;
    private string $webhookSecret;
    
    public function __construct()
    {
        // Auto-decryption approach
        $this->secretKey = env('STRIPE_SECRET');
        $this->webhookSecret = env('STRIPE_WEBHOOK_SECRET');
        
        // Or explicit approach
        $this->secretKey = configrypt_env('STRIPE_SECRET');
        $this->webhookSecret = configrypt_env('STRIPE_WEBHOOK_SECRET');
        
        Stripe::setApiKey($this->secretKey);
    }
    
    public function createPaymentIntent(int $amount): PaymentIntent
    {
        return PaymentIntent::create([
            'amount' => $amount,
            'currency' => 'usd',
        ]);
    }
    
    public function verifyWebhook(string $payload, string $signature): bool
    {
        try {
            Webhook::constructEvent($payload, $signature, $this->webhookSecret);
            return true;
        } catch (SignatureVerificationException $e) {
            return false;
        }
    }
}
```

#### AWS Service

```php
class AwsService
{
    private S3Client $s3Client;
    
    public function __construct()
    {
        $this->s3Client = new S3Client([
            'version' => 'latest',
            'region' => env('AWS_DEFAULT_REGION'),
            'credentials' => [
                'key' => env('AWS_ACCESS_KEY_ID'),
                'secret' => configrypt_env('AWS_SECRET_ACCESS_KEY'), // Decrypted
            ],
        ]);
    }
    
    public function uploadFile(string $bucket, string $key, $body): array
    {
        return $this->s3Client->putObject([
            'Bucket' => $bucket,
            'Key' => $key,
            'Body' => $body,
        ])->toArray();
    }
}
```

#### Notification Service

```php
class NotificationService
{
    public function __construct(
        private MailgunService $mailgun,
        private SlackService $slack,
        private TwilioService $twilio
    ) {}
    
    public function sendMultiChannelAlert(string $message): void
    {
        // All services use encrypted credentials
        $this->mailgun->sendAlert($message);
        $this->slack->postMessage($message);
        $this->twilio->sendSms($message);
    }
}

class SlackService
{
    private string $webhookUrl;
    
    public function __construct()
    {
        $this->webhookUrl = configrypt_env('SLACK_WEBHOOK_URL');
    }
    
    public function postMessage(string $message): void
    {
        Http::post($this->webhookUrl, [
            'text' => $message,
        ]);
    }
}
```

## Configuration Management

### Environment-Specific Keys

```env
# .env.production
CONFIGRYPT_KEY=production-key-32-characters--

# Production API keys
STRIPE_SECRET=ENC:prod-encrypted-stripe-secret
MAILGUN_SECRET=ENC:prod-encrypted-mailgun-key
AWS_SECRET_ACCESS_KEY=ENC:prod-encrypted-aws-secret

# .env.staging
CONFIGRYPT_KEY=staging-key-32-characters----

# Staging API keys (different from production)
STRIPE_SECRET=ENC:staging-encrypted-stripe-secret
MAILGUN_SECRET=ENC:staging-encrypted-mailgun-key
AWS_SECRET_ACCESS_KEY=ENC:staging-encrypted-aws-secret
```

### Service Configuration Files

```php
// config/services.php
return [
    'stripe' => [
        'model' => App\Models\User::class,
        'key' => env('STRIPE_KEY'),
        'secret' => env('STRIPE_SECRET'), // Auto-decrypted
        'webhook' => [
            'secret' => env('STRIPE_WEBHOOK_SECRET'), // Auto-decrypted
        ],
    ],
    
    'mailgun' => [
        'domain' => env('MAILGUN_DOMAIN'),
        'secret' => env('MAILGUN_SECRET'), // Auto-decrypted
    ],
    
    'twilio' => [
        'sid' => env('TWILIO_SID'),
        'token' => env('TWILIO_TOKEN'), // Auto-decrypted
        'from' => env('TWILIO_FROM'),
    ],
    
    'slack' => [
        'webhook_url' => env('SLACK_WEBHOOK_URL'), // Auto-decrypted
        'bot_token' => env('SLACK_BOT_TOKEN'), // Auto-decrypted
    ],
];
```

## Testing with Encrypted API Keys

### Test Configuration

```php
// tests/TestCase.php
abstract class TestCase extends BaseTestCase
{
    use CreatesApplication;
    
    protected function setUp(): void
    {
        parent::setUp();
        
        // Use test encryption key
        config(['configrypt.key' => 'test-key-32-characters-long----']);
        
        // Enable auto-decryption for tests
        config(['configrypt.auto_decrypt' => true]);
        
        // Set test API credentials
        $this->setTestApiCredentials();
    }
    
    private function setTestApiCredentials(): void
    {
        $configrypt = app(ConfigryptService::class);
        
        // Encrypt test credentials
        config([
            'services.stripe.secret' => $configrypt->encrypt('sk_test_test_key'),
            'services.mailgun.secret' => $configrypt->encrypt('key-test123'),
        ]);
    }
}
```

### Mocking API Services

```php
class PaymentTest extends TestCase
{
    public function test_stripe_payment_creation()
    {
        // Mock Stripe service
        $this->mock(StripeService::class, function ($mock) {
            $mock->shouldReceive('createPaymentIntent')
                 ->with(1000)
                 ->andReturn(new PaymentIntent(['id' => 'pi_test123']));
        });
        
        $response = $this->post('/api/payments', [
            'amount' => 1000,
        ]);
        
        $response->assertStatus(200);
    }
    
    public function test_api_keys_are_decrypted_in_tests()
    {
        // Verify that encrypted API keys work in tests
        $stripeSecret = config('services.stripe.secret');
        
        $this->assertNotEmpty($stripeSecret);
        $this->assertStringNotContainsString('ENC:', $stripeSecret);
    }
}
```

## Security Best Practices

### 1. Encrypt All Sensitive Credentials

```env
# ✅ Good - all secrets encrypted
STRIPE_SECRET=ENC:encrypted-stripe-secret
MAILGUN_SECRET=ENC:encrypted-mailgun-key
AWS_SECRET_ACCESS_KEY=ENC:encrypted-aws-secret

# ❌ Avoid - mixed encrypted/plain
STRIPE_SECRET=ENC:encrypted-stripe-secret
MAILGUN_SECRET=plain-mailgun-key  # Security risk
```

### 2. Use Different Keys Per Environment

```bash
# Production
CONFIGRYPT_KEY="$(vault kv get -field=key secret/prod/configrypt)"

# Staging
CONFIGRYPT_KEY="$(vault kv get -field=key secret/staging/configrypt)"
```

### 3. Rotate API Keys Regularly

```php
class ApiKeyRotationService
{
    public function rotateStripeKeys(): void
    {
        // 1. Generate new Stripe secret key
        $newSecret = $this->generateNewStripeSecret();
        
        // 2. Encrypt with current Configrypt key
        $encrypted = app(ConfigryptService::class)->encrypt($newSecret);
        
        // 3. Update environment
        $this->updateEnvironmentVariable('STRIPE_SECRET', $encrypted);
        
        // 4. Invalidate old key (after grace period)
        $this->scheduleOldKeyInvalidation();
    }
}
```

### 4. Monitor API Key Usage

```php
class ApiKeyMonitor
{
    public function logApiUsage(string $service, string $endpoint): void
    {
        Log::info('API key usage', [
            'service' => $service,
            'endpoint' => $endpoint,
            'user_id' => auth()->id(),
            'ip_address' => request()->ip(),
            'timestamp' => now(),
        ]);
    }
}
```

## Bulk Operations

### Encrypt Multiple API Keys

```bash
#!/bin/bash
# encrypt-api-keys.sh

# Array of API credentials to encrypt
declare -A api_keys=(
    ["STRIPE_SECRET"]="sk_live_your_stripe_secret"
    ["MAILGUN_SECRET"]="key-your-mailgun-secret"
    ["AWS_SECRET_ACCESS_KEY"]="your-aws-secret-key"
    ["TWILIO_TOKEN"]="your-twilio-auth-token"
    ["SLACK_WEBHOOK_URL"]="https://hooks.slack.com/services/SECRET"
)

echo "Encrypting API keys..."

for key in "${!api_keys[@]}"; do
    secret="${api_keys[$key]}"
    encrypted=$(php artisan configrypt:encrypt "$secret" | grep "ENC:" | head -1)
    echo "$key=$encrypted"
done
```

### Validate All API Keys

```php
class ApiKeyValidator
{
    private array $apiServices = [
        'stripe' => StripeService::class,
        'mailgun' => MailgunService::class,
        'twilio' => TwilioService::class,
    ];
    
    public function validateAllKeys(): array
    {
        $results = [];
        
        foreach ($this->apiServices as $service => $class) {
            try {
                $instance = app($class);
                $isValid = $instance->validateCredentials();
                
                $results[$service] = [
                    'valid' => $isValid,
                    'last_checked' => now(),
                ];
            } catch (Exception $e) {
                $results[$service] = [
                    'valid' => false,
                    'error' => $e->getMessage(),
                    'last_checked' => now(),
                ];
            }
        }
        
        return $results;
    }
}
```

## Next Steps

- [🗄️ Database Configuration](Database-Configuration) - Secure database credentials
- [🔄 Multi-Environment Setup](Multi-Environment-Setup) - Environment-specific configs
- [🔒 Security Guide](Security) - API key security best practices

---

Laravel Configrypt - Secure Laravel Environment Encryption

[🏠 Home](Home) | [📖 Installation](Installation) | [💡 Examples](Examples) | [📚 Full Docs](Table-of-Contents)

Made with ❤️ for the Laravel community
