# Security and Protection

## Security Fundamentals **IMP**

### Security Goals **IMP**

#### CIA Triad **IMP**

**Confidentiality**:
- **Information accessible** only to authorized users
- **Prevent unauthorized disclosure**
- **Encryption** and **access control**

**Integrity**:
- **Information remains accurate** and unmodified
- **Prevent unauthorized modification**
- **Checksums** and **digital signatures**

**Availability**:
- **Information accessible** when needed
- **Prevent denial of service**
- **Redundancy** and **fault tolerance**

**Example**:
```
Banking System:
├── Confidentiality: Account details encrypted
├── Integrity: Transaction records cannot be altered
└── Availability: System accessible 24/7
```

### Security Threats **IMP**

#### Types of Security Violations **IMP**

**Breach of Confidentiality**:
- **Unauthorized reading** of data
- **Examples**: Password theft, data leakage
- **Impact**: Privacy violation, competitive disadvantage

**Breach of Integrity**:
- **Unauthorized modification** of data
- **Examples**: Data corruption, malware infection
- **Impact**: System malfunction, incorrect decisions

**Breach of Availability**:
- **Destruction or denial** of access to resources
- **Examples**: DDoS attacks, ransomware
- **Impact**: Service disruption, business loss

**Theft of Service**:
- **Unauthorized use** of resources
- **Examples**: Botnet participation, crypto mining
- **Impact**: Resource exhaustion, performance degradation

**Denial of Service (DoS)**:
- **Prevent legitimate use** of system
- **Examples**: Network flooding, resource exhaustion
- **Impact**: System unavailability

#### Attack Types **IMP**

**Malware**:
- **Virus**: Attaches to programs, spreads when executed
- **Worm**: Self-replicating, spreads over network
- **Trojan Horse**: Disguised as legitimate software
- **Ransomware**: Encrypts data, demands payment
- **Spyware**: Monitors user activity

**Social Engineering**:
- **Phishing**: Fake emails/websites to steal credentials
- **Pretexting**: Creating false scenario to gain trust
- **Baiting**: Offering something to entice victim

**Network Attacks**:
- **Man-in-the-Middle**: Intercept communication
- **Packet Sniffing**: Capture network traffic
- **IP Spoofing**: Fake source IP address
- **DDoS**: Distributed denial of service

## Authentication Methods **IMP**

### Authentication Factors **IMP**

#### Something You Know **IMP**
- **Passwords**, **PINs**, **security questions**
- **Most common** but **weakest** alone
- **Vulnerable** to guessing, phishing, keylogging

**Password Security Best Practices**:
```c
// Password requirements
#define MIN_LENGTH 12
#define REQUIRE_UPPERCASE 1
#define REQUIRE_LOWERCASE 1
#define REQUIRE_DIGIT 1
#define REQUIRE_SPECIAL 1

bool is_strong_password(const char* password) {
    int len = strlen(password);
    bool has_upper = false, has_lower = false;
    bool has_digit = false, has_special = false;
    
    if (len < MIN_LENGTH) return false;
    
    for (int i = 0; i < len; i++) {
        if (isupper(password[i])) has_upper = true;
        if (islower(password[i])) has_lower = true;
        if (isdigit(password[i])) has_digit = true;
        if (ispunct(password[i])) has_special = true;
    }
    
    return has_upper && has_lower && has_digit && has_special;
}
```

**Password Hashing**:
```c
#include <openssl/sha.h>

// Never store passwords in plaintext!
void hash_password(const char* password, const char* salt, 
                   unsigned char* hash) {
    char salted[256];
    snprintf(salted, sizeof(salted), "%s%s", password, salt);
    
    // Use strong hashing algorithm (SHA-256, bcrypt, etc.)
    SHA256((unsigned char*)salted, strlen(salted), hash);
}

bool verify_password(const char* password, const char* salt,
                     const unsigned char* stored_hash) {
    unsigned char computed_hash[SHA256_DIGEST_LENGTH];
    hash_password(password, salt, computed_hash);
    
    return memcmp(computed_hash, stored_hash, SHA256_DIGEST_LENGTH) == 0;
}
```

#### Something You Have **IMP**
- **Smart cards**, **security tokens**, **mobile devices**
- **More secure** than passwords alone
- **Can be lost or stolen**

**Example**: Two-Factor Authentication (2FA)
```
Login Process:
1. Enter username and password (something you know)
2. Enter code from authenticator app (something you have)
3. Both verified → Access granted
```

