# Security Review Checklist

Comprehensive security checklist based on OWASP Secure Coding Practices.

## Quick Reference

| Category | Critical Items |
|----------|---------------|
| Input Validation | Server-side, allowlist, encode |
| Authentication | MFA, lockout, secure storage |
| Session | Random IDs, HTTPS, timeout |
| Access Control | Deny default, every request |
| Crypto | Strong algorithms, key management |
| Error Handling | No sensitive info, log security events |
| Data Protection | Encrypt, minimize, least privilege |

---

## 1. Input Validation

### Critical Checks
- [ ] **IV-01**: All input validated server-side (never trust client)
- [ ] **IV-02**: Identify trusted vs untrusted data sources
- [ ] **IV-03**: Centralized input validation routines
- [ ] **IV-04**: Character set (encoding) explicitly specified
- [ ] **IV-05**: All validation failures result in rejection

### Data Validation
- [ ] **IV-06**: Validate data type (string, int, etc.)
- [ ] **IV-07**: Validate data range (min/max values)
- [ ] **IV-08**: Validate data length (min/max length)
- [ ] **IV-09**: Validate against allowlist of permitted characters
- [ ] **IV-10**: Canonicalize input before validation (prevent encoding attacks)

### Dangerous Inputs
- [ ] **IV-11**: Check for null bytes (%00)
- [ ] **IV-12**: Check for path traversal (../)
- [ ] **IV-13**: Check for OS command characters (;|&)
- [ ] **IV-14**: Check for SQL injection patterns
- [ ] **IV-15**: Check for XSS patterns (<script>, onerror, etc.)

---

## 2. Output Encoding

### Core Encoding
- [ ] **OE-01**: Encode all output to client
- [ ] **OE-02**: Use standard, tested encoding routines
- [ ] **OE-03**: Contextual encoding (HTML, URL, JS, CSS)
- [ ] **OE-04**: Encode at output time, not storage time

### Context-Specific
- [ ] **OE-05**: HTML entity encoding for HTML context
- [ ] **OE-06**: JavaScript encoding for JS context
- [ ] **OE-07**: URL encoding for URL parameters
- [ ] **OE-08**: CSS encoding for style context
- [ ] **OE-09**: SQL parameterization (not encoding)
- [ ] **OE-10**: LDAP encoding for directory queries
- [ ] **OE-11**: XML encoding for XML documents
- [ ] **OE-12**: OS command parameterization

---

## 3. Authentication & Password Management

### Authentication
- [ ] **AU-01**: All non-public resources require authentication
- [ ] **AU-02**: Centralized authentication service
- [ ] **AU-03**: Authentication failure messages don't reveal which part failed
- [ ] **AU-04**: Re-authenticate before critical operations
- [ ] **AU-05**: MFA for sensitive/high-value accounts

### Password Storage
- [ ] **AU-06**: Passwords stored using strong one-way hash
- [ ] **AU-07**: Unique salt per password
- [ ] **AU-08**: Salt length >= 32 bytes
- [ ] **AU-09**: Use Argon2id, bcrypt, or scrypt (not MD5/SHA1)
- [ ] **AU-10**: Work factor appropriate for hardware

### Password Policy
- [ ] **AU-11**: Minimum length >= 12 characters
- [ ] **AU-12**: Allow all printable characters including spaces
- [ ] **AU-13**: No maximum length (or >= 128)
- [ ] **AU-14**: Check against breach databases (HIBP)
- [ ] **AU-15**: No password hints

### Account Security
- [ ] **AU-16**: Account lockout after N failed attempts
- [ ] **AU-17**: Temporary lockout (not permanent)
- [ ] **AU-18**: Password change requires current password
- [ ] **AU-19**: Prevent password reuse (last N passwords)
- [ ] **AU-20**: Force password change on first login (temporary passwords)

---

## 4. Session Management

### Session Creation
- [ ] **SM-01**: Use framework's session management
- [ ] **SM-02**: Session IDs generated server-side only
- [ ] **SM-03**: Cryptographically random session IDs
- [ ] **SM-04**: Sufficient entropy (>= 128 bits)
- [ ] **SM-05**: New session ID on authentication

### Session Protection
- [ ] **SM-06**: Session cookie: HttpOnly flag
- [ ] **SM-07**: Session cookie: Secure flag (HTTPS only)
- [ ] **SM-08**: Session cookie: SameSite=Strict or Lax
- [ ] **SM-09**: Session cookie: appropriate path scope
- [ ] **SM-10**: Session ID not in URLs

