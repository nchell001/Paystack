# Paystack Backend API

A complete Node.js backend with Express that integrates Paystack payment processing with Supabase database management.

## Features

- ✅ **Paystack Payment Integration** - Initialize payments and handle webhooks
- ✅ **Supabase Database Integration** - User balance management
- ✅ **Webhook Signature Verification** - Secure webhook processing
- ✅ **Amount Conversion** - Automatic Naira to Kobo conversion
- ✅ **User Management** - Create/update users and balances
- ✅ **Deploy Ready** - Configured for Render deployment

## Quick Start

### 1. Install Dependencies

```bash
cd paystack-backend
npm install
```

### 2. Environment Setup

Copy the environment template and configure your keys:

```bash
cp env.example .env
```

Edit `.env` with your actual API keys:

```env
# Paystack Configuration
PAYSTACK_SECRET_KEY=sk_test_your_actual_secret_key_here
PAYSTACK_PUBLIC_KEY=pk_test_your_actual_public_key_here

# Supabase Configuration
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your_actual_service_role_key_here

# Server Configuration
PORT=3001
```

### 3. Start the Server

```bash
# Development mode
npm run dev

# Production mode
npm start
```

The server will start on `http://localhost:3001`

## API Endpoints

### Payment Initialization

**POST** `/pay`

Initialize a Paystack payment transaction.

**Request Body:**
```json
{
  "amount": 1000,        // Amount in Naira
  "email": "user@example.com",
  "reference": "optional-custom-reference",
  "callback_url": "https://yourapp.com/success"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "authorization_url": "https://checkout.paystack.com/0x234567890",
    "reference": "REF_1234567890_abc123",
    "access_code": "0x234567890"
  }
}
```

### Webhook Handler

**POST** `/webhook/paystack`

Handles Paystack webhook events. Automatically:
- Verifies webhook signature
- Processes successful payments
- Updates user balance in Supabase

**Headers Required:**
```
x-paystack-signature: <hmac_sha512_signature>
```

### User Balance

**GET** `/balance/:email`

Get user's current balance.

**Response:**
```json
{
  "balance": 5000
}
```

### All Users (Admin)

**GET** `/users`

Get all users with their balances.

**Response:**
```json
{
  "users": [
    {
      "email": "user@example.com",
      "balance": 5000,
      "created_at": "2024-01-01T00:00:00.000Z"
    }
  ]
}
```

### Health Check

**GET** `/health`

Check server status and service configuration.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "services": {
    "paystack": "configured",
    "supabase": "configured"
  }
}
```

## Supabase Database Schema

Create a `users` table in your Supabase database:

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  balance DECIMAL(10,2) DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create index for faster email lookups
CREATE INDEX idx_users_email ON users(email);
```

## Paystack Webhook Setup

1. Go to your Paystack Dashboard
2. Navigate to Settings > Webhooks
3. Add your webhook URL: `https://your-domain.com/webhook/paystack`
4. Select events: `charge.success`
5. Copy the secret key to your `.env` file

## Deployment on Render

1. Connect your GitHub repository to Render
2. Create a new Web Service
3. Set build command: `npm install`
4. Set start command: `npm start`
5. Add environment variables in Render dashboard
6. Deploy!

## Error Handling

The API includes comprehensive error handling:

- **400 Bad Request** - Invalid input data
- **401 Unauthorized** - Invalid Paystack signature
- **500 Internal Server Error** - Database or processing errors

## Security Features

- ✅ Webhook signature verification using HMAC-SHA512
- ✅ Transaction verification with Paystack API
- ✅ Input validation and sanitization
- ✅ CORS enabled for cross-origin requests
- ✅ Environment variable protection

## Testing

Test the payment flow:

1. **Initialize Payment:**
```bash
curl -X POST http://localhost:3001/pay \
  -H "Content-Type: application/json" \
  -d '{"amount": 100, "email": "test@example.com"}'
```

2. **Check Balance:**
```bash
curl http://localhost:3001/balance/test@example.com
```

3. **Health Check:**
```bash
curl http://localhost:3001/health
```

## Troubleshooting

### Common Issues

1. **"Missing PAYSTACK_SECRET_KEY"** - Check your `.env` file
2. **"Invalid signature"** - Verify webhook secret key matches
3. **"Database error"** - Check Supabase connection and table schema
4. **"Amount must be at least 1 Naira"** - Ensure amount is >= 1

### Logs

The server provides detailed logging for:
- Payment initialization
- Webhook processing
- Database operations
- Error conditions

## License

MIT License - feel free to use in your projects!
