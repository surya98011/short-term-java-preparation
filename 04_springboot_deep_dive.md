# 🍃 Spring Boot Deep Dive — Interview Guide with Code & Diagrams

> **For**: Senior Java Backend Developer (7+ yrs)  
> **Focus**: Architecture, Annotations, Real-World Patterns, Payment Domain Code

---

# 📌 Section 1: Spring Boot Core Concepts

---

## Q1. How does Spring Boot Auto-Configuration work?

**What happens when you add `spring-boot-starter-data-jpa`?**

```
You add dependency → Spring Boot detects it on classpath  
→ @EnableAutoConfiguration kicks in  
→ Checks META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports  
→ Conditionally creates beans (@ConditionalOnClass, @ConditionalOnMissingBean)  
→ DataSource, EntityManagerFactory, TransactionManager auto-created!
```

```
┌────────────────────────────────────────────────────┐
│              @SpringBootApplication                │
│  ┌──────────────────────────────────────────────┐  │
│  │ @EnableAutoConfiguration                     │  │
│  │  └─▶ Scans spring.factories /                │  │
│  │      AutoConfiguration.imports               │  │
│  │      └─▶ @ConditionalOnClass(DataSource)     │  │
│  │          └─▶ Creates DataSource bean          │  │
│  │      └─▶ @ConditionalOnClass(KafkaTemplate)  │  │
│  │          └─▶ Creates KafkaTemplate bean       │  │
│  ├──────────────────────────────────────────────┤  │
│  │ @ComponentScan                               │  │
│  │  └─▶ Scans current package + sub-packages   │  │
│  │      for @Component, @Service, @Repository   │  │
│  ├──────────────────────────────────────────────┤  │
│  │ @Configuration                               │  │
│  │  └─▶ This class itself is a config class     │  │
│  └──────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────┘
```

**Custom Auto-Configuration Example:**
```java
@Configuration
@ConditionalOnClass(KafkaTemplate.class)
@ConditionalOnProperty(name = "app.kafka.enabled", havingValue = "true")
public class KafkaAutoConfig {

    @Bean
    @ConditionalOnMissingBean
    public KafkaTemplate<String, String> kafkaTemplate(ProducerFactory<String, String> pf) {
        return new KafkaTemplate<>(pf);
    }
}
```

---

## Q2. Spring Bean Lifecycle — Complete Flow

```
┌──────────────────────────────────────────────────────────────────────┐
│                     SPRING BEAN LIFECYCLE                             │
│                                                                      │
│  1. Instantiation          → new MyService()                         │
│       ▼                                                              │
│  2. Populate Properties    → @Autowired dependency injection         │
│       ▼                                                              │
│  3. BeanNameAware          → setBeanName("myService")                │
│       ▼                                                              │
│  4. ApplicationContextAware→ setApplicationContext(ctx)              │
│       ▼                                                              │
│  5. @PostConstruct         → init() method runs                      │
│       ▼                                                              │
│  6. InitializingBean       → afterPropertiesSet()                    │
│       ▼                                                              │
│  7. Custom init-method     → @Bean(initMethod="init")                │
│       ▼                                                              │
│  ════ BEAN IS READY FOR USE ════                                    │
│       ▼                                                              │
│  8. @PreDestroy            → cleanup() method runs                   │
│       ▼                                                              │
│  9. DisposableBean         → destroy()                               │
│       ▼                                                              │
│  10. Custom destroy-method → @Bean(destroyMethod="cleanup")          │
└──────────────────────────────────────────────────────────────────────┘
```

**Practical Example — Connection Pool Initialization:**
```java
@Service
public class PaymentGatewayService {

    private HttpClient httpClient;

    @Autowired
    private PaymentConfig config;

    @PostConstruct
    public void init() {
        // Runs AFTER all dependencies are injected
        this.httpClient = HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(config.getTimeoutSeconds()))
                .build();
        log.info("PaymentGateway initialized with timeout: {}s", config.getTimeoutSeconds());
    }

    @PreDestroy
    public void cleanup() {
        log.info("Shutting down PaymentGateway connections...");
        // Close resources
    }
}
```

---

## Q3. Bean Scopes