#### Something You Are **IMP**
- **Biometrics**: Fingerprint, face, iris, voice
- **Difficult to forge** or steal
- **Privacy concerns**, **false positives/negatives**

**Biometric Authentication Flow**:
```c
struct biometric_data {
    unsigned char template[1024];
    int template_size;
    float threshold;
};

bool authenticate_biometric(struct biometric_data* stored,
                            unsigned char* sample, int sample_size) {
    // Extract features from sample
    float similarity = compare_biometric(stored->template, 
                                        stored->template_size,
                                        sample, sample_size);
    
    // Check if similarity exceeds threshold
    return similarity >= stored->threshold;
}
```

### Multi-Factor Authentication (MFA) **IMP**
- **Combines two or more** authentication factors
- **Significantly more secure** than single factor
- **Common combinations**: Password + SMS code, Password + biometric

**MFA Implementation Example**:
```c
enum auth_factor {
    FACTOR_PASSWORD,
    FACTOR_TOKEN,
    FACTOR_BIOMETRIC
};

struct auth_session {
    int user_id;
    bool factors_verified[3];
    time_t session_start;
};

bool authenticate_user(struct auth_session* session, 
                       enum auth_factor factor, void* credential) {
    bool verified = false;
    
    switch (factor) {
        case FACTOR_PASSWORD:
            verified = verify_password(credential);
            break;
        case FACTOR_TOKEN:
            verified = verify_token(credential);
            break;
        case FACTOR_BIOMETRIC:
            verified = verify_biometric(credential);
            break;
    }
    
    if (verified) {
        session->factors_verified[factor] = true;
    }
    
    // Check if enough factors verified
    int verified_count = 0;
    for (int i = 0; i < 3; i++) {
        if (session->factors_verified[i]) verified_count++;
    }
    
    return verified_count >= 2;  // Require at least 2 factors
}
```

## Protection Mechanisms **IMP**

### Access Control **IMP**

#### Access Control Matrix **IMP**
- **Rows**: Subjects (users, processes)
- **Columns**: Objects (files, resources)
- **Cells**: Access rights (read, write, execute)

**Example Matrix**:
```
           File1    File2    Printer   Process1
User1      RW       R        -         Execute
User2      R        RWX      Print     -
User3      -        R        Print     Execute
Process1   RW       -        -         -
```

**Implementation Challenges**:
- **Large and sparse** matrix
- **Difficult to manage** directly
- **Two common implementations**: ACL and Capabilities

#### Access Control Lists (ACL) **IMP**
- **List of permissions** attached to each object
- **Specifies which users** can access object
- **Column-based** implementation of access matrix

**ACL Structure**:
```c
struct acl_entry {
    int user_id;
    int permissions;  // Bitmask: READ, WRITE, EXECUTE
    struct acl_entry* next;
};

struct file_acl {
    char* filename;
    struct acl_entry* entries;
};

// Check if user has permission
bool check_permission(struct file_acl* acl, int user_id, int permission) {
    struct acl_entry* entry = acl->entries;
    
    while (entry != NULL) {
        if (entry->user_id == user_id) {
            return (entry->permissions & permission) != 0;
        }
        entry = entry->next;
    }
    
    return false;  // User not in ACL
}
```

**UNIX File Permissions Example**:
```bash
-rw-r--r--  1 user1 staff  1024 Jan 15 10:30 file.txt
│││││││││
│││││││└└─ Others: read
││││││└──── Group: read
│││└└└───── Owner: read, write
││└────────── Special bits
│└─────────── File type (- = regular file)
```

**ACL Implementation**:
```c
// Set file permissions
int set_file_acl(const char* filename, int user_id, int permissions) {
    struct file_acl* acl = get_file_acl(filename);
    
    // Find or create entry for user
    struct acl_entry* entry = find_acl_entry(acl, user_id);
    if (entry == NULL) {
        entry = create_acl_entry(user_id);
        add_to_acl(acl, entry);
    }
    
    entry->permissions = permissions;
    return 0;
}

// Check file access
bool can_access_file(const char* filename, int user_id, int permission) {
    struct file_acl* acl = get_file_acl(filename);
    return check_permission(acl, user_id, permission);
}
```

#### Capability Lists **IMP**
- **List of objects** and permissions for each subject
- **Row-based** implementation of access matrix
- **Capabilities** are unforgeable tokens