### Session Lifecycle
- [ ] **SM-11**: Inactivity timeout (e.g., 15-30 min)
- [ ] **SM-12**: Absolute timeout (e.g., 8-24 hours)
- [ ] **SM-13**: Logout invalidates session server-side
- [ ] **SM-14**: New session ID on privilege elevation
- [ ] **SM-15**: Concurrent session limits (optional)

---

## 5. Access Control

### Core Principles
- [ ] **AC-01**: Deny by default
- [ ] **AC-02**: Access control on every request
- [ ] **AC-03**: Server-side enforcement only
- [ ] **AC-04**: Single site-wide access control mechanism
- [ ] **AC-05**: Fail securely (deny on error)

### Authorization
- [ ] **AC-06**: Principle of least privilege
- [ ] **AC-07**: Segregate privileged logic
- [ ] **AC-08**: Restrict access to URLs
- [ ] **AC-09**: Restrict access to functions
- [ ] **AC-10**: Restrict access to data (row-level)
- [ ] **AC-11**: Restrict access to files

### Implementation
- [ ] **AC-12**: Authorization data from server-side trusted source
- [ ] **AC-13**: User cannot elevate own privileges
- [ ] **AC-14**: Role changes require re-authentication
- [ ] **AC-15**: Service accounts have minimal privileges

---

## 6. Cryptographic Practices

### Algorithm Selection
- [ ] **CP-01**: Use established cryptographic libraries
- [ ] **CP-02**: Use FIPS 140-2 compliant algorithms (when required)
- [ ] **CP-03**: No custom cryptography
- [ ] **CP-04**: No deprecated algorithms (MD5, SHA1, DES, RC4)
- [ ] **CP-05**: AES-256 for symmetric encryption
- [ ] **CP-06**: RSA-2048+ or ECDSA for asymmetric

### Random Number Generation
- [ ] **CP-07**: Cryptographically secure PRNG
- [ ] **CP-08**: PRNG seeded with sufficient entropy
- [ ] **CP-09**: No predictable seeds (time, PID)

### Key Management
- [ ] **CP-10**: Keys not hardcoded
- [ ] **CP-11**: Keys stored securely (HSM, vault, env vars)
- [ ] **CP-12**: Key rotation policy defined
- [ ] **CP-13**: Different keys per environment
- [ ] **CP-14**: Secure key exchange mechanism

---

## 7. Error Handling & Logging

### Error Messages
- [ ] **EH-01**: No sensitive info in error messages
- [ ] **EH-02**: No stack traces to users
- [ ] **EH-03**: No internal paths in errors
- [ ] **EH-04**: Generic error messages to users
- [ ] **EH-05**: Detailed errors to logs only

### Logging
- [ ] **EH-06**: Log to trusted system only
- [ ] **EH-07**: Log all input validation failures
- [ ] **EH-08**: Log all authentication attempts (success/fail)
- [ ] **EH-09**: Log all access control failures
- [ ] **EH-10**: Log all admin actions
- [ ] **EH-11**: Log all security-relevant events

### Log Protection
- [ ] **EH-12**: No sensitive data in logs
- [ ] **EH-13**: Log access restricted
- [ ] **EH-14**: Log integrity protected
- [ ] **EH-15**: Log retention policy defined

---

## 8. Data Protection

### Data Handling
- [ ] **DP-01**: Identify sensitive data types
- [ ] **DP-02**: Minimize sensitive data collection
- [ ] **DP-03**: Encrypt sensitive data at rest
- [ ] **DP-04**: Encrypt sensitive data in transit
- [ ] **DP-05**: Secure deletion of sensitive data

### Caching
- [ ] **DP-06**: No sensitive data in client-side cache
- [ ] **DP-07**: Cache-Control: no-store for sensitive pages
- [ ] **DP-08**: Protect server-side cached data
- [ ] **DP-09**: Disable autocomplete on sensitive forms

### Data Access
- [ ] **DP-10**: Least privilege access to data
- [ ] **DP-11**: Parameterized queries only
- [ ] **DP-12**: Mask sensitive data in displays
- [ ] **DP-13**: Audit trail for sensitive data access

---

## 9. Communication Security

### TLS Configuration
- [ ] **CS-01**: TLS 1.2 or higher only
- [ ] **CS-02**: Strong cipher suites only
- [ ] **CS-03**: Valid certificates from trusted CA
- [ ] **CS-04**: HSTS header enabled
- [ ] **CS-05**: No mixed content (HTTP on HTTPS pages)