| Scope | Description | Use Case |
|---|---|---|
| `singleton` | ONE instance per Spring container (DEFAULT) | Services, Repositories |
| `prototype` | NEW instance every time requested | Builder objects, non-threadsafe objects |
| `request` | ONE instance per HTTP request | Request-level data |
| `session` | ONE instance per HTTP session | User session data |

```java
@Service
@Scope("singleton")  // Default — usually omitted
public class PaymentService { }

@Component
@Scope("prototype")
public class PaymentRequestBuilder { }

// ⚠️ GOTCHA: Injecting prototype into singleton
@Service
public class OrderService {

    // ❌ WRONG — same instance reused (prototype ignored!)
    @Autowired
    private PaymentRequestBuilder builder;

    // ✅ CORRECT — use ObjectFactory or Provider
    @Autowired
    private ObjectFactory<PaymentRequestBuilder> builderFactory;

    public void process() {
        PaymentRequestBuilder builder = builderFactory.getObject(); // new instance each time
    }
}
```

---

## Q4. Dependency Injection — Constructor vs Field vs Setter

```java
// ✅ BEST PRACTICE: Constructor Injection
@Service
public class PaymentService {

    private final PaymentRepository repository;
    private final KafkaTemplate<String, String> kafka;
    private final PaymentValidator validator;

    // Spring auto-detects single constructor — @Autowired optional
    public PaymentService(PaymentRepository repository,
                          KafkaTemplate<String, String> kafka,
                          PaymentValidator validator) {
        this.repository = repository;
        this.kafka = kafka;
        this.validator = validator;
    }
}
```

**Why Constructor Injection is best:**
1. Fields can be `final` → immutable → thread-safe
2. Required dependencies are enforced at compile time
3. Easy to unit test (pass mocks in constructor)
4. No reflection needed

```java
// ❌ AVOID: Field Injection
@Service
public class PaymentService {
    @Autowired  // hard to test, hidden dependencies
    private PaymentRepository repository;
}
```

---

## Q5. Profiles — environment-specific configuration

```properties
# application.properties (default)
spring.application.name=payment-service

# application-dev.properties
spring.datasource.url=jdbc:h2:mem:devdb
logging.level.root=DEBUG

# application-prod.properties
spring.datasource.url=jdbc:postgresql://prod-db:5432/payments
logging.level.root=INFO
```

```java
@Configuration
@Profile("prod")
public class ProdSecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        // strict security for production
    }
}

@Configuration
@Profile("dev")
public class DevSecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        // relaxed security for development
    }
}
```

**Activate profile:**
```bash
java -jar app.jar --spring.profiles.active=prod
# or
SPRING_PROFILES_ACTIVE=prod java -jar app.jar
```

---

# 📌 Section 2: Spring Boot Web Layer

---

## Q6. Complete REST Controller with Best Practices

```java
@RestController
@RequestMapping("/api/v1/payments")
@Validated
@Slf4j
public class PaymentController {

    private final PaymentService paymentService;

    public PaymentController(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    // CREATE
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public PaymentResponse createPayment(@Valid @RequestBody PaymentRequest request) {
        log.info("Creating payment for amount: {}", request.amount());
        return paymentService.createPayment(request);
    }

    // READ by ID
    @GetMapping("/{id}")
    public PaymentResponse getPayment(@PathVariable UUID id) {
        return paymentService.getById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Payment", id));
    }

    // READ with pagination + filtering
    @GetMapping
    public Page<PaymentResponse> searchPayments(
            @RequestParam(required = false) String status,
            @RequestParam(required = false) String merchantId,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(defaultValue = "createdAt,desc") String[] sort) {

        Pageable pageable = PageRequest.of(page, size, Sort.by(parseSortOrders(sort)));
        return paymentService.search(status, merchantId, pageable);
    }

    // UPDATE
    @PutMapping("/{id}")
    public PaymentResponse updatePayment(@PathVariable UUID id,
                                          @Valid @RequestBody PaymentUpdateRequest request) {
        return paymentService.update(id, request);
    }

    // REFUND (domain action — not a generic CRUD)
    @PostMapping("/{id}/refund")
    public PaymentResponse refundPayment(@PathVariable UUID id,
                                          @Valid @RequestBody RefundRequest request) {
        return paymentService.refund(id, request);
    }

    // DELETE (soft delete in payment systems)
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void cancelPayment(@PathVariable UUID id) {
        paymentService.cancel(id);
    }
}
```

