# Node.js Example

This folder contains example code for a Fastlane integration using Node.js with EJS templates to complete transactions with PayPal's REST APIs.

## Prerequisites

- [Node.js v18+](https://nodejs.org)
- [npm](https://www.npmjs.com/)
- Configured `.env` file with valid PayPal sandbox credentials

## Project Structure

```
├── package.json
├── README.md
├── server.js                    # Express server with EJS template engine
├── .env                        # Environment variables (PayPal credentials)
├── public/
│   └── scripts/
│       └── src/
│           ├── fastlane.js             # Quick Start integration script
│           ├── fastlane-flexible.js   # Flexible integration script
│           └── styles.css
└── views/
    ├── index.ejs               # Landing page with integration options
    ├── checkout.ejs            # Quick Start checkout template
    └── checkout-flexible.ejs   # Flexible checkout template
```

## Integration Options

### Quick Start Integration (`/checkout`)

The quick start payment integration loads a pre-built template form with minimal integration effort:

- **PCI DSS compliant** - Customer payment information handled securely
- **Automatic UI rendering** - Pre-built payment components
- **Built-in features:**
  - Selected card display for Fastlane members
  - "Change card" link for card selection/addition
  - Card fields for guest users
  - Billing address collection

### Flexible Integration (`/checkout-flexible`)

The flexible payment integration enables complete UI customization:

- **Custom UI control** - Design your own payment forms
- **Persona-specific rendering:**
  - Fastlane members with stored cards: Selected card + watermark + change button
  - Fastlane members without cards: Card component + billing form
  - Guest payers: Card component + billing form
- **Manual address handling** - Pass billing address in `getPaymentToken()`

## Environment Setup

Create a `.env` file with your PayPal sandbox credentials:

```
DOMAINS=
PAYPAL_CLIENT_ID=your_sandbox_client_id
PAYPAL_CLIENT_SECRET=your_sandbox_client_secret
# Optional: For partner integrations
# PAYPAL_MERCHANT_ID=your_merchant_id
# PAYPAL_BN_CODE=your_bn_code
```

**Important**: Leave `DOMAINS` empty when testing on localhost.

## How to run

1. Install required packages
   ```
   npm install
   ```
2. Start the server
   ```
   npm start
   ```
3. Open your browser and navigate to:
   - [http://localhost:8080](http://localhost:8080) for the landing page with integration options
   - [http://localhost:8080/checkout](http://localhost:8080/checkout) for the Quick Start integration
   - [http://localhost:8080/checkout-flexible](http://localhost:8080/checkout-flexible) for the Flexible integration

## Integration Comparison

| Feature                | Quick Start      | Flexible               |
| ---------------------- | ---------------- | ---------------------- |
| **Development Effort** | Minimal          | Moderate to High       |
| **PCI Compliance**     | Built-in         | Manual consideration   |
| **UI Customization**   | Limited          | Complete control       |
| **Card Management**    | Automatic        | Manual implementation  |
| **Billing Address**    | Auto-collected   | Manual form handling   |
| **Best For**           | Rapid deployment | Custom user experience |

## Template Engine

This application uses EJS (Embedded JavaScript) templates instead of static HTML files. The EJS templates are located in the `views/` directory and provide:

- Dynamic content rendering with `<%= variable %>`
- Raw HTML output with `<%- rawHtml %>`
- Server-side template processing
- Easy maintenance and customization