### API Security
- [ ] **CS-06**: All API endpoints over HTTPS
- [ ] **CS-07**: Certificate pinning (mobile apps)
- [ ] **CS-08**: API authentication on all endpoints
- [ ] **CS-09**: Rate limiting implemented
- [ ] **CS-10**: CORS properly configured

---

## 10. Database Security

### Query Safety
- [ ] **DB-01**: Parameterized queries only
- [ ] **DB-02**: Stored procedures where appropriate
- [ ] **DB-03**: Input validation before queries
- [ ] **DB-04**: Output encoding of query results

### Access Control
- [ ] **DB-05**: Least privilege database accounts
- [ ] **DB-06**: No shared database accounts
- [ ] **DB-07**: Connection strings in secure config
- [ ] **DB-08**: Encrypted database connections

---

## 11. File Management

### File Uploads
- [ ] **FM-01**: Authentication required for uploads
- [ ] **FM-02**: Allowlist of permitted file types
- [ ] **FM-03**: Validate file content (magic bytes)
- [ ] **FM-04**: Limit file size
- [ ] **FM-05**: Rename uploaded files
- [ ] **FM-06**: Store outside web root
- [ ] **FM-07**: Disable script execution in upload dir
- [ ] **FM-08**: Scan for malware

### File Access
- [ ] **FM-09**: Validate file paths (no traversal)
- [ ] **FM-10**: Restrict access by authorization
- [ ] **FM-11**: Log file access
- [ ] **FM-12**: Serve files through application (not direct)

---

## 12. API Security

### Authentication & Authorization
- [ ] **API-01**: API key or OAuth 2.0 authentication
- [ ] **API-02**: JWT validation (signature, expiry, issuer)
- [ ] **API-03**: Scope-based authorization
- [ ] **API-04**: No sensitive data in URLs

### Request Handling
- [ ] **API-05**: Validate Content-Type header
- [ ] **API-06**: Validate request body schema
- [ ] **API-07**: Rate limiting per client/IP
- [ ] **API-08**: Request size limits

### Response Handling
- [ ] **API-09**: Consistent error response format
- [ ] **API-10**: No stack traces in responses
- [ ] **API-11**: Security headers (X-Content-Type-Options, etc.)
- [ ] **API-12**: CORS properly restricted

---

## 13. Third-Party Dependencies

### Dependency Management
- [ ] **TD-01**: Inventory all dependencies
- [ ] **TD-02**: Use lockfiles (package-lock.json, etc.)
- [ ] **TD-03**: Regular vulnerability scanning
- [ ] **TD-04**: Update dependencies regularly
- [ ] **TD-05**: Review dependency licenses

### Supply Chain
- [ ] **TD-06**: Verify package integrity
- [ ] **TD-07**: Audit new dependencies before adding
- [ ] **TD-08**: Minimize dependency count
- [ ] **TD-09**: No dependencies with known vulnerabilities

---

## Severity Classification

| Level | Criteria | Examples |
|-------|----------|----------|
| **CRITICAL** | Direct exploitation, data breach, RCE | SQL injection, auth bypass |
| **HIGH** | Significant security impact | XSS, CSRF, IDOR |
| **MEDIUM** | Limited security impact | Info disclosure, weak crypto |
| **LOW** | Minimal security impact | Missing headers, verbose errors |

---

## Compliance Mapping

| Checklist Item | OWASP Top 10 | CWE |
|----------------|--------------|-----|
| IV-14 (SQL injection) | A03:2021 | CWE-89 |
| IV-15 (XSS) | A03:2021 | CWE-79 |
| AU-01-AU-05 | A07:2021 | CWE-287 |
| AC-01-AC-15 | A01:2021 | CWE-284 |
| CP-04 (weak crypto) | A02:2021 | CWE-327 |
| EH-01-EH-05 | A09:2021 | CWE-209 |
| CS-01-CS-05 | A02:2021 | CWE-319 |
| TD-03-TD-09 | A06:2021 | CWE-1035 |

---

## Quick Review Mode

For fast reviews, check these critical items only:

1. [ ] SQL injection protection (parameterized queries)
2. [ ] XSS protection (output encoding)
3. [ ] Authentication on all endpoints
4. [ ] Authorization on all data access
5. [ ] Secrets not in code
6. [ ] HTTPS only
7. [ ] No sensitive data in logs
8. [ ] Dependencies scanned for vulnerabilities
