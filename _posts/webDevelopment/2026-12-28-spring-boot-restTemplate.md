# Spring Boot Communication with RestTemplate

Microservices can be independent applications and still need to communicate with each other. In this project, the customer service registers a customer and then asks the fraud service whether that customer is a fraudster.

The communication is simple:

1. The client sends a customer registration request to the customer service.
2. The customer service saves the customer.
3. The customer service sends an HTTP `GET` request to the fraud service.
4. The fraud service records a fraud-check history and returns a JSON response.
5. The customer service reads the response and decides whether to continue or reject the registration.

The important part of this project is not the database or the entity classes. It is the HTTP contract between the two services.

---

## Project Structure

The project is a Maven multi-module application with two separate Spring Boot services:

```text
restTemplated
├── customer
│   └── CustomerApplication (port 8080)
└── fraud
    └── FraudApplication (port 8082)
```

PostgreSQL is available on port `5433` through Docker Compose. Each service uses a different database:

- Customer service: `customer`
- Fraud service: `fraud`

The customer service is the HTTP consumer. The fraud service is the HTTP provider.

---

## Configuring RestTemplate

`RestTemplate` is Spring's synchronous HTTP client. It is registered as a Spring bean in the customer service.

```java
@Configuration
public class CustomerConfig {

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

Because `RestTemplate` is a bean, Spring can inject it into `CustomerService`:

```java
@Service
class CustomerService {

    private final CustomerRepository repository;
    private final RestTemplate restTemplate;
    private final String fraudServiceUrl;

    CustomerService(CustomerRepository repository,
                    RestTemplate restTemplate,
                    @Value("${fraud.service.url}") String fraudServiceUrl) {
        this.repository = repository;
        this.restTemplate = restTemplate;
        this.fraudServiceUrl = fraudServiceUrl;
    }
}
```

The fraud service address is externalized in `application.yml`:

```yaml
server:
  port: 8080

fraud:
  service:
    url: http://localhost:8082
```

This keeps the service address out of the Java source code and makes it easier to change between local and deployed environments.

> In this project, `localhost:8082` is suitable for local development because both applications run on the same machine. In a real deployment, the fraud service URL should usually come from an environment variable, service discovery, or another service-location mechanism.

---

## Starting the Fraud HTTP Endpoint

The fraud service exposes a REST endpoint that receives a customer ID:

```java
@RestController
@RequestMapping("api/v1/fraud-check")
public class FraudController {

    private final FraudCheckService fraudCheckService;

    @GetMapping(path = "{customerId}")
    public FraudCheckResponse isFraudster(
            @PathVariable("customerId") Integer customerId) {

        boolean isFraudulentCustomer =
                fraudCheckService.isFraudulentCustomer(customerId);

        return new FraudCheckResponse(isFraudulentCustomer);
    }
}
```

The complete URL shape is:

```text
GET http://localhost:8082/api/v1/fraud-check/{customerId}
```

For example, if the generated customer ID is `1`, the fraud service receives:

```text
GET http://localhost:8082/api/v1/fraud-check/1
```

The fraud service returns a JSON object such as:

```json
{
  "isFraudster": false
}
```

Both services declare the same response shape using a Java record:

```java
public record FraudCheckResponse(Boolean isFraudster) {
}
```

The customer service uses its local `FraudCheckResponse` record to deserialize the JSON body returned by the fraud service.

---

## Sending the RestTemplate Request

After saving the customer, `CustomerService` builds the fraud-check URL and sends a `GET` request.

```java
FraudCheckResponse fraudCheckResponse = restTemplate.getForObject(
        fraudServiceUrl + "/api/v1/fraud-check/{customerId}",
        FraudCheckResponse.class,
        customer.getId()
);
```

The arguments are:

- `URL`: the fraud endpoint, with `{customerId}` as a URI placeholder
- `ResponseType`: `FraudCheckResponse.class`
- `URI variables`: the generated customer ID

RestTemplate replaces `{customerId}` and performs the request. It then converts the JSON response into a `FraudCheckResponse` object.

For a customer whose ID is `1`, the final request is effectively:

```text
http://localhost:8082/api/v1/fraud-check/1
```

This call is synchronous. `registerCustomer()` waits until the fraud service returns the JSON response or throws an HTTP/client exception.

---

## Handling the Response

The customer service checks the deserialized result:

```java
if (fraudCheckResponse != null && fraudCheckResponse.isFraudster()) {
    throw new IllegalStateException("fraudster");
}
```

The result is not stored in a database by the customer service. It is only used immediately during the registration operation.

The current fraud implementation always returns `false`:

```java
public boolean isFraudulentCustomer(Integer customerId) {
    fraudCheckHistoryRepository.save(
            FraudCheckHistory.builder()
                    .customerId(customerId)
                    .isFraudster(false)
                    .createdAt(LocalDateTime.now())
                    .build()
    );

    return false;
}
```

Therefore, every customer is currently accepted by this sample, but the service still validates and saves the fraud-check history. This is a good place to replace the simulation with a real rule or external fraud decision system.

---

## Complete Communication Flow

```text
POST /api/v1/customers
        |
        | CustomerRegistrationRequest
        v
