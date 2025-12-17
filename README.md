\# Secure PKI and TOTP Authentication Microservice



\## Overview



This project presents a secure, Docker-based authentication microservice built using Public Key Infrastructure (PKI) and Time-based One-Time Password (TOTP) two-factor authentication.



The service decrypts an encrypted seed using RSA 4096-bit cryptography, generates time-based 2FA codes, verifies user-submitted codes with time tolerance, and operates as a containerized application with persistent storage and an internal cron job.



\## Key Capabilities



\- RSA 4096-bit asymmetric key usage

\- Seed decryption via RSA/OAEP with SHA-256 and MGF1

\- Commit hash signing using RSA-PSS with SHA-256

\- TOTP generation and validation

\- RESTful API endpoints

\- Multi-stage Docker container build

\- Persistent storage using Docker volumes

\- Scheduled background task using cron

\- UTC timezone configuration



\## Cryptography Details



\- RSA Key Length: 4096 bits

\- Public Exponent: 65537

\- Decryption Padding: OAEP with SHA-256 and MGF1

\- Signature Scheme: RSA-PSS with SHA-256 (maximum salt length)

\- Seed Format: 64-character hexadecimal string

\- Key Encoding: PEM format



\## TOTP Settings



\- Hash Algorithm: SHA-1

\- Time Interval: 30 seconds

\- Code Length: 6 digits

\- Seed Conversion: Hexadecimal to Base32

\- Verification Tolerance: ±1 time window



\## API Interface



\### POST /decrypt-seed



Decrypts and stores the encrypted seed using the student private key.



Request JSON:  

{ "encrypted\_seed": "BASE64\_STRING" }



Success Response (200):  

{ "status": "ok" }



Failure Response (500):  

{ "error": "Decryption failed" }



\### GET /generate-2fa



Returns the current TOTP code derived from the stored seed.



Success Response (200):  

{ "code": "123456", "valid\_for": 30 }



Failure Response (500):  

{ "error": "Seed not available" }



\### POST /verify-2fa



Validates the provided TOTP code with time tolerance.



Request JSON:  

{ "code": "123456" }



Success Response (200):  

{ "valid": true }



Bad Request (400):  

{ "error": "Code missing" }



Failure Response (500):  

{ "error": "Seed not available" }



\## Container Setup



The application is built using a multi-stage Dockerfile with a minimal runtime image.  

The API server listens on port 8080.  

A cron daemon runs alongside the API server.  

The container timezone is fixed to UTC.  

Docker volumes are used to persist sensitive data.



\## Data Persistence



\- /data/seed.txt stores the decrypted seed

\- /cron/last\_code.txt stores cron-generated logs



Stored data remains intact across container restarts.



\## Cron Job Execution



The cron job runs once every minute.  

It generates the current TOTP code and logs the output using UTC timestamps.



Log format:  

YYYY-MM-DD HH:MM:SS - 2FA Code: XXXXXX



Cron configuration uses Unix (LF) line endings.



\## Security Considerations



Private keys remain inside the container environment.  

All API inputs are validated before processing.  

Cryptographic and I/O errors are handled safely.  

Sensitive data is stored only in mounted volumes.  

Keys are committed strictly for academic evaluation.



\## Disclaimer



All cryptographic keys included in this repository are intended solely for academic assessment and must not be reused in production or real-world systems.