---

## Q7. Request Validation with Bean Validation

```java
// DTO with validation
public record PaymentRequest(

    @NotNull(message = "Amount is required")
    @Positive(message = "Amount must be positive")
    @Digits(integer = 10, fraction = 2, message = "Invalid amount format")
    BigDecimal amount,

    @NotBlank(message = "Currency is required")
    @Size(min = 3, max = 3, message = "Currency must be 3-letter ISO code")
    String currency,

    @NotBlank(message = "Merchant ID is required")
    String merchantId,

    @NotNull(message = "Payment method is required")
    PaymentMethod paymentMethod,

    @Email(message = "Invalid email format")
    String customerEmail,

    @Pattern(regexp = "^\\+?[1-9]\\d{1,14}$", message = "Invalid phone number")
    String customerPhone
) {}

// Custom Validator
@Documented
@Constraint(validatedBy = ValidCurrencyValidator.class)
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidCurrency {
    String message() default "Invalid currency code";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class ValidCurrencyValidator implements ConstraintValidator<ValidCurrency, String> {
    private static final Set<String> VALID = Set.of("INR", "USD", "EUR", "GBP");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value != null && VALID.contains(value.toUpperCase());
    }
}
```

---

## Q8. Global Exception Handling — Production-Grade

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    // 1. Validation errors (400)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        List<FieldError> fieldErrors = ex.getBindingResult().getFieldErrors().stream()
                .map(e -> new FieldError(e.getField(), e.getDefaultMessage()))
                .toList();

        ErrorResponse error = new ErrorResponse(
                HttpStatus.BAD_REQUEST.value(),
                "Validation failed",
                fieldErrors,
                Instant.now()
        );
        return ResponseEntity.badRequest().body(error);
    }

    // 2. Resource not found (404)
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        ErrorResponse error = new ErrorResponse(
                HttpStatus.NOT_FOUND.value(),
                ex.getMessage(),
                null,
                Instant.now()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }

    // 3. Business logic errors (422)
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusiness(BusinessException ex) {
        log.warn("Business error: {}", ex.getMessage());
        ErrorResponse error = new ErrorResponse(
                HttpStatus.UNPROCESSABLE_ENTITY.value(),
                ex.getMessage(),
                null,
                Instant.now()
        );
        return ResponseEntity.unprocessableEntity().body(error);
    }

    // 4. Duplicate resource (409)
    @ExceptionHandler(DuplicateResourceException.class)
    public ResponseEntity<ErrorResponse> handleDuplicate(DuplicateResourceException ex) {
        ErrorResponse error = new ErrorResponse(
                HttpStatus.CONFLICT.value(),
                ex.getMessage(),
                null,
                Instant.now()
        );
        return ResponseEntity.status(HttpStatus.CONFLICT).body(error);
    }

    // 5. Catch-all (500)
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneral(Exception ex) {
        log.error("Unexpected error", ex);
        ErrorResponse error = new ErrorResponse(
                HttpStatus.INTERNAL_SERVER_ERROR.value(),
                "An unexpected error occurred",  // don't expose internal details!
                null,
                Instant.now()
        );
        return ResponseEntity.internalServerError().body(error);
    }

    // Response DTOs
    public record ErrorResponse(int status, String message,
                                 List<FieldError> errors, Instant timestamp) {}
    public record FieldError(String field, String message) {}
}
```

---

# 📌 Section 3: Spring Data JPA

---

## Q9. Entity Design — Payment Domain

```java
@Entity
@Table(name = "payments",
    indexes = {
        @Index(name = "idx_merchant_id", columnList = "merchantId"),
        @Index(name = "idx_status", columnList = "status"),
        @Index(name = "idx_created_at", columnList = "createdAt")
    })
