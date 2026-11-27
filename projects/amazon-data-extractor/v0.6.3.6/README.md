# Amazon Data Extractor v0.6.3.6

Password-protected Windows/Python program download. The archive password is supplied separately; it is not a Bright Data API key.

## What's new

- Added **Check free credits** in Live Extraction and on its results page.
- Displays the account's remaining, used and included free credits, with the time checked.
- Uses a read-only billing lookup without starting an extraction.
- Provides a Billing Overview link if a balance lookup is unavailable or the key lacks billing permission.
- Keeps billing checks separate from extraction; a failed check does not interrupt normal extraction.

The credit lookup needs a Finance or Admin API key with billing-read permission. The existing extraction key is used by default. An optional `BRIGHTDATA_BILLING_API_KEY` environment variable can hold a separate billing key for the same account. Do not publish either key.

## Features retained

- TXT ASIN lists, ASIN workbooks and Amazon Category Listings Reports.
- Duplicate validation, input auditing and child-ASIN handling.
- Automatic, synchronous and asynchronous collection.
- All-product, titles-only, bullets-only or combined focused views.
- Readable full Excel export, focused Excel report and original JSON.
- Offline comparison and the Exit Program button.

## Download and start

1. Download `Amazon_Data_Extractor_v0.6.3.6_Protected.zip`.
2. Extract the entire archive into a new folder with 7-Zip or another AES-capable ZIP utility.
3. Enter the password supplied privately. It is intentionally absent from this repository.
4. Open `brightdata_api_key.txt` and replace its placeholder with your own Bright Data key, or copy your existing private key file from your earlier installation.
5. Install Python 3.11 or newer if needed, then double-click `START.bat`.
6. Open **Live Extraction** and click **Check free credits**.

Keep the key file private. The distributed archive contains only a placeholder, not a working account key. Do not mix the new release with old program files.

## Verification

All 83 automated tests passed after extracting the encrypted package, with real network connections disabled. Every encrypted member was checked against the original v0.6.3.6 archive, and missing or incorrect passwords were rejected.

Live Bright Data account access and native Windows launcher execution were not tested. See `SHA256SUMS.txt` for the protected archive's checksum.

Earlier Amazon downloads are removed from the current branch as part of replacing this download; encrypted history may remain. ShipStation files are unchanged.
