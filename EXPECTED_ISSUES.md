# Expected SAST issues: Juice Shop (written before scanning, SC4)

| # | Issue | Where | ISO 27001 control(s) |
|---|---|---|---|
| 1 | SQL injection in login query (string interpolation) | routes/login.ts:34 | A.8.28 Secure coding |
| 2 | Passwords hashed with MD5, unsalted | lib/insecurity.ts:41 | A.8.24 Use of cryptography, A.8.5 Secure authentication |
| 3 | Hard-coded RSA private key for JWT signing | lib/insecurity.ts:21 | A.8.24, A.5.17 Authentication information |
| 4 | No account lockout or throttling after failed logins | routes/login.ts | A.8.5 Secure authentication |
| 5 | Failed logins not security-logged | routes/login.ts | A.8.15 Logging |
| 6 | Server listens on plain HTTP, no TLS | server.ts:783 | A.8.24, A.8.20 Network security (encryption in transit) |
| 7 | Many outdated or vulnerable dependencies | package.json | A.8.8 Management of technical vulnerabilities |
