# TezGateway Android SDK 🚀

[![](https://jitpack.io/v/OnkarDigital/tez-android-sdk.svg)](https://jitpack.io/#OnkarDigital/tez-android-sdk)

A native Android SDK for integrating TezGateway UPI payment gateway — **no WebView, no Custom Tabs, pure native Android Intents.**

## Features

- ⚡ **Native UPI Intents** — launches GPay, PhonePe, Paytm, BHIM, Amazon Pay, CRED directly
- 🎨 **Dynamic UI** — checkout colors and buttons auto-configured from your merchant panel
- 🔐 **Secure by Design** — secret `user_token` never goes inside the Android app
- 📱 **Smart App Detection** — only shows buttons for UPI apps installed on device
- 🔄 **Auto Status Polling** — polls `check_order.php` when user returns from UPI app
- ☕ **Java + Kotlin** — fully compatible with both languages
- 🧩 **Zero setup** (1.1.0+) — works from any Activity (AppCompat, Flutter, Compose…) and any app theme; no FileProvider conflicts

## What's new in 1.1.8

- Made the autocheck bottom progress bar thicker (`4.5dp`) and continuously animated at 60fps via `ValueAnimator` (`LinearInterpolator`) instead of 1-second jumps

## What's new in 1.1.7

- Rendered the autocheck bottom progress bar via `btnQrPaid.overlay` (`TezButtonBottomProgressDrawable`) so it always draws on top of `MaterialButton` and stays flush-clipped to the rounded bottom edge

## What's new in 1.1.6

- Fixed 2-line `"I've Payed, Check NOW !!!"` + `next autocheck in ...` visibility inside the QR paid button (`WRAP_CONTENT` height, zero Material insets)
- Made the bottom-border autocheck progress bar thin (`2.5dp`) and flush-clipped inside the button's rounded corners

## What's new in 1.1.5

- Polished `"I've Payed, Check NOW !!!"` button with small-letter `next autocheck in ...` subtext and bottom progress bar
- Single-line QR expiry timer (`QR expires in MM:SS · Tap QR to enlarge`) to save vertical space below the QR

## What's new in 1.1.4

- Auto-check payment status every 60s while the QR screen is open, with `"I've Paid · Next check in Ns"` and a bottom-border progress bar on the button
- Final `checkOrderStatus` check right when the QR timer hits `00:00` before showing `"QR Expired"` (plus a `"Check Again"` button if still pending)
- Shortened QR hint to a single line (`Pay with any UPI app · Tap QR to enlarge`)

No code changes are needed when upgrading from 1.1.3 — only the version number.

## What's new in 1.1.3

- Dynamic QR expiry countdown (`QR expires in MM:SS`) synced to the merchant's configured timeout (`qr_expires_in_seconds`, 5 min fallback for older backends)
- Theme-matched animated draining border ring around the QR code across all 4 checkout themes, with amber warning at 60s, red urgent pulse in the last 15s, and automatic QR expiry handling

No code changes are needed when upgrading from 1.1.2 — only the version number.

## What's new in 1.1.2

- `remove_branding` now hides only the "Powered by" text + TezGateway logo — the small SDK version /
  "update available" tag stays visible

No code changes are needed when upgrading from 1.1.1 — only the version number.

## What's new in 1.1.1

- Correct message when UPI app buttons are off because the merchant's VIP plan is inactive
  ("UPI app payment is not enabled for this merchant") — previously it wrongly said no UPI app was installed

No code changes are needed when upgrading from 1.1.0 — only the version number.

## What's new in 1.1.0

- Checkout runs in the SDK's own transparent screen → any Activity + any theme works
- Instant loader after `startPayment()`; double taps can't open two checkouts
- Rotation / dark-mode switch no longer closes the checkout; the callback is always delivered exactly once
- No crash when the app goes to background during the result animation
- Google Pay works even when the server sends no `qr_image` (QR is generated locally, deleted afterwards)
- SDK's own `TezFileProvider` — never clashes with your app's FileProvider
- Pending result now offers **Check Again** + **Close**; `onPaymentPending` is sent when the user closes
- Theme 1 amount card follows your header colour; friendlier error messages
- UI polish (all 4 themes): buttons keep their real colours/borders (Material tint fix) with touch ripple,
  no gaps between UPI buttons, no empty space above the result card, rounded sheet top, no fake drag
  handle, labels never clip, larger small text, better UTR input (caps, no autocorrect, Done submits)
- ✨ Delight: countdown ring while checking, animated ✓ with confetti + haptic on success, ✗ with
  shake on failure, pulsing ⏳ on pending, tap the QR for a full-screen, full-brightness view
  (all animations switch off automatically when the phone's "remove animations" setting is on)
- `PaymentData.fromJson(serverJson, "₹500.00")` + `PaymentData.orderIdFromJson(serverJson)` — no manual field mapping
- Java: `PaymentData` now has shorter constructors too (`@JvmOverloads`); the 9-value one still works

```kotlin
// responseBody = JSON your server got from create_order
val paymentData = PaymentData.fromJson(responseBody, "₹500.00")
val orderId     = PaymentData.orderIdFromJson(responseBody)
TezGateway.startPayment(this, "YOUR_USER_TOKEN", orderId, paymentData, callback)
```

No code changes are needed when upgrading from 1.0.30 — only the version number.

---

## Integration (Option 2 — Server-to-Server, Recommended)

### Step 1 — Add Dependency

```gradle
dependencies {
    implementation 'com.github.OnkarDigital:tez-android-sdk:1.1.8'
}
```

### Step 2 — Your Backend Creates the Order

Your backend server calls `https://tezgateway.com/api/create_order1.php` with your secret `user_token` and returns the deep-link response to your Android app.

### Step 3 — Launch SDK (Kotlin)

```kotlin
import com.tezgateway.sdk.TezGateway
import com.tezgateway.sdk.models.PaymentData
import com.tezgateway.sdk.interfaces.TezPaymentCallback

val paymentData = PaymentData(
    bhim_link    = serverResponse.data.bhim_link,
    phonepe_link = serverResponse.data.phonepe_link,
    paytm_link   = serverResponse.data.paytm_link,
    gpay_link    = serverResponse.data.gpay_link,
    qr_image     = serverResponse.data.qr_image
)

TezGateway.startPayment(
    activity    = this,
    userToken   = "YOUR_MERCHANT_TOKEN",
    orderId     = serverResponse.result.orderId,
    paymentData = paymentData,
    callback    = object : TezPaymentCallback {
        override fun onPaymentSuccess(orderId: String, utr: String) {
            // ✅ Payment SUCCESS — verified via check_order.php
        }
        override fun onPaymentFailed(orderId: String, reason: String) {
            // ❌ Payment Failed / User Cancelled
        }
        override fun onPaymentPending(orderId: String) {
            // ⏳ Status still pending after polling
        }
    }
)
```

### Step 3 — Launch SDK (Java)

```java
TezGateway.startPayment(
    MainActivity.this,
    "YOUR_MERCHANT_TOKEN",
    serverResponse.getResult().getOrderId(),
    paymentData,
    new TezPaymentCallback() {
        @Override
        public void onPaymentSuccess(String orderId, String utr) { }

        @Override
        public void onPaymentFailed(String orderId, String reason) { }

        @Override
        public void onPaymentPending(String orderId) { }
    }
);
```

### Optional — Custom Base URL

If you run TezGateway on a custom domain:

```kotlin
// Call once in Application.onCreate()
// Note: SDK is fully compatible with both the legacy PHP panel and the new Laravel panel!
TezGateway.configure("https://your-custom-domain.com")
```

---

## How It Works Internally

```
App → Your Server → create_order1.php
                 ↓
         PaymentData (deep-links)
                 ↓
     TezGateway.startPayment()
             ↓         ↓
   get_checkout_settings.php  →  Dynamic UI rendered
             ↓
   User taps GPay / PhonePe / Paytm
             ↓  (native Android Intent)
   User completes payment in UPI app
             ↓  (returns to app)
   check_order.php polled every 3s
             ↓
   onPaymentSuccess / Failed / Pending
```

---

## SDK Files

| File | Purpose |
|------|---------|
| `TezGateway.kt` | Main entry point |
| `TezPaymentCallback.kt` | Result callback interface |
| `TezCheckoutBottomSheet.kt` | Native payment UI |
| `UpiIntentHelper.kt` | UPI app detection + intent trigger |
| `StatusPollingService.kt` | Polls check_order.php after payment |
| `SettingsClient.kt` | Fetches merchant UI config |
| `Models.kt` | All data models (PaymentData, CheckoutSettings, WebhookPayload) |

---

## Required AndroidManifest Permissions

The SDK's `AndroidManifest.xml` automatically merges these:

```xml
<uses-permission android:name="android.permission.INTERNET" />

<!-- Android 11+ requires explicit package queries for UPI apps -->
<queries>
    <package android:name="com.google.android.apps.nbu.paisa.user" />  <!-- GPay -->
    <package android:name="com.phonepe.app" />
    <package android:name="net.one97.paytm" />
    <package android:name="in.org.npci.upiapp" />
    <package android:name="in.amazon.mShop.android.shopping" />
    <package android:name="com.dreamplug.androidapp" />
</queries>
```

---

## Webhook (Server-Side)

Configure your Webhook URL in the TezGateway merchant panel. When a payment settles, the server sends:

```json
{
  "status": "SUCCESS",
  "utr": "104097179160",
  "order_id": "ORDR977135546",
  "amount": "500.00",
  "customer_mobile": "9876543210",
  "method": "Googlepay",
  "remark1": "custom_data",
  "remark2": "more_data"
}
```

---

## Minimum Requirements

| | |
|---|---|
| **Min SDK** | API 21 (Android 5.0) |
| **Target SDK** | API 34 |
| **Language** | Kotlin · Java |
| **Architecture** | BottomSheet + Coroutines + OkHttp |

---

*TezGateway Android SDK · 1.1.8*
