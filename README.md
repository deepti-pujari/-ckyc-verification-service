# 🪪 Central KYC (CKYC) Verification Service

> Unified identity verification platform connecting **5+ internal systems and third-party KYC providers** — cutting verification turnaround from **2 days to under 10 minutes**.

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-OpenAPI_3.0-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![CKYC](https://img.shields.io/badge/CKYC-CERSAI_Registry-0066CC?style=flat-square)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)

---

## 📊 Impact at a Glance

| Metric | Before | After |
|---|---|---|
| Verification turnaround | **~2 days** | **< 10 minutes** |
| Systems unified | Siloed across 5+ | **Single API surface** |
| Manual touchpoints eliminated | High | **Near zero** |
| Third-party providers integrated | None | **Multiple (CERSAI + others)** |
| KYC data consistency | Fragmented | **Single source of truth** |

---

## 🏦 What is CKYC?

**Central KYC (CKYC)** is a Government of India initiative managed by **CERSAI (Central Registry of Securitisation Asset Reconstruction and Security Interest)** that establishes a centralised repository of KYC records for financial customers. Once a customer is KYC-verified and registered, their CKYC number can be used by any regulated financial entity — eliminating repeat document submissions across banks, insurers, and lenders.

This service acts as the **KYC orchestration layer** for Star Health — routing verification requests across internal onboarding systems and external CERSAI/third-party providers, resolving identity, and returning a unified verification result.

---

## 🏗️ Architecture Overview

```
  Policy Onboarding ──►  ┌──────────────────────────────────────────────┐
  Renewal Service   ──►  │       Central KYC Verification Service        │
  Agent Portal      ──►  │                                               │
  Claims Service    ──►  │  ┌─────────────────────────────────────────┐  │
  HR / Internal     ──►  │  │           REST API Layer                │  │
                         │  │  POST /kyc/verify   GET /kyc/{id}       │  │
                         │  └────────────────────┬────────────────────┘  │
                         │                       │                        │
                         │  ┌────────────────────▼────────────────────┐  │
                         │  │         KYC Orchestration Engine         │  │
                         │  │                                          │  │
                         │  │  1. Check internal KYC cache            │  │
                         │  │  2. Search CKYC number in CERSAI        │  │
                         │  │  3. Fall back to third-party providers  │  │
                         │  │  4. Consolidate + score result          │  │
                         │  │  5. Store verified record               │  │
                         │  └────────────────────┬────────────────────┘  │
                         └───────────────────────┼────────────────────────┘
                                                 │
           ┌─────────────────────────────────────┼──────────────────────────────┐
           │                                     │                              │
  ┌────────▼────────┐               ┌────────────▼──────────┐     ┌────────────▼──────┐
  │ CERSAI Registry  │               │  Third-Party Providers │     │  Internal Systems  │
  │ (CKYC Number     │               │  · Aadhaar eKYC        │     │  · Policy DB       │
  │  lookup/upload)  │               │  · PAN Verification    │     │  · Customer Master │
  └──────────────────┘               │  · Video KYC provider  │     │  · Agent Portal    │
                                     └────────────────────────┘     └────────────────────┘
```

---

## ✨ Key Features

- **Unified orchestration** — single API endpoint abstracts 5+ underlying systems; callers never manage provider routing
- **Intelligent fallback chain** — checks internal cache first, then CERSAI, then third-party providers in priority order; stops at first successful verification
- **2 days → 10 minutes** — eliminates manual document collection and inter-department handoffs via real-time API calls
- **CKYC number search and upload** — both lookup of existing records and registration of new KYC records with CERSAI
- **Idempotent verification requests** — safe to retry; duplicate submissions return the cached result without re-querying providers
- **Full Swagger/OpenAPI 3.0 documentation** — all endpoints, request schemas, error codes, and provider-specific response mappings documented
- **Audit trail** — every verification attempt logged with provider used, outcome, and timestamp for regulatory compliance

---

## 🗂️ Project Structure

```
ckyc-verification-service/
├── src/
│   └── main/
│       └── java/com/insurance/ckyc/
│           ├── controller/
│           │   └── KycController.java
│           ├── service/
│           │   ├── KycOrchestrationService.java
│           │   ├── CersaiGatewayService.java
│           │   └── ThirdPartyKycService.java
│           ├── client/
│           │   ├── CersaiClient.java
│           │   ├── AadhaarEkycClient.java
│           │   └── PanVerificationClient.java
│           ├── model/
│           │   ├── entity/
│           │   │   └── KycRecord.java
│           │   └── dto/
│           │       ├── KycVerifyRequest.java
│           │       ├── KycVerifyResponse.java
│           │       └── ProviderResult.java
│           ├── exception/
│           │   ├── KycVerificationException.java
│           │   └── GlobalExceptionHandler.java
│           └── config/
│               ├── KycProviderConfig.java
│               └── SwaggerConfig.java
├── src/main/resources/
│   └── application.properties.example
└── README.md
```

---

## 🔑 Core Components

### KYC Controller (stub)

```java
@RestController
@RequestMapping("/api/v1/kyc")
@Tag(name = "KYC Verification API", description = "Unified identity verification across CERSAI and third-party providers")
public class KycController {

    private final KycOrchestrationService orchestrationService;

    @PostMapping("/verify")
    @Operation(summary = "Submit a KYC verification request",
               description = "Runs the provider fallback chain and returns a consolidated result")
    public ResponseEntity<KycVerifyResponse> verify(
            @Valid @RequestBody KycVerifyRequest request) {
        return ResponseEntity.ok(orchestrationService.verify(request));
    }

    @GetMapping("/{kycId}")
    @Operation(summary = "Retrieve a completed KYC record by ID")
    public ResponseEntity<KycVerifyResponse> getKycRecord(@PathVariable String kycId) {
        return ResponseEntity.ok(orchestrationService.getRecord(kycId));
    }

    @GetMapping("/search")
    @Operation(summary = "Search KYC records by PAN, Aadhaar reference, or CKYC number")
    public ResponseEntity<KycVerifyResponse> search(
            @RequestParam(required = false) String pan,
            @RequestParam(required = false) String ckycNumber) {
        return ResponseEntity.ok(orchestrationService.search(pan, ckycNumber));
    }

    @PostMapping("/{kycId}/upload")
    @Operation(summary = "Upload a verified KYC record to the CERSAI registry")
    public ResponseEntity<UploadResponse> uploadToCersai(@PathVariable String kycId) {
        return ResponseEntity.ok(orchestrationService.uploadToCersai(kycId));
    }
}
```

### KYC Orchestration Engine (stub)

```java
@Service
@Slf4j
public class KycOrchestrationService {

    private final KycRecordRepository kycRepository;
    private final CersaiGatewayService cersaiService;
    private final ThirdPartyKycService thirdPartyService;
    private final AuditLogService auditLogService;

    public KycVerifyResponse verify(KycVerifyRequest request) {

        // Step 1 — Check internal cache (idempotency + speed)
        Optional<KycRecord> cached = kycRepository.findByPan(request.getPan());
        if (cached.isPresent() && cached.get().isVerified()) {
            log.info("KYC cache hit for PAN: {}***", request.getPan().substring(0, 3));
            return KycVerifyResponse.fromRecord(cached.get(), VerificationSource.CACHE);
        }

        // Step 2 — Search CERSAI registry by CKYC number or PAN
        Optional<ProviderResult> cersaiResult = cersaiService.search(request);
        if (cersaiResult.isPresent()) {
            return persist(request, cersaiResult.get(), VerificationSource.CERSAI);
        }

        // Step 3 — Fallback to third-party providers (Aadhaar eKYC, PAN, Video KYC)
        ProviderResult thirdPartyResult = thirdPartyService.verify(request);
        return persist(request, thirdPartyResult, VerificationSource.THIRD_PARTY);
    }

    private KycVerifyResponse persist(KycVerifyRequest req, ProviderResult result, VerificationSource source) {
        KycRecord record = KycRecord.builder()
                .pan(req.getPan())
                .ckycNumber(result.getCkycNumber())
                .status(result.isVerified() ? KycStatus.VERIFIED : KycStatus.FAILED)
                .verificationSource(source)
                .verifiedAt(Instant.now())
                .build();
        kycRepository.save(record);
        auditLogService.log("KYC_VERIFIED", record.getId(), source.name());
        return KycVerifyResponse.fromRecord(record, source);
    }
}
```

### CERSAI Gateway Client (stub)

```java
@Service
@Slf4j
public class CersaiGatewayService {

    private final RestTemplate restTemplate;
    private final KycProviderConfig config;

    public Optional<ProviderResult> search(KycVerifyRequest request) {
        try {
            CersaiSearchRequest payload = CersaiSearchRequest.builder()
                    .pan(request.getPan())
                    .dob(request.getDateOfBirth())
                    .name(request.getFullName())
                    .build();

            CersaiSearchResponse response = restTemplate.postForObject(
                    config.getCersai().getSearchUrl(),
                    payload,
                    CersaiSearchResponse.class
            );

            if (response != null && response.isFound()) {
                return Optional.of(ProviderResult.fromCersai(response));
            }
        } catch (RestClientException ex) {
            log.warn("CERSAI lookup failed, falling back to third-party: {}", ex.getMessage());
        }
        return Optional.empty();
    }
}
```

### Global Exception Handler (stub)

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(KycVerificationException.class)
    public ResponseEntity<ErrorResponse> handleKycException(KycVerificationException ex) {
        return ResponseEntity.status(HttpStatus.UNPROCESSABLE_ENTITY)
                .body(new ErrorResponse(ex.getCode(), ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        String message = ex.getBindingResult().getFieldErrors().stream()
                .map(e -> e.getField() + ": " + e.getDefaultMessage())
                .collect(Collectors.joining(", "));
        return ResponseEntity.badRequest().body(new ErrorResponse("VALIDATION_ERROR", message));
    }
}
```

---

## 🔁 Verification Fallback Chain

```
  Incoming KYC Request
         │
         ▼
  ┌─────────────────┐     HIT ──────────────────────────────► Return cached result
  │  Internal Cache  │                                         (< 1ms, zero provider call)
  └────────┬────────┘
           │ MISS
           ▼
  ┌─────────────────┐     FOUND ─────────────────────────────► Persist + return
  │  CERSAI Registry │                                         (existing CKYC number)
  └────────┬────────┘
           │ NOT FOUND
           ▼
  ┌─────────────────────────────────────────┐
  │         Third-Party Provider Chain       │
  │                                         │
  │  1. Aadhaar eKYC  ──► success? return  │
  │  2. PAN verify    ──► success? return  │
  │  3. Video KYC     ──► success? return  │
  │  4. All fail      ──► KYC_FAILED       │
  └─────────────────────────────────────────┘
```

The fallback chain ensures the **fastest available source is always tried first** — internal cache is nearly instant, CERSAI lookup takes seconds, third-party flows take up to a few minutes. The worst-case path (all three) still resolves in under 10 minutes, down from a 2-day manual process.

---

## ⚙️ Configuration

```properties
# Server
server.port=8083

# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/kyc_db
spring.datasource.username=YOUR_DB_USER
spring.datasource.password=YOUR_DB_PASSWORD

# CERSAI Gateway
kyc.provider.cersai.search-url=https://api.cersai.org.in/kyc/search
kyc.provider.cersai.upload-url=https://api.cersai.org.in/kyc/upload
kyc.provider.cersai.api-key=YOUR_CERSAI_API_KEY

# Third-party providers
kyc.provider.aadhaar.base-url=https://api.aadhaar-provider.in
kyc.provider.pan.base-url=https://api.pan-provider.in

# Timeouts (ms)
kyc.provider.connect-timeout=5000
kyc.provider.read-timeout=30000

# Logging — never log PII
logging.level.com.insurance.ckyc=INFO
```

---

## 🚀 Running Locally

**Prerequisites:** Java 17+, PostgreSQL 14+

```bash
# 1. Clone the repo
git clone https://github.com/deepti-pujari/ckyc-verification-service.git
cd ckyc-verification-service

# 2. Configure
cp application.properties.example src/main/resources/application.properties

# 3. Build & run
./mvnw spring-boot:run
```

API docs: `http://localhost:8083/swagger-ui.html`

> **Note:** CERSAI and third-party provider calls require valid sandbox credentials. Stub responses are returned in local profile when provider keys are absent.

---

## 📄 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/kyc/verify` | Submit verification request (runs fallback chain) |
| `GET` | `/api/v1/kyc/{kycId}` | Retrieve completed KYC record |
| `GET` | `/api/v1/kyc/search` | Search by PAN or CKYC number |
| `POST` | `/api/v1/kyc/{kycId}/upload` | Upload verified record to CERSAI |
| `GET` | `/api/v1/kyc/{kycId}/status` | Get current verification status |

---

## 🧪 Testing

```bash
./mvnw test       # Unit + integration tests
./mvnw verify     # With coverage report
```

Provider gateway calls are stubbed with WireMock in tests. Coverage includes orchestration logic, all fallback paths, idempotency behaviour, and exception handler responses.

---

## 👩‍💻 Author

**Deepti Pujari** — Java Software Development Engineer  
[LinkedIn](https://linkedin.com/in/deepti-pujari) · [GitHub](https://github.com/deepti-pujari) · [deeptipujari02@gmail.com](mailto:deeptipujari02@gmail.com)

---

> *This repository contains sanitized code stubs and documentation. Production source code is proprietary to Star Health & Allied Insurance Co. Ltd.*