@EntityListeners(AuditingEntityListener.class)
public class Payment {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)  // Java 21 + Hibernate 6
    private UUID id;

    @Column(nullable = false, unique = true)
    private String transactionId;

    @Column(nullable = false, precision = 15, scale = 2)
    private BigDecimal amount;

    @Column(nullable = false, length = 3)
    private String currency;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private PaymentStatus status;

    @Column(nullable = false)
    private String merchantId;

    @Embedded
    private CustomerInfo customerInfo;

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;

    @Version  // Optimistic locking
    private Long version;
}

@Embeddable
public record CustomerInfo(
    String email,
    String phone,
    String name
) {}

public enum PaymentStatus {
    PENDING, PROCESSING, SUCCESS, FAILED, REFUNDED, CANCELLED
}
```

```
┌─────────────── payments table ──────────────────────┐
│ id (UUID PK)                                        │
│ transaction_id (VARCHAR UNIQUE)                     │
│ amount (DECIMAL 15,2)                               │
│ currency (VARCHAR 3)                                │
│ status (VARCHAR 20)                                 │
│ merchant_id (VARCHAR — indexed)                     │
│ customer_email, customer_phone, customer_name       │
│ created_at (TIMESTAMP — indexed)                    │
│ updated_at (TIMESTAMP)                              │
│ version (BIGINT — optimistic lock)                  │
└─────────────────────────────────────────────────────┘
```

---

## Q10. Repository Pattern — Custom Queries

```java
public interface PaymentRepository extends JpaRepository<Payment, UUID> {

    // Derived query — Spring generates SQL from method name
    List<Payment> findByMerchantIdAndStatus(String merchantId, PaymentStatus status);

    // JPQL
    @Query("SELECT p FROM Payment p WHERE p.amount > :minAmount AND p.status = :status")
    Page<Payment> findHighValuePayments(@Param("minAmount") BigDecimal minAmount,
                                         @Param("status") PaymentStatus status,
                                         Pageable pageable);

    // Native SQL
    @Query(value = """
        SELECT merchant_id, 
               SUM(amount) as total_amount, 
               COUNT(*) as transaction_count
        FROM payments 
        WHERE status = 'SUCCESS' 
          AND created_at >= :startDate
        GROUP BY merchant_id
        ORDER BY total_amount DESC
        """, nativeQuery = true)
    List<Object[]> getMerchantSummary(@Param("startDate") LocalDateTime startDate);

    // Exists check (faster than count)
    boolean existsByTransactionId(String transactionId);

    // Modifying query
    @Modifying
    @Query("UPDATE Payment p SET p.status = :status WHERE p.id = :id")
    int updateStatus(@Param("id") UUID id, @Param("status") PaymentStatus status);
}
```

---

## Q11. JPA Specification — Dynamic Queries (like your InventoryService!)

```java
public class PaymentSpecification {

    public static Specification<Payment> withFilters(Map<String, String> filters) {
        return (root, query, cb) -> {
            List<Predicate> predicates = new ArrayList<>();

            filters.forEach((key, value) -> {
                switch (key) {
                    case "status" -> predicates.add(
                        cb.equal(root.get("status"), PaymentStatus.valueOf(value)));
                    case "merchantId" -> predicates.add(
                        cb.equal(root.get("merchantId"), value));
                    case "minAmount" -> predicates.add(
                        cb.greaterThanOrEqualTo(root.get("amount"), new BigDecimal(value)));
                    case "maxAmount" -> predicates.add(
                        cb.lessThanOrEqualTo(root.get("amount"), new BigDecimal(value)));
                    case "fromDate" -> predicates.add(
                        cb.greaterThanOrEqualTo(root.get("createdAt"),
                            LocalDateTime.parse(value)));
                    case "currency" -> predicates.add(
                        cb.equal(root.get("currency"), value.toUpperCase()));
                }
            });

            return cb.and(predicates.toArray(new Predicate[0]));
        };
    }
}

// Usage in Service
@Service
@Transactional(readOnly = true)
public class PaymentService {

    private final PaymentRepository repository;

    public Page<Payment> search(Map<String, String> filters, Pageable pageable) {
        Specification<Payment> spec = PaymentSpecification.withFilters(filters);
        return repository.findAll(spec, pageable);
    }
}
```

---

## Q12. N+1 Problem and Solutions

```java
// ❌ N+1 PROBLEM
@Entity
public class Order {
    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
    private List<OrderItem> items; // lazy-loaded
}

