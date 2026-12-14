# TOKOKU Windows License Server API

## Overview

The TOKOKU Windows License Server provides HTTPS API endpoints for automated software license provisioning and device activation.

It is designed for secure server-to-server communication between the TOKOKU Django website and the license server hosted on Railway.

## API Base URL

`https://believable-inspiration-production-c6bd.up.railway.app`

## 1. Purchase License Provisioning

**Endpoint:** `POST /internal/provision-purchase`

**Purpose:** Creates or retrieves a Windows software license after a customer payment has been verified.

**Authentication:**

Requires the `X-Provision-Token` HTTP header. The token is private and must never be exposed publicly.

**Request Headers:**

- `Content-Type: application/json`
- `X-Provision-Token: YOUR_PRIVATE_PROVISION_TOKEN`

**Request Body:**

```json
{
  "order_id": "ORDER_REFERENCE",
  "product_id": "1",
  "nama_pelanggan": "CUSTOMER_NAME",
  "paket": "KASIR",
  "batas_pemakaian": 2
}
```

**Parameters:**

- `order_id`: Unique purchase order reference.
- `product_id`: Purchased product identifier.
- `nama_pelanggan`: Customer name.
- `paket`: License package identifier.
- `batas_pemakaian`: Maximum permitted devices (up to 2).

**Response:**

Returns a success status, order and product identifiers, activation token, package information, and provisioning status.

Repeated requests for the same order and product are handled idempotently.

## 2. Purchase License Activation

**Endpoint:** `POST /api/activate-purchase`

**Purpose:** Activates a purchased license on a Windows device.

**Request Body:**

```json
{
  "activation_token": "CUSTOMER_ACTIVATION_TOKEN",
  "product_id": "1",
  "device_id": "UNIQUE_DEVICE_IDENTIFIER",
  "app": "TOKOKU_WINDOWS"
}
```

The server validates the activation token, product identifier, and device information before returning the signed license response.

## Security

- All API communication uses HTTPS.
- Provisioning requires a private authentication token.
- Private credentials must not be published.
- License activation is validated by the license server.
- Device usage is subject to the purchased license limit.

## Integration Workflow

1. Customer purchases a Windows product on the TOKOKU website.
2. Midtrans payment is verified.
3. The Django website requests license provisioning.
4. The license server returns an activation token.
5. The website stores the license information.
6. The Windows application uses the activation token to activate the purchased product.

## API Hosting

The API is hosted on Railway.

The public documentation does not contain private server credentials, database credentials, or source code.
