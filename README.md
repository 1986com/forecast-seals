# Forecast seals

This repository holds the fingerprints of price forecasts for cars at public auctions, made before each sale by Hiconium.
It exists so that anyone can check, after a sale, that a forecast was made before the sale and was not changed afterwards.
It holds nothing else: no prices, no lots, no names.

## What is in here

- `batches/000001.txt`, `batches/000002.txt`, …: one file per sealing run.
  Each line in the middle is the SHA-256 hash of one forecast.
  `before` is the chain value of the batch before it (64 zeros for the first batch), and `chain` is the SHA-256 hash of `before` and the hashes of this batch, joined with `|`.
  So no batch can be changed or removed later without every chain value after it changing.
- `stamps/000001.digicert.tsr`, `stamps/000001.sectigo.tsr`, …: timestamps of each batch's chain value, signed by two independent public timestamp services (RFC 3161), DigiCert and Sectigo.
  They show that the chain value existed at the signed time, without relying on Hiconium or on GitHub.

Batches 1 to 3 were sealed on 1 and 2 December 2026, before the timestamps were introduced; their timestamps carry the later time at which they were added.
From batch 4 on, each batch is timestamped right after it is sealed.

## How a forecast is sealed

Before the sale, a forecast is written as one row: the lot's address, the sale day, the participant, the kind of row, the version, whether a price was given, the price with its range, the currency and the time.
The row is joined with a random number, `<row>|<random number>`, and only the SHA-256 hash of that text is published here.
The price cannot be read from the hash.
On the sale day, the row and its random number are opened.

## How to check a forecast

You need the opened row and its random number, as Hiconium shows them from the sale day on.

1. Compute the hash on your own computer:

   ```sh
   printf '%s' '<row>|<random number>' | shasum -a 256
   ```

2. Find that hash in a file under `batches/`.
3. Check when that batch existed, in either of two ways.
   The commit date of the batch file in this repository must lie before the sale day.
   Or, independent of GitHub, verify the timestamp of the batch's chain value:

   ```sh
   openssl ts -verify -digest <chain value of the batch> -in stamps/<batch>.digicert.tsr -CAfile /etc/ssl/cert.pem
   openssl ts -reply -in stamps/<batch>.digicert.tsr -text | grep 'Time stamp'
   ```

   The first command must answer `Verification: OK`; the second shows the signed time.
   `/etc/ssl/cert.pem` is the list of root certificates on macOS; on Linux it is usually `/etc/ssl/certs/ca-certificates.crt`.

4. To check that the chain value belongs to the batch file, compute it again:

   ```sh
   awk '/^before /{printf "%s", $2} /^[0-9a-f]{64}$/{printf "|%s", $0}' batches/<batch>.txt | shasum -a 256
   ```

   The result must equal the line `chain` of that file.

## What a correction looks like

A forecast is never replaced.
If one was sealed with a known error, a second row for the same lot and participant is sealed before the sale, marked as a correction; both hashes stay in the chain, and the later row is the one that counts.