// This triggers 1 query for orders + N queries for items
List<Order> orders = orderRepository.findAll();
orders.forEach(o -> o.getItems().size()); // N additional queries!

// ✅ SOLUTION 1: JOIN FETCH (JPQL)
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.status = :status")
List<Order> findWithItems(@Param("status") String status);

// ✅ SOLUTION 2: @EntityGraph
@EntityGraph(attributePaths = {"items"})
List<Order> findByStatus(String status);

// ✅ SOLUTION 3: Batch Size (application.yml)
// spring.jpa.properties.hibernate.default_batch_fetch_size=20
```

```
N+1 Problem:
  Query 1: SELECT * FROM orders                    → 100 orders
  Query 2: SELECT * FROM items WHERE order_id = 1  ─┐
  Query 3: SELECT * FROM items WHERE order_id = 2   │ 100 MORE
  ...                                                │ queries!
  Query 101: SELECT * FROM items WHERE order_id = 100┘

JOIN FETCH:
  Query 1: SELECT o.*, i.* FROM orders o             → 1 query
           JOIN items i ON o.id = i.order_id            DONE!
```

---

# 📌 Section 4: Spring Boot Transaction Management

---

## Q13. @Transactional Deep Dive

```java
@Service
@Slf4j
public class PaymentService {

    private final PaymentRepository paymentRepo;
    private final LedgerService ledgerService;
    private final KafkaTemplate<String, String> kafka;

    // ✅ Correct: Transactional at service method level
    @Transactional
    public PaymentResponse processPayment(PaymentRequest request) {
        // 1. Create payment record
        Payment payment = Payment.builder()
                .transactionId(UUID.randomUUID().toString())
                .amount(request.amount())
                .status(PaymentStatus.PENDING)
                .build();
        paymentRepo.save(payment);

        // 2. Call external payment gateway
        GatewayResponse response = paymentGateway.charge(request);

        // 3. Update payment status
        payment.setStatus(response.isSuccess() ?
                PaymentStatus.SUCCESS : PaymentStatus.FAILED);
        paymentRepo.save(payment);

        // 4. Update ledger (same transaction)
        ledgerService.recordTransaction(payment);

        // 5. Publish event (AFTER transaction commits)
        // ⚠️ See TransactionSynchronization below

        return toResponse(payment);
    }

    // Read-only optimization
    @Transactional(readOnly = true)
    public Page<PaymentResponse> findAll(Pageable pageable) {
        return paymentRepo.findAll(pageable).map(this::toResponse);
    }
}
```

**Propagation Levels:**

| Propagation | Behavior |
|---|---|
| `REQUIRED` (default) | Join existing txn, or create new |
| `REQUIRES_NEW` | Always create new txn (suspend existing) |
| `NESTED` | Create savepoint within existing txn |
| `SUPPORTS` | Join existing txn, or run without |
| `NOT_SUPPORTED` | Always run without txn |
| `MANDATORY` | Must have existing txn, else throw |
| `NEVER` | Must NOT have existing txn, else throw |

**Critical Real-World Pattern — Audit Log with REQUIRES_NEW:**
```java
@Service
public class AuditService {

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logAudit(String action, String details) {
        // This runs in its OWN transaction
        // Even if the calling transaction rolls back,
        // the audit log is STILL saved!
        auditRepo.save(new AuditLog(action, details, Instant.now()));
    }
}
```

---

## Q14. @Transactional Pitfalls — Self-Invocation

```java
@Service
public class PaymentService {

    // ❌ THIS WILL NOT BE TRANSACTIONAL!
    public void processAll(List<PaymentRequest> requests) {
        for (var req : requests) {
            processOne(req); // self-invocation — bypasses proxy!
        }
    }

    @Transactional
    public void processOne(PaymentRequest req) {
        // intended to be transactional, but NOT when called from above
    }
}
```

**Why?** Spring AOP creates a proxy. Self-invocation (`this.processOne()`) bypasses the proxy.

```
External caller → Proxy → @Transactional → Actual method ✅
Self-invocation → this.method() → Actual method ❌ (no proxy)
```

**Fix:**
```java
// Option 1: Inject self
@Autowired @Lazy
private PaymentService self;

