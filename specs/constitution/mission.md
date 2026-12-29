# Mission

## Purpose

The MercadoPago Flutter SDK provides an idiomatic Flutter integration layer over the MercadoPago payment platform. It enables mobile developers to add card tokenization, payment method detection, installment lookup, and controller-based sensitive card fields while reducing the need for application code to handle raw values directly. The SDK does not by itself certify an application as PCI DSS compliant.

## Target audience

Flutter developers building consumer-facing payment flows in Latin America using
`CoreMethods` and PCI widgets or the planned `MercadoPagoCheckout` card form.

## Supported countries

Core SDK support covers Argentina (ARG), Brazil (BRA), Chile (CHL), Colombia
(COL), Mexico (MEX), Peru (PER), and Uruguay (URY). Each checkout flow requires
separate validation in each market before release.

## In scope

- Card tokenization for new and saved cards
- Payment method lookup by BIN (brand, card type, security code config)
- Installment and issuer retrieval
- Identification type lookup per country
- PCI-oriented card input widgets (card number, CVV, expiration date)
- Android device fingerprinting for fraud prevention (via Platform Channel),
  with an empty compatibility fallback on iOS
- Automatic analytics event tracking
- Device session ID (`MPExtended` equivalent)

### Planned checkout scope

[MercadoPagoCheckout](../features/v0.2/004-mercadopago-checkout/plan.md) reuses
the SDK's PCI fields and tokenization for new cards. Its two planned flows have
different responsibilities.

- `CardSave` returns a card token to the integrator. The merchant's backend
  associates the token with the customer. This flow never processes a payment.
- `CardTransaction` is the only exception to the payment processing exclusion.
  After the buyer confirms, the SDK may submit at most one processing request
  per checkout presentation for an order the merchant's backend already
  created. It uses that order's `clientToken`. If the outcome is uncertain,
  the backend must check the order before allowing another attempt.

The merchant's backend keeps the private access token and verifies the order
before fulfillment. The existing `CoreMethods` token handoff stays unchanged.

## Out of scope

- Payment processing outside the limited `CardTransaction` flow above
- Creating orders or payments, capturing funds, issuing refunds, and using
  private backend credentials in the mobile SDK
- Subscription / recurring payments
- QR code payments
- MercadoPago Wallet flows
- Apple Pay (iOS-only feature; may be added in a future phase)
- Web / desktop Flutter targets
- Server-to-server API calls (this is a client-side SDK only)