**Capability Structure**:
```c
struct capability {
    int object_id;
    int permissions;
    unsigned char signature[32];  // Cryptographic signature
};

struct capability_list {
    int user_id;
    struct capability* capabilities;
    int count;
};

// Check if user has capability
bool has_capability(struct capability_list* list, int object_id, 
                    int permission) {
    for (int i = 0; i < list->count; i++) {
        struct capability* cap = &list->capabilities[i];
        
        // Verify capability signature
        if (!verify_capability_signature(cap)) {
            continue;
        }
        
        if (cap->object_id == object_id && 
            (cap->permissions & permission)) {
            return true;
        }
    }
    
    return false;
}
```

**ACL vs Capabilities**:

| Aspect | ACL | Capabilities |
|--------|-----|--------------|
| **Organization** | By object | By subject |
| **Revocation** | Easy | Difficult |
| **Delegation** | Difficult | Easy |
| **Overhead** | Check on each access | Carry capabilities |
| **Common in** | File systems | Distributed systems |

### Role-Based Access Control (RBAC) **IMP**

#### Concept
- **Permissions assigned to roles**
- **Users assigned to roles**
- **Simplifies management** of large systems

**RBAC Structure**:
```c
struct role {
    int role_id;
    char* role_name;
    int permissions;
};

struct user {
    int user_id;
    char* username;
    int* roles;  // Array of role IDs
    int role_count;
};

// Check if user has permission through roles
bool user_has_permission(struct user* user, int permission) {
    for (int i = 0; i < user->role_count; i++) {
        struct role* role = get_role(user->roles[i]);
        if (role->permissions & permission) {
            return true;
        }
    }
    return false;
}
```

**Example**:
```
Roles:
├── Admin: READ, WRITE, DELETE, EXECUTE
├── Developer: READ, WRITE, EXECUTE
├── Tester: READ, EXECUTE
└── Guest: READ

Users:
├── Alice → Admin
├── Bob → Developer, Tester
└── Charlie → Guest

Bob's permissions = Developer ∪ Tester
                  = {READ, WRITE, EXECUTE}
```

## Security Models **IMP**

### Bell-LaPadula Model **IMP**

#### Concept
- **Confidentiality-focused** model
- **Multi-level security** (Top Secret, Secret, Confidential, Unclassified)
- **Prevents information flow** from high to low security levels

#### Rules **IMP**

**Simple Security Property (No Read Up)**:
- **Subject cannot read** object at higher security level
- **Prevents unauthorized disclosure**

**Star Property (No Write Down)**:
- **Subject cannot write** to object at lower security level
- **Prevents information leakage**

**Example**:
```c
enum security_level {
    UNCLASSIFIED = 0,
    CONFIDENTIAL = 1,
    SECRET = 2,
    TOP_SECRET = 3
};

struct subject {
    int id;
    enum security_level clearance;
};

struct object {
    int id;
    enum security_level classification;
};

// Simple Security Property
bool can_read(struct subject* s, struct object* o) {
    return s->clearance >= o->classification;
}

// Star Property
bool can_write(struct subject* s, struct object* o) {
    return s->clearance <= o->classification;
}
```

**Scenario**:
```
Subject with SECRET clearance:
✓ Can read: UNCLASSIFIED, CONFIDENTIAL, SECRET
✗ Cannot read: TOP SECRET
✓ Can write: SECRET, TOP SECRET
✗ Cannot write: CONFIDENTIAL, UNCLASSIFIED
```

### Biba Model **IMP**

#### Concept
- **Integrity-focused** model
- **Prevents contamination** of high-integrity data
- **Dual of Bell-LaPadula**

#### Rules **IMP**

**Simple Integrity Property (No Read Down)**:
- **Subject cannot read** object at lower integrity level
- **Prevents contamination**

**Star Integrity Property (No Write Up)**:
- **Subject cannot write** to object at higher integrity level
- **Prevents unauthorized modification**

**Example**:
```c
enum integrity_level {
    LOW = 0,
    MEDIUM = 1,
    HIGH = 2,
    CRITICAL = 3
};

struct subject {
    int id;
    enum integrity_level level;
};

struct object {
    int id;
    enum integrity_level level;
};

// Simple Integrity Property
bool can_read(struct subject* s, struct object* o) {
    return s->level <= o->level;
}

// Star Integrity Property
bool can_write(struct subject* s, struct object* o) {
    return s->level >= o->level;
}
```

## Cryptography in OS **IMP**

### Encryption **IMP**