public void processAll(List<PaymentRequest> requests) {
    requests.forEach(req -> self.processOne(req)); // goes through proxy
}

// Option 2: Extract to another service
```

---

# 📌 Section 5: Spring Boot with Kafka

---

## Q15. Kafka Producer — Payment Event

```java
@Service
@Slf4j
public class PaymentEventProducer {

    private final KafkaTemplate<String, PaymentEvent> kafkaTemplate;

    @Value("${app.kafka.topic.payment-events}")
    private String topic;

    public CompletableFuture<SendResult<String, PaymentEvent>> publishEvent(PaymentEvent event) {
        log.info("Publishing payment event: txnId={}, status={}",
                event.transactionId(), event.status());

        return kafkaTemplate.send(topic, event.transactionId(), event)
                .whenComplete((result, ex) -> {
                    if (ex != null) {
                        log.error("Failed to publish event: {}", event.transactionId(), ex);
                    } else {
                        log.info("Event published to partition={}, offset={}",
                                result.getRecordMetadata().partition(),
                                result.getRecordMetadata().offset());
                    }
                });
    }
}

// Publish AFTER transaction commits (critical for consistency)
@Service
public class PaymentService {

    @Transactional
    public PaymentResponse processPayment(PaymentRequest request) {
        Payment payment = createPayment(request);

        // Register callback to publish Kafka event AFTER commit
        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    eventProducer.publishEvent(toEvent(payment));
                }
            }
        );

        return toResponse(payment);
    }
}
```

---

## Q16. Kafka Consumer — with Retry and Dead Letter Topic

```java
@Service
@Slf4j
public class PaymentEventConsumer {

    @KafkaListener(
        topics = "${app.kafka.topic.payment-events}",
        groupId = "payment-processor",
        containerFactory = "kafkaListenerContainerFactory"
    )
    @RetryableTopic(
        attempts = "3",
        backoff = @Backoff(delay = 1000, multiplier = 2),
        dltStrategy = DltStrategy.FAIL_ON_ERROR
    )
    public void consumePaymentEvent(PaymentEvent event,
                                     @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
                                     @Header(KafkaHeaders.OFFSET) long offset) {
        log.info("Received event: txnId={}, partition={}, offset={}",
                event.transactionId(), partition, offset);

        // Process the event
        reconciliationService.reconcile(event);
    }

    @DltHandler
    public void handleDlt(PaymentEvent event) {
        log.error("DLT: Failed to process event after retries: txnId={}",
                event.transactionId());
        alertService.sendAlert("Payment processing failed", event);
    }
}
```

```
┌──────────────┐     ┌──────────────────────────────────┐
│   Producer   │────▶│  payment-events topic             │
└──────────────┘     │  ┌────┐ ┌────┐ ┌────┐            │
                     │  │ P0 │ │ P1 │ │ P2 │  (3 parts) │
                     │  └──┬─┘ └──┬─┘ └──┬─┘            │
                     └─────┼─────┼──────┼───────────────┘
                           │     │      │
                     ┌─────▼─────▼──────▼───────────────┐
                     │  Consumer Group: payment-processor │
                     │  ┌────────┐ ┌────────┐ ┌────────┐│
                     │  │Consumer│ │Consumer│ │Consumer││
                     │  │   1   │ │   2   │ │   3   ││
                     │  └───┬────┘ └───┬────┘ └───┬────┘│
                     └──────┼──────────┼──────────┼─────┘
                            │ Fails 3x │          │
                     ┌──────▼──────────┐          │
                     │ Dead Letter     │          │
                     │ Topic (DLT)     │          │
                     └─────────────────┘          │
```

---

## Q17. Kafka Configuration — Production-Ready

```java
@Configuration
public class KafkaConfig {

    @Bean
    public ProducerFactory<String, PaymentEvent> producerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        props.put(ProducerConfig.ACKS_CONFIG, "all");           // wait for all replicas
        props.put(ProducerConfig.RETRIES_CONFIG, 3);
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true); // exactly-once
        return new DefaultKafkaProducerFactory<>(props);
    }

    @Bean
    public ConsumerFactory<String, PaymentEvent> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka:9092");
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "payment-processor");
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false); // manual commit
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        return new DefaultKafkaConsumerFactory<>(props);
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, PaymentEvent>
            kafkaListenerContainerFactory() {
        var factory = new ConcurrentKafkaListenerContainerFactory<String, PaymentEvent>();
        factory.setConsumerFactory(consumerFactory());
        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.RECORD);
        factory.setConcurrency(3); // 3 consumer threads
        return factory;
    }
}
```

---

# 📌 Section 6: Spring Security

---

## Q18. JWT Authentication — Complete Implementation

```java
// 1. JWT Utility
@Component
public class JwtTokenProvider {

    @Value("${app.jwt.secret}")
    private String secret;

    @Value("${app.jwt.expiration-ms}")
    private long expirationMs;

    public String generateToken(String username, List<String> roles) {
        return Jwts.builder()
                .subject(username)
                .claim("roles", roles)
                .issuedAt(new Date())
                .expiration(new Date(System.currentTimeMillis() + expirationMs))
                .signWith(getSigningKey())
                .compact();
    }

    public String getUsernameFromToken(String token) {
        return Jwts.parser()
                .verifyWith(getSigningKey())
                .build()
                .parseSignedClaims(token)
                .getPayload()
                .getSubject();
    }

    public boolean validateToken(String token) {
        try {
            Jwts.parser().verifyWith(getSigningKey()).build()
                .parseSignedClaims(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }

    private SecretKey getSigningKey() {
        return Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
    }
}

// 2. JWT Filter
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtTokenProvider jwtProvider;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain chain) throws ServletException, IOException {
        String header = request.getHeader("Authorization");

        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);
            if (jwtProvider.validateToken(token)) {
                String username = jwtProvider.getUsernameFromToken(token);
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);
                var auth = new UsernamePasswordAuthenticationToken(
                        userDetails, null, userDetails.getAuthorities());
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        }

        chain.doFilter(request, response);
    }
}

