# UNIT 1: Web Security Fundamentals

---

## 1. The Web Security Problem

### Understanding Web Security Threats
Web security encompasses the protection of web applications, websites, and web services from security threats that exploit vulnerabilities in the application's code, design, or deployment. The web security problem arises from the inherent openness and complexity of web technologies.

### Common Web Security Threats
- **Cross-Site Scripting (XSS)**: Injection of malicious scripts into web pages viewed by other users
- **SQL Injection**: Insertion of malicious SQL code into queries to manipulate databases
- **Cross-Site Request Forgery (CSRF)**: Tricking users into executing unwanted actions on authenticated websites
- **Session Hijacking**: Stealing session tokens to impersonate legitimate users
- **Man-in-the-Middle Attacks**: Intercepting communications between client and server
- **Denial of Service (DoS)**: Overwhelming resources to make services unavailable

### Security Challenges
- Complexity of web application architectures
- Rapidly evolving threat landscape
- Legacy systems with known vulnerabilities
- Human factors (social engineering, phishing)
- Third-party dependencies and supply chain risks

---

## 2. Risk Analysis and Best Practices

### Risk Assessment Framework
Risk analysis involves identifying, assessing, and prioritizing risks to web applications. The process includes:

1. **Asset Identification**: Catalog all web assets and their value
2. **Threat Modeling**: Identify potential threats and attack vectors
3. **Vulnerability Assessment**: Find weaknesses in systems
4. **Impact Analysis**: Determine potential damage from breaches
5. **Risk Prioritization**: Rank risks based on likelihood and impact

### Risk Management Strategies
- **Avoidance**: Eliminate activities that create risk
- **Mitigation**: Implement controls to reduce risk
- **Transfer**: Shift risk to third parties (insurance, outsourcing)
- **Acceptance**: Acknowledge and monitor residual risk

### Security Best Practices
- **Secure Coding**: Follow OWASP guidelines and secure coding practices
- **Regular Updates**: Keep software, frameworks, and dependencies updated
- **Input Validation**: Validate and sanitize all user inputs
- **Output Encoding**: Encode output to prevent injection attacks
- **Authentication**: Implement strong authentication mechanisms
- **Authorization**: Enforce least privilege access controls
- **Encryption**: Use HTTPS and encrypt sensitive data at rest
- **Logging and Monitoring**: Maintain comprehensive logs and monitor for anomalies
- **Security Testing**: Conduct regular penetration testing and code reviews
- **Incident Response**: Have a well-defined incident response plan

---

## 3. Cryptography and the Web

### Role of Cryptography in Web Security
Cryptography provides essential security services for web applications:
- **Confidentiality**: Protecting data from unauthorized access
- **Integrity**: Ensuring data has not been altered
- **Authentication**: Verifying the identity of parties
- **Non-repudiation**: Preventing denial of actions

### Symmetric Cryptography
- Uses the same key for encryption and decryption
- Examples: AES, DES, 3DES
- Advantages: Fast, efficient for large data
- Disadvantages: Key distribution challenges

### Asymmetric Cryptography
- Uses public-private key pairs
- Examples: RSA, ECC, DSA
- Advantages: Solves key distribution problem
- Disadvantages: Slower than symmetric

### Hash Functions
- One-way functions that produce fixed-size outputs
- Examples: SHA-256, MD5 (deprecated)
- Uses: Password hashing, data integrity verification, digital signatures

---

## 4. Working Cryptographic Systems and Protocols

### SSL/TLS (Secure Sockets Layer/Transport Layer Security)
- **Purpose**: Secure communications over networks
- **How it works**: Handshake protocol, certificate-based authentication, encrypted data transfer
- **Versions**: TLS 1.2, TLS 1.3 (current recommended)
- **Implementation**: HTTPS protocol for secure web browsing

### HTTPS (HTTP Secure)
- HTTP over TLS/SSL
- Provides encrypted and authenticated communication
- Essential for protecting sensitive data in transit
- Search engines prioritize HTTPS sites

### Digital Certificates
- X.509 certificates bind public keys to entities
- Issued by Certificate Authorities (CAs)
- Used in TLS for server authentication
- Certificate chains establish trust

### Public Key Infrastructure (PKI)
- Framework for managing digital certificates
- Includes CAs, registration authorities, certificate repositories
- Enables trust in digital communications

---

## 5. Legal Restrictions on Cryptography

### Export Controls
- Many countries regulate export of cryptographic software
- US Export Administration Regulations (EAR)
- Wassenaar Arrangement (international agreement)
- Restrictions on key lengths and algorithm strength

### Key Escrow Requirements
- Some jurisdictions require key escrow for law enforcement access
- Controversial due to privacy and security concerns
- Examples: UK's Investigatory Powers Act, Australia's Assistance and Access Act

### Use Restrictions
- Some countries restrict strong encryption
- France historically had restrictions (now relaxed)
- China regulates encryption products
- Russia requires approval for certain cryptographic tools

### Compliance Considerations
- GDPR (EU): Data protection requirements
- HIPAA (US): Healthcare data protection
- PCI DSS: Payment card industry standards
- Industry-specific regulations may mandate encryption

---

## 6. Digital Identification

### Digital Certificates and Identity
- Digital certificates provide digital identity
- Bind public keys to individuals or organizations
- Used for authentication and secure communication

### Certificate Types
- **Domain Validation (DV)**: Verifies domain ownership
- **Organization Validation (OV)**: Verifies organization identity
- **Extended Validation (EV)**: Strictest verification, displays company name in browser
- **Code Signing**: Authenticates software publishers
- **Email Certificates**: Secure email communication (S/MIME)

### Certificate Authorities (CAs)
- Trusted entities that issue certificates
- Root CAs in browser trust stores
- Examples: DigiCert, Let's Encrypt, GlobalSign
- Certificate revocation lists (CRLs) and OCSP

### Identity Management
- Single Sign-On (SSO) systems
- Federation protocols (SAML, OAuth, OpenID Connect)
- Identity as a Service (IDaaS)
- Multi-factor authentication (MFA)

### Biometric Authentication
- Fingerprint recognition
- Facial recognition
- Voice authentication
- Behavioral biometrics
- Used in conjunction with other factors for strong authentication

---

## Key Takeaways
1. Web security is a multifaceted challenge requiring comprehensive strategies
2. Risk analysis is essential for prioritizing security investments
3. Cryptography provides fundamental security services for web applications
4. SSL/TLS and HTTPS are critical for secure web communications
5. Legal restrictions on cryptography vary by jurisdiction
6. Digital identification systems enable secure authentication and authorization