+-------------------+
| Customer Service  |
+-------------------+
        |
        | 1. Save Customer
        | 2. Generate customer ID
        |
        | GET /api/v1/fraud-check/{customerId}
        v
+-------------------+
| Fraud Service     |
+-------------------+
        |
        | 1. Save fraud-check history
        | 2. Return FraudCheckResponse
        v
+-------------------+
| Customer Service  |
| Is fraudster?     |
+-------------------+
        |
        +-- true  -> IllegalStateException("fraudster")
        |
        +-- false -> Registration completes
```

There are two HTTP boundaries in this example:

1. The external client calls the customer controller.
2. The customer service calls the fraud controller internally through `RestTemplate`.

---

## Running the Services

Start PostgreSQL:

```shell
docker compose up -d
```

Then run the fraud and customer applications in separate terminals.

Fraud service:

```shell
cd fraud
mvn spring-boot:run
```

Customer service:

```shell
cd customer
mvn spring-boot:run
```

The fraud service runs on `8082`, and the customer service runs on `8080`.

Register a customer:

```json
POST http://localhost:8080/api/v1/customers

{
  "firstName": "Mohamed",
  "lastName": "Rezq",
  "email": "mohamed@example.com"
}
```

The customer controller passes the request to `CustomerService`, which saves the customer and requests the fraud check.

---

## What Happens Behind the Request

### Customer service

The customer service:

- Receives `CustomerRegistrationRequest`
- Creates a `Customer` entity
- Saves and flushes it
- Sends the generated ID to the fraud service
- Converts the returned JSON to `FraudCheckResponse`
- Throws `IllegalStateException("fraudster")` when the response says `true`

### Fraud service

The fraud service:

- Receives the customer ID through `@PathVariable`
- Executes `isFraudulentCustomer(...)`
- Saves the fraud-check history
- Returns `FraudCheckResponse`

The shared Java record is only used inside each application. It does not create an actual cross-service class dependency. The services still communicate through JSON and an agreed URL contract.

---

## RestTemplate Configuration Best Practices

For this small project, `new RestTemplate()` is enough. For a larger application, it is better to configure one reusable HTTP client with:

- Connection and read timeouts
- Retry rules
- Error handling
- Logging
- Authentication headers
- Metrics
- Service discovery

This project uses `getForObject()`, which is convenient but only returns the response body. If the service needs HTTP status codes or response headers, `getForEntity()` is a better option:

```java
ResponseEntity<FraudCheckResponse> response =
        restTemplate.getForEntity(
                fraudServiceUrl + "/api/v1/fraud-check/{customerId}",
                FraudCheckResponse.class,
                customer.getId()
        );
```

`RestTemplate` is also synchronous and its development is historically tied to the older blocking Spring MVC style. For reactive applications, `WebClient` is Spring's newer non-blocking option. For this project, `RestTemplate` clearly demonstrates the two-service communication flow.

---

## Common Communication Problems

### Fraud service is not running

If port `8082` is unavailable, `RestTemplate` cannot connect to the fraud service. Make sure the fraud application is running and the PostgreSQL database is available.

### Wrong URL

The URL in `application.yml` must match the fraud service port and controller path:

```yaml
fraud:
  service:
    url: http://localhost:8082
```

The endpoint is assembled as:

```text
/api/v1/fraud-check/{customerId}
```

### JSON field mismatch

The JSON field must match the record component:

```json
{
  "isFraudster": false
}
```

The consuming record must also expose the corresponding property:

```java
public record FraudCheckResponse(Boolean isFraudster) {
}
```

### Service failure

This sample uses `getForObject()` directly, so network errors or non-success HTTP responses will propagate as client exceptions. In production code, wrap or handle them and return a meaningful service-level error or fallback response.

---

## Conclusion

This project demonstrates direct synchronous communication between two Spring Boot services.

The customer service is responsible for:

- Building the fraud-check URL
- Sending the HTTP request
- Deserializing the response
- Applying the fraud result to the registration process

The fraud service is responsible for:

- Receiving the customer ID
- Running the fraud check
- Returning the JSON result

`RestTemplate` makes the communication possible, while `application.yml` keeps the remote service address configurable. The real contract is therefore a combination of the URL, HTTP method, path variable, and JSON response shape.