// 3. Security Configuration
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtFilter;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(csrf -> csrf.disable())
                .sessionManagement(sm -> sm.sessionCreationPolicy(STATELESS))
                .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/api/v1/auth/**").permitAll()
                    .requestMatchers("/actuator/health").permitAll()
                    .requestMatchers(HttpMethod.GET, "/api/v1/payments/**").hasAnyRole("USER", "ADMIN")
                    .requestMatchers(HttpMethod.POST, "/api/v1/payments/**").hasRole("ADMIN")
                    .anyRequest().authenticated()
                )
                .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
                .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

```
┌─────── HTTP Request ──────┐
│ Authorization: Bearer xxx │
└────────────┬──────────────┘
             ▼
┌────── JWT Filter ─────────┐
│ 1. Extract token          │
│ 2. Validate signature     │
│ 3. Extract username       │
│ 4. Load UserDetails       │
│ 5. Set Authentication     │
└────────────┬──────────────┘
             ▼
┌── Authorization Check ────┐
│ Does user have the        │
│ required role?             │
│ GET → USER or ADMIN       │
│ POST → ADMIN only         │
└────────────┬──────────────┘
             ▼
┌── Controller Method ──────┐
│ Process request            │
└───────────────────────────┘
```

---

# 📌 Section 7: Actuator & Monitoring

---

## Q19. Spring Boot Actuator — Production Config

```yaml
# application-prod.yml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
      base-path: /actuator
  endpoint:
    health:
      show-details: when_authorized
      probes:
        enabled: true  # K8s liveness/readiness probes
  metrics:
    tags:
      application: ${spring.application.name}
```

**Custom Health Indicator:**
```java
@Component
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGateway gateway;

    @Override
    public Health health() {
        try {
            boolean reachable = gateway.ping();
            if (reachable) {
                return Health.up()
                        .withDetail("gateway", "reachable")
                        .withDetail("latency", "45ms")
                        .build();
            }
            return Health.down()
                    .withDetail("gateway", "unreachable")
                    .build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

---

## Q20. Custom Metrics with Micrometer

```java
@Service
@Slf4j
public class PaymentService {

    private final Counter paymentSuccessCounter;
    private final Counter paymentFailureCounter;
    private final Timer paymentProcessingTimer;

    public PaymentService(MeterRegistry registry) {
        this.paymentSuccessCounter = Counter.builder("payment.processed")
                .tag("status", "success")
                .description("Number of successful payments")
                .register(registry);

        this.paymentFailureCounter = Counter.builder("payment.processed")
                .tag("status", "failed")
                .description("Number of failed payments")
                .register(registry);

        this.paymentProcessingTimer = Timer.builder("payment.processing.time")
                .description("Payment processing duration")
                .register(registry);
    }

    @Transactional
    public PaymentResponse processPayment(PaymentRequest request) {
        return paymentProcessingTimer.record(() -> {
            try {
                PaymentResponse response = doProcess(request);
                paymentSuccessCounter.increment();
                return response;
            } catch (Exception e) {
                paymentFailureCounter.increment();
                throw e;
            }
        });
    }
}
```

---

# 📌 Section 8: Testing

## Q21. Unit Test with Mockito

```java
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {

    @Mock
    private PaymentRepository paymentRepo;

    @Mock
    private KafkaTemplate<String, PaymentEvent> kafkaTemplate;

    @InjectMocks
    private PaymentService paymentService;

    @Test
    void shouldCreatePaymentSuccessfully() {
        // Given
        PaymentRequest request = new PaymentRequest(
                new BigDecimal("500.00"), "INR", "merchant-1",
                PaymentMethod.UPI, "user@test.com", "+911234567890");

        Payment savedPayment = Payment.builder()
                .id(UUID.randomUUID())
                .transactionId("txn-123")
                .amount(request.amount())
                .status(PaymentStatus.PENDING)
                .build();

        when(paymentRepo.save(any(Payment.class))).thenReturn(savedPayment);

        // When
        PaymentResponse response = paymentService.createPayment(request);

        // Then
        assertNotNull(response);
        assertEquals("txn-123", response.transactionId());
        assertEquals(PaymentStatus.PENDING, response.status());
        verify(paymentRepo, times(1)).save(any(Payment.class));
    }

    @Test
    void shouldThrowWhenPaymentNotFound() {
        UUID id = UUID.randomUUID();
        when(paymentRepo.findById(id)).thenReturn(Optional.empty());

        assertThrows(ResourceNotFoundException.class, () ->
                paymentService.getById(id));
    }
}
```

---

## Q22. Integration Test with @SpringBootTest

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
@ActiveProfiles("test")
class PaymentIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Container
    static KafkaContainer kafka = new KafkaContainer(
            DockerImageName.parse("confluentinc/cp-kafka:7.5.0"));

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
    }

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void shouldCreateAndRetrievePayment() {
        // Create
        PaymentRequest request = new PaymentRequest(
                new BigDecimal("1500.00"), "INR", "m-1",
                PaymentMethod.UPI, "test@test.com", "+911234567890");

        ResponseEntity<PaymentResponse> createResp = restTemplate.postForEntity(
                "/api/v1/payments", request, PaymentResponse.class);

        assertEquals(HttpStatus.CREATED, createResp.getStatusCode());
        assertNotNull(createResp.getBody().transactionId());

        // Retrieve
        ResponseEntity<PaymentResponse> getResp = restTemplate.getForEntity(
                "/api/v1/payments/" + createResp.getBody().id(),
                PaymentResponse.class);

        assertEquals(HttpStatus.OK, getResp.getStatusCode());
        assertEquals(request.amount(), getResp.getBody().amount());
    }
}
```

---

> **💡 Key Takeaways for Interview:**
> 1. Know Spring Bean lifecycle (`@PostConstruct`, `@PreDestroy`)
> 2. Understand `@Transactional` pitfalls (self-invocation, propagation)
> 3. JPA N+1 problem and solutions (JOIN FETCH, EntityGraph)
> 4. Kafka producer/consumer patterns with retry and DLT
> 5. JWT security flow end-to-end
> 6. Testing pyramid: Unit (Mockito) → Integration (Testcontainers)