#### Symmetric Encryption
- **Same key** for encryption and decryption
- **Fast** but **key distribution** problem
- **Examples**: AES, DES, 3DES

```c
#include <openssl/aes.h>

void encrypt_data(unsigned char* plaintext, int plaintext_len,
                  unsigned char* key, unsigned char* ciphertext) {
    AES_KEY aes_key;
    AES_set_encrypt_key(key, 128, &aes_key);
    
    // Encrypt in blocks
    for (int i = 0; i < plaintext_len; i += AES_BLOCK_SIZE) {
        AES_encrypt(plaintext + i, ciphertext + i, &aes_key);
    }
}

void decrypt_data(unsigned char* ciphertext, int ciphertext_len,
                  unsigned char* key, unsigned char* plaintext) {
    AES_KEY aes_key;
    AES_set_decrypt_key(key, 128, &aes_key);
    
    // Decrypt in blocks
    for (int i = 0; i < ciphertext_len; i += AES_BLOCK_SIZE) {
        AES_decrypt(ciphertext + i, plaintext + i, &aes_key);
    }
}
```

#### Asymmetric Encryption **IMP**
- **Public key** for encryption, **private key** for decryption
- **Slower** but **solves key distribution**
- **Examples**: RSA, ECC

```c
#include <openssl/rsa.h>

// Generate key pair
RSA* generate_key_pair() {
    RSA* rsa = RSA_new();
    BIGNUM* e = BN_new();
    BN_set_word(e, RSA_F4);
    
    RSA_generate_key_ex(rsa, 2048, e, NULL);
    
    BN_free(e);
    return rsa;
}

// Encrypt with public key
int encrypt_with_public_key(RSA* rsa, unsigned char* plaintext, 
                            int plaintext_len, unsigned char* ciphertext) {
    return RSA_public_encrypt(plaintext_len, plaintext, ciphertext, 
                             rsa, RSA_PKCS1_OAEP_PADDING);
}

// Decrypt with private key
int decrypt_with_private_key(RSA* rsa, unsigned char* ciphertext,
                             int ciphertext_len, unsigned char* plaintext) {
    return RSA_private_decrypt(ciphertext_len, ciphertext, plaintext,
                              rsa, RSA_PKCS1_OAEP_PADDING);
}
```

### Digital Signatures **IMP**

#### Concept
- **Verify authenticity** and **integrity** of message
- **Sign with private key**, **verify with public key**
- **Non-repudiation**: Sender cannot deny sending

```c
#include <openssl/sha.h>
#include <openssl/rsa.h>

// Sign message
int sign_message(RSA* rsa, unsigned char* message, int message_len,
                 unsigned char* signature) {
    unsigned char hash[SHA256_DIGEST_LENGTH];
    
    // Hash the message
    SHA256(message, message_len, hash);
    
    // Sign the hash with private key
    unsigned int sig_len;
    return RSA_sign(NID_sha256, hash, SHA256_DIGEST_LENGTH,
                   signature, &sig_len, rsa);
}

// Verify signature
bool verify_signature(RSA* rsa, unsigned char* message, int message_len,
                      unsigned char* signature, int sig_len) {
    unsigned char hash[SHA256_DIGEST_LENGTH];
    
    // Hash the message
    SHA256(message, message_len, hash);
    
    // Verify signature with public key
    return RSA_verify(NID_sha256, hash, SHA256_DIGEST_LENGTH,
                     signature, sig_len, rsa) == 1;
}
```

## Key Interview Points **IMP**

### Security vs Protection **IMP**
- **Security**: External threats, authentication, encryption
- **Protection**: Internal access control, resource isolation
- **Security** is broader concept than **protection**

### Common Vulnerabilities **IMP**
- **Buffer overflow**: Write beyond buffer boundaries
- **SQL injection**: Malicious SQL in user input
- **Cross-site scripting (XSS)**: Inject scripts in web pages
- **Race conditions**: Time-of-check to time-of-use
- **Privilege escalation**: Gain higher privileges

### Defense in Depth **IMP**
- **Multiple layers** of security
- **No single point of failure**
- **Examples**: Firewall + IDS + Encryption + Access Control

### Common Interview Questions **IMP**
- CIA triad explanation
- Authentication factors and MFA
- ACL vs capability lists
- Bell-LaPadula vs Biba models
- Symmetric vs asymmetric encryption
- Digital signature purpose and process
- RBAC benefits and implementation
- Common security vulnerabilities
- Password hashing vs encryption
- Security best practices in OS design