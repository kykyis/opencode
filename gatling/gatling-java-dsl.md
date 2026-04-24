# Gatling Java DSL Documentation

## Table of Contents

1. [Introduction](#introduction)
2. [Core Concepts](#core-concepts)
   - [Simulation](#simulation)
   - [Scenario](#scenario)
   - [Virtual Users](#virtual-users)
   - [Session](#session)
3. [Gatling Expression Language (EL)](#gatling-expression-language-el)
4. [Feeders](#feeders)
5. [Assertions](#assertions)
6. [Checks](#checks)
7. [Injection Profiles](#injection-profiles)
8. [HTTP Protocol](#http-protocol)
9. [JMS Protocol](#jms-protocol)
10. [Kafka Protocol](#kafka-protocol)
11. [Timings and Metrics](#timings-and-metrics)
12. [Complete Example](#complete-example)

---

## Introduction

Gatling is a high-performance load testing tool built for efficiency, automation, and code-driven testing workflows. It uses an asynchronous architecture where virtual users are modeled as lightweight messages rather than threads, allowing you to simulate thousands of concurrent users with minimal system resources.

**Key Features:**
- Test-as-code approach with expressive Java DSL
- Asynchronous architecture for high performance
- Built-in support for HTTP, WebSocket, JMS, MQTT, gRPC
- Comprehensive reporting and assertions
- No Enterprise features included in this documentation

---

## Core Concepts

### Simulation

`Simulation` is the parent class your tests must extend so Gatling can launch them.

**Important:** Your Simulation's name should **not** start with `Test` as build tools like Maven Surefire might try to handle them.

#### Required Imports

```java
// Required for Gatling core structure DSL
import io.gatling.javaapi.core.*;
import static io.gatling.javaapi.core.CoreDsl.*;

// Required for Gatling HTTP DSL
import io.gatling.javaapi.http.*;
import static io.gatling.javaapi.http.HttpDsl.*;

// Optional - for JDBC feeders
import io.gatling.javaapi.jdbc.*;
import static io.gatling.javaapi.jdbc.JdbcDsl.*;

// For duration specifications
import java.time.Duration;
```

#### Basic Simulation Structure

```java
public class MySimulation extends Simulation {
    {
        // Define protocol
        HttpProtocolBuilder httpProtocol = http
            .baseUrl("https://api.example.com");
        
        // Define scenario
        ScenarioBuilder scn = scenario("MyScenario")
            .exec(http("Home").get("/"));
        
        // Set up simulation
        setUp(
            scn.injectOpen(atOnceUsers(1))
        ).protocols(httpProtocol);
    }
}
```

#### setUp Method

The `setUp` method must be called exactly once in the constructor to register test components:

```java
setUp(
    scn.injectOpen(atOnceUsers(1))
);
```

**Multiple Scenarios (run in parallel):**

```java
setUp(
    scn1.injectOpen(atOnceUsers(10)),
    scn2.injectOpen(atOnceUsers(5))
);
```

**Protocol Configuration:**

```java
// Global protocol (applies to all scenarios)
setUp(scn.injectOpen(atOnceUsers(1)))
    .protocols(httpProtocol);

// Per-scenario protocols
setUp(
    scn1.injectOpen(atOnceUsers(1)).protocols(httpProtocol1),
    scn2.injectOpen(atOnceUsers(1)).protocols(httpProtocol2)
);
```

#### Assertions

Assertions verify that global statistics match expectations:

```java
setUp(scn.injectOpen(atOnceUsers(100)))
    .assertions(
        global().responseTime().max().lt(100),
        global().successfulRequests().percent().gt(95.0),
        global().failedRequests().count().is(0L)
    );
```

#### Pause Configuration

Configure how pauses behave globally:

```java
setUp(scn.injectOpen(atOnceUsers(1)))
    // Disable pauses
    .disablePauses()
    // Constant pauses (default)
    .constantPauses()
    // Uniform distribution
    .uniformPauses(0.5)
    .uniformPauses(Duration.ofSeconds(2))
    // Normal distribution with std dev
    .normalPausesWithStdDevDuration(Duration.ofSeconds(2))
    // Normal distribution with percentage
    .normalPausesWithPercentageDuration(20)
    // Exponential distribution
    .exponentialPauses()
    // Custom pause function (milliseconds)
    .customPauses(session -> 5L);
```

#### Throttling (Throughput Control)

Control requests per second instead of virtual users:

```java
setUp(scn.injectOpen(constantUsersPerSec(100).during(Duration.ofMinutes(30))))
    .throttle(
        reachRps(100).in(10),
        holdFor(Duration.ofMinutes(1)),
        jumpToRps(50),
        holdFor(Duration.ofHours(2))
    );
```

**Throttling Commands:**
- `reachRps(target).in(seconds)` - Gradually reach target RPS
- `holdFor(duration)` - Maintain current RPS
- `jumpToRps(target)` - Immediately change to target RPS

#### Maximum Duration

Automatically stop simulation after a duration:

```java
setUp(scn.injectOpen(atOnceUsers(100)))
    .maxDuration(Duration.ofMinutes(10));
```

#### Hooks

Execute code at specific simulation lifecycle points:

```java
setUp(scn.injectOpen(atOnceUsers(1)))
    // Before simulation starts
    .before(()-> System.out.println("Starting..."))
    // After simulation ends
    .after(()-> System.out.println("Finished!"));
```

---

### Scenario

A scenario defines the behavior of virtual users.

#### Bootstrapping

```java
ScenarioBuilder scn = scenario("MyScenario");
```

**Note:** Scenario names cannot contain tabulation characters (`\t`).

#### Structure Elements

##### exec

Execute actions (requests, functions, etc.):

```java
// HTTP request
scenario("Scenario")
    .exec(http("Home").get("https://gatling.io"));

// Chain multiple execs
scenario("Scenario")
    .exec(http("Home").get("/"))
    .exec(http("About").get("/about"));

// Session manipulation
.exec(session -> {
    System.out.println(session); // Debug
    return session;
})
.exec(session -> 
    session.set("foo", "bar")
);
```

**Warning:** SDK components have no effect when used inside functions. They must be chained at the scenario level.

##### pause

Add delays to simulate user thinking time:

```java
// Fixed pause (seconds)
.pause(10)

// Fixed pause (Duration)
.pause(Duration.ofMillis(100))

// EL String (resolves to seconds or Duration)
.pause("#{pauseDuration}")

// Function returning Duration
.pause(session -> Duration.ofMillis(100))

// Random pause between min and max
.pause(10, 20)
.pause(Duration.ofMillis(100), Duration.ofMillis(200))
.pause("#{min}", "#{max}")
```

##### pace

Control iteration frequency (iterations per time):

```java
forever().on(
    pace(5)  // Execute every 5 seconds
        .exec(
            pause(1, 4)  // Variable pause, but still every 5s
        )
);
```

##### rendezVous

Synchronization point - wait for N users:

```java
.rendezVous(100)  // Wait for 100 users
```

#### Loop Statements

##### forever

Infinite loop:

```java
.forever(
    exec(http("Request").get("/api"))
        .pause(1)
)
```

##### during

Loop for a duration:

```java
.during(30,  // 30 seconds
    exec(http("Request").get("/api"))
)

.during(Duration.ofMinutes(1),
    exec(http("Request").get("/api"))
)
```

##### repeat

Loop N times:

```java
.repeat(5,  // 5 times
    exec(http("Request").get("/api"))
)

// Dynamic count from session
.repeat("#{loopCount}",
    exec(http("Request").get("/api"))
)
```

##### foreach

Iterate over a collection:

```java
.foreach("#{items}", "item",
    exec(session -> {
        String item = session.getString("item");
        return session;
    })
)
```

#### Conditional Statements

##### during

Execute while condition is true:

```java
.during("#{condition}",
    exec(http("Request").get("/api"))
)
```

##### ifElse

Conditional execution:

```java
.ifElse("#{condition}",
    exec(http("Then").get("/then")),
    exec(http("Else").get("/else"))
)

// With ChainBuilder
ChainBuilder thenChain = exec(http("Then").get("/then"));
ChainBuilder elseChain = exec(http("Else").get("/else"));

.ifElse("#{condition}", thenChain, elseChain)
```

##### switch

Multiple conditions:

```java
Map<String, ChainBuilder> cases = new HashMap<>();
cases.put("case1", exec(http("Case1").get("/case1")));
cases.put("case2", exec(http("Case2").get("/case2")));

.switchOn("#{switchVar}", cases)
    .defaultCase(exec(http("Default").get("/default")));
```

#### Error Handling

##### tryMax

Retry on failure:

```java
.tryMax(3,  // Max 3 attempts
    exec(http("Flaky").get("/api"))
)
```

##### exitBlockOnFail

Exit scenario on failure:

```java
.exitBlockOnFail(
    exec(http("Critical").get("/api"))
)
```

#### Groups

Organize requests into logical groups for reporting:

```java
.group("Login")
    .on(
        exec(http("Login").post("/login"))
    )
.group("Browse")
    .on(
        exec(http("Browse").get("/products"))
    )
```

**Group Timing Metrics:**
- **Count**: Number of group executions
- **Response Time**: Response times of all requests in group
- **Cumulated Response Time**: Time when requests are flying (excludes pauses)
- **Duration**: Total elapsed time in group (includes pauses)

#### Dummy

Placeholder for testing:

```java
.dummy("MyDummy")
```

---

### Virtual Users

Virtual users in Gatling are lightweight messages, not threads. This allows simulating thousands of concurrent users with minimal resources.

**Key Points:**
- Each virtual user has its own Session
- Users execute scenarios independently
- Connection pools are per-user by default (can be shared)

---

### Session

Session is a map-like storage that holds all data for a virtual user throughout its lifecycle.

#### Session Attributes

- Immutable - operations return new Session instances
- Accessible via EL or functions
- Contains feeder data, check results, user-defined values

#### Session API (in functions)

```java
.exec(session -> {
    // Get values
    String value = session.getString("key");
    Integer count = session.getInt("count");
    Boolean flag = session.getBoolean("flag");
    
    // Set values
    session = session.set("newKey", "newValue");
    session = session.set("count", 42);
    
    // Remove values
    session = session.remove("oldKey");
    
    // Check existence
    boolean exists = session.contains("key");
    
    return session;
});
```

---

## Gatling Expression Language (EL)

EL allows dynamic parameter generation using Session attributes.

### Syntax

```java
// Direct attribute access
"#{userId}"

// Array/List access by index
"#{items(0)}"
"#{items(-1)}"  // Last element

// Map/POJO property access
"#{user.name}"
"#{user.address.city}"

// Combined access
"#{users(0).name}"
```

### Built-in Functions

```java
// Collection size
"#{items.size()}"

// Random element from collection
"#{items.random()}"

// Check existence
"#{userId.exists()}"      // true if exists
"#{userId.isUndefined()}" // true if not exists

// JSON stringify (handles null, quotes)
"#{data.jsonStringify()}"

// Current time
"#{currentTimeMillis()}"
"#{currentDate(yyyy-MM-dd HH:mm:ss)}"

// HTML unescape
"#{htmlContent.htmlUnescape()}"

// UUID generation
"#{randomUuid()}"           // Fast, insecure
"#{randomSecureUuid()}"     // Slower, secure

// Random numbers
"#{randomInt()}"            // Full range
"#{randomInt(5, 10)}"       // 5 to 9 (right bound excluded)
"#{randomLong()}"
"#{randomLong(100, 200)}"
"#{randomDouble(0.0, 1.0)}"
"#{randomDouble(0.0, 1.0, 3)}"  // 3 decimal places

// Random alphanumeric
"#{randomAlphanumeric(10)}"
```

### Combining Functions

```java
// First element of first list
"#{foo(0)(0)}"

// Random element from map key
"#{user.lists.random()}"
```

### Escaping

```java
// Prevent EL interpretation
"\\#{foo}"  // Becomes "#{foo}"

// Dollar sign before placeholder
"$$#{foo}"  // Becomes "$value" (if foo=value)
```

---

## Feeders

Feeders inject external data into virtual users.

### Usage

```java
// Feed one record
.feed(feeder)

// Feed multiple records
.feed(feeder, 2)
.feed(feeder, "#{numberOfRecords}")
.feed(feeder, session -> session.getInt("count"))
```

### In-Memory Feeders

```java
// Array feeder
arrayFeeder(new Map[] {
    Map.of("userId", "user1"),
    Map.of("userId", "user2"),
    Map.of("userId", "user3")
});

// List feeder
listFeeder(List.of(
    Map.of("userId", "user1"),
    Map.of("userId", "user2")
));
```

### File-Based Feeders

Files must be in `src/main/resources` or `src/test/resources`:

```java
// CSV (comma-separated)
csv("users.csv")

// TSV (tab-separated)
tsv("users.tsv")

// SSV (semicolon-separated)
ssv("users.ssv")

// Custom separator
separatedValues("data.txt", '#')

// JSON array
jsonFile("data.json")
jsonUrl("http://example.com/data.json")

// Sitemap XML
sitemap("sitemap.xml")

// Zipped files
csv("large.csv.zip").unzip()

// Sharded (Enterprise only)
csv("data.csv").shard()
```

### JDBC Feeder

```java
jdbcFeeder(
    "jdbc:postgresql://localhost:5432/db",
    "username",
    "password",
    "SELECT * FROM users"
);
```

### Redis Feeder

```java
RedisClientPool redisPool = new RedisClientPool("localhost", 6379);

// LPOP (default)
redisFeeder(redisPool, "mylist")

// SPOP
redisFeeder(redisPool, "myset").SPOP()

// SRANDMEMBER
redisFeeder(redisPool, "myset").SRANDMEMBER()

// RPOPLPUSH (circular)
redisFeeder(redisPool, "list1", "list2").RPOPLPUSH()
```

### Feeder Strategies

Control how records are consumed:

```java
// Queue - sequential, fails when empty
csv("users.csv").queue()

// Shuffle - random order, fails when empty
csv("users.csv").shuffle()

// Random - random with replacement, never fails
csv("users.csv").random()

// Circular - loops forever
csv("users.csv").circular()
```

### Custom Feeders

```java
// Iterator feeder
IteratorFeeder.builder()
    .add(Map.of("key", "value1"))
    .add(Map.of("key", "value2"))
    .build()

// Function feeder
feeder(() -> Map.of("timestamp", System.currentTimeMillis()))
```

---

## Assertions

Assertions validate simulation results.

### Structure

```java
assertions(
    scope().statistic().metric().condition(threshold)
);
```

### Scope

```java
// All requests
global()

// Each individual request
forAll()

// Specific request or group
details("MyRequest")
details("MyGroup", "MyRequest")
details("MyGroup")  // All in group
```

### Statistics

```java
responseTime()        // Response time in ms
allRequests()         // Total request count
failedRequests()      // Failed request count
successfulRequests()  // Successful request count
requestsPerSec()      // Request rate
```

### Metrics (Response Time)

```java
min()                 // Minimum
max()                 // Maximum
mean()                // Average
stdDev()              // Standard deviation
percentile1()         // 50th percentile (default)
percentile2()         // 75th percentile (default)
percentile3()         // 95th percentile (default)
percentile4()         // 99th percentile (default)
percentile(90.0)      // Custom percentile
```

### Metrics (Counts)

```java
percent()  // As percentage (0-100)
count()    // Absolute count
```

### Conditions

```java
lt(threshold)      // Less than
lte(threshold)     // Less than or equal
gt(threshold)      // Greater than
gte(threshold)     // Greater than or equal
between(min, max)  // Between (inclusive)
between(min, max, false)  // Between (exclusive)
around(value, margin)     // Around value ± margin
around(value, margin, false)  // Exclusive bounds
deviatesAround(target, percent)  // Relative deviation
is(value)          // Equals
in(sequence)       // In sequence
```

**Kotlin Note:** Use `` `is` `` (backticks) or `shouldBe` instead of `is`.

### Examples

```java
setUp(scn.injectOpen(injectionProfile))
    .assertions(
        // Max response time < 100ms
        global().responseTime().max().lt(100),
        
        // Every request has < 5% failures
        forAll().failedRequests().percent().lte(5.0),
        
        // Specific request has 0% failures
        details("MyGroup", "MyRequest")
            .failedRequests().percent().is(0.0),
        
        // Request rate between 100-1000 RPS
        details("MyGroup")
            .requestsPerSec().between(100.0, 1000.0)
    );
```

---

## Checks

Checks validate responses and extract data.

### Basic Usage

```java
http("Request")
    .get("/api/users")
    .check(
        status().is(200),
        bodyString().contains("success")
    )
```

### Check Types (HTTP)

```java
// Status code
status()
status().is(200)
status().in(200, 201, 204)

// Response body
bodyString()
bodyString().contains("text")
bodyString().regex("pattern")
bodyString().xpath("//element")

// JSON body
bodyJson()
bodyJson().path("$.user.id")
bodyJson().path("$.users[*].name")

// Headers
header("Content-Type")
header("Content-Type").is("application/json")

// Response time
responseTime()
responseTime().lt(1000)

// Present/missing
notFound()
```

### Check Extraction

```java
// Extract to session attribute
.check(
    bodyJson().path("$.userId").saveAs("userId")
)

// Transform extracted value
.check(
    bodyJson().path("$.count")
        .ofInt()
        .transform(count -> count * 2)
        .saveAs("doubledCount")
)

// Multiple extractions
.check(
    bodyJson().path("$.users")
        .findAll()
        .saveAs("userList")
)
```

### Check Modes

```java
// Optional (doesn't fail if not found)
.check(
    bodyString().optional()
)

// Validate with predicate
.check(
    bodyJson().path("$.status")
        .is("ok")
        .validate(status -> status != null)
)
```

---

## Injection Profiles

Define how virtual users are injected over time.

### Open Model (Arrival Rate)

Users arrive at specified rates:

```java
setUp(
    scn.injectOpen(
        // Pause
        nothingFor(4),
        
        // Instant users
        atOnceUsers(10),
        
        // Ramp users over duration
        rampUsers(10).during(5),
        
        // Constant rate (users/sec)
        constantUsersPerSec(20).during(15),
        constantUsersPerSec(20).during(15).randomized(),
        
        // Ramp rate
        rampUsersPerSec(10).to(20).during(10),
        rampUsersPerSec(10).to(20).during(10).randomized(),
        
        // Stress peak
        stressPeakUsers(1000).during(20)
    )
);
```

### Closed Model (Concurrent Users)

Maintain specific concurrent user count:

```java
setUp(
    scn.injectClosed(
        // Constant concurrent users
        constantConcurrentUsers(10).during(10),
        
        // Ramp concurrent users
        rampConcurrentUsers(10).to(20).during(10)
    )
);
```

### Staircase Patterns

#### Open Model

```java
setUp(
    scn.injectOpen(
        incrementUsersPerSec(5.0)
            .times(5)              // 5 levels
            .eachLevelLasting(10)  // 10 seconds each
            .separatedByRampsLasting(10)  // 10s ramps
            .startingFrom(10)      // Start at 10 users/sec
    )
);
```

#### Closed Model

```java
setUp(
    scn.injectClosed(
        incrementConcurrentUsers(5)
            .times(5)
            .eachLevelLasting(10)
            .separatedByRampsLasting(10)
            .startingFrom(10)
    )
);
```

### Chaining Steps

```java
// Open model chaining
setUp(
    scn.injectOpen(
        rampUsersPerSec(0).to(100).during(Duration.ofMinutes(1)),
        constantUsersPerSec(100).during(Duration.ofMinutes(10))
    )
);

// Closed model chaining
setUp(
    scn.injectClosed(
        rampConcurrentUsers(0).to(100).during(Duration.ofMinutes(1)),
        constantConcurrentUsers(100).during(Duration.ofMinutes(10))
    )
);
```

### Concurrent Scenarios

```java
setUp(
    scenario1.injectOpen(injectionProfile1),
    scenario2.injectOpen(injectionProfile2)
);
```

### Sequential Scenarios

```java
setUp(
    parent.injectClosed(injectionProfile)
        .andThen(
            child1.injectClosed(injectionProfile),
            child2.injectClosed(injectionProfile)
        )
        .andThen(
            child3.injectClosed(injectionProfile)
        )
);
```

---

## HTTP Protocol

### Bootstrapping

```java
HttpProtocolBuilder httpProtocol = http
    .baseUrl("https://api.example.com");
```

### HTTP Engine Configuration

#### Warm Up

```java
// Change warm-up URL
http.warmUp("https://www.google.com")

// Disable warm-up
http.disableWarmUp()
```

#### Connections

```java
// Max connections per host (default: 6)
http.maxConnectionsPerHost(10)

// Share connections across users
http.shareConnections()
```

#### HTTP/2

```java
http.enableHttp2()
    .http2PriorKnowledge(Map.of(
        "www.google.com", true,
        "gatling.io", false
    ));
```

#### DNS Resolution

```java
// Async DNS resolution
http.asyncNameResolution()

// Custom DNS servers
http.asyncNameResolution("8.8.8.8", "8.8.4.4")

// Per-user resolution
http.asyncNameResolution()
    .perUserNameResolution()
```

#### Hostname Aliases

```java
http.hostNameAliases(Map.of(
    "gatling.io", List.of("192.168.0.1", "192.168.0.2")
));
```

#### Local Addresses (IP Binding)

```java
// Single address
http.localAddress("192.168.1.1")

// Multiple addresses (round-robin)
http.localAddresses("192.168.1.1", "192.168.1.2")

// All local addresses
http.useAllLocalAddresses()

// Pattern matching
http.useAllLocalAddressesMatching("192\\.168\\..*")
```

### Request Configuration

#### Base URL

```java
http.baseUrl("https://api.example.com")

// Relative URL (prepends base)
http("Request").get("/endpoint")  // https://api.example.com/endpoint

// Absolute URL (ignores base)
http("Request").get("https://other.com/api")  // https://other.com/api
```

#### Common Request Methods

```java
http("Name").get("/path")
http("Name").post("/path")
http("Name").put("/path")
http("Name").delete("/path")
http("Name").patch("/path")
http("Name").head("/path")
http("Name").options("/path")
```

#### Request Headers

```java
http("Request")
    .get("/api")
    .header("Authorization", "Bearer token")
    .header("Content-Type", "application/json")
    .headers(Map.of(
        "X-Custom-Header", "value",
        "X-Another", "value2"
    ))
```

#### Query Parameters

```java
http("Request")
    .get("/search")
    .queryParam("q", "keyword")
    .queryParam("page", 1)
    .queryParam("limit", 50)
    .queryParams(Map.of(
        "sort", "created",
        "order", "desc"
    ))
```

#### Request Body

```java
// String body
http("Request")
    .post("/api/users")
    .body(StringBody("{\"name\":\"John\"}"))

// File body
http("Request")
    .post("/upload")
    .body(ByteArrayBody(Files.readAllBytes(Paths.get("file.bin"))))

// EL String body
http("Request")
    .post("/api")
    .body(StringBody("#{requestBody}"))
```

#### Form Data

```java
// URL-encoded form
http("Request")
    .post("/login")
    .formParam("username", "user")
    .formParam("password", "pass")

// Multipart form
http("Request")
    .post("/upload")
    .multipart()
    .multipartFile("file", "upload.txt")
    .multipartFile("metadata", "meta.json", "application/json")
```

#### Resources (Parallel Fetching)

```java
http("Page")
    .get("/index.html")
    .resources(
        http("CSS").get("/styles.css"),
        http("JS").get("/app.js"),
        http("Image").get("/logo.png")
    )
```

#### Inference (Automatic Resource Fetching)

```java
http("Page")
    .get("/index.html")
    .inferHtmlResources()
```

### Response Handling

#### Checks (see Checks section)

#### Save Response

```java
http("Request")
    .get("/api")
    .check(bodyString().saveAs("responseBody"))
```

### Authentication

#### Basic Auth

```java
httpProtocol = http
    .baseUrl("https://api.example.com")
    .basicAuth("username", "password");
```

#### OAuth2 / Bearer Token

```java
httpProtocol = http
    .baseUrl("https://api.example.com")
    .header("Authorization", "Bearer #{oauthToken}");
```

### Caching

```java
httpProtocol = http
    .baseUrl("https://api.example.com")
    .disableCaching()  // Disable browser-like caching
```

### Redirects

```java
httpProtocol = http
    .baseUrl("https://api.example.com")
    .followRedirect(true)      // Enable redirects
    .maxRedirects(5);          // Max redirect count
```

### Proxy Configuration

```java
httpProtocol = http
    .baseUrl("https://api.example.com")
    .proxy(Proxy("proxy.example.com", 8080)
        .credentials("user", "pass"));
```

### SSL/TLS

```java
httpProtocol = http
    .baseUrl("https://api.example.com")
    .disableCaching()
    .acceptContentCharset("UTF-8")
    .ssl()
        .trustAllCertificates()  // For testing only
        .trustStore("path/to/truststore.jks", "password")
        .keyStore("path/to/keystore.jks", "password");
```

---

## JMS Protocol

JMS (Java Message Service), now known as Jakarta Messaging, is supported for messaging queue load testing.

**Important:** JMS is **not supported** by the JavaScript SDK.

### Prerequisites

#### Required Imports

```java
import jakarta.jms.*;
import io.gatling.javaapi.jms.*;
import static io.gatling.javaapi.jms.JmsDsl.*;
```

**Note:** Since Gatling 3.14.0, JMS uses the `jakarta.jms` package. If your broker still uses `javax.jms`, wrap your ConnectionFactory:

```java
// For legacy javax.jms brokers
ConnectionFactory legacyFactory = // your javax.jms factory
ConnectionFactory jakartaFactory = 
    new JakartaConnectionFactory(legacyFactory);
```

#### JMS Client Implementation

You must provide a vendor-specific JMS client library:

```java
// Maven dependency example for ActiveMQ
// org.apache.activemq:activemq-broker
```

### JMS Protocol Configuration

#### ConnectionFactory (Required)

Configure via JNDI lookup:

```java
JmsProtocolBuilder jmsProtocol = jms
    .connectionFactory(
        jmsJndiConnectionFactory
            .connectionFactoryName("ConnectionFactory")
            .url("tcp://localhost:61616")
            .credentials("username", "password")
            .property("foo", "bar")  // Custom JNDI property
            .contextFactory("org.apache.activemq.jndi.ActiveMQInitialContextFactory")
    );
```

Or instantiate directly:

```java
ConnectionFactory connectionFactory = 
    new org.apache.activemq.ActiveMQConnectionFactory("tcp://localhost:61616");

JmsProtocolBuilder jmsProtocol = jms
    .connectionFactory(connectionFactory);
```

#### Protocol Options

```java
jms
    .connectionFactory(connectionFactory)
    // Authentication
    .credentials("username", "password")
    
    // Delivery mode (default: non-persistent)
    .useNonPersistentDeliveryMode()
    .usePersistentDeliveryMode()
    
    // Listener thread count (default: 1)
    // Increase for implementations like IBM MQ
    .listenerThreadCount(5)
    
    // Request-reply matching strategy (default: matchByMessageId)
    .matchByCorrelationId()  // Use for ActiveMQ
    .matchByMessageId()
    
    // Custom matching strategy
    .messageMatcher((JmsMessageMatcher) (request, response) -> {
        // Custom matching logic
        return true;
    })
    
    // Reply timeout (default: none)
    .replyTimeout(1000);
```

### JMS Requests

#### Request Types

Two types supported:
- `send()` - Fire and forget
- `requestReply()` - Request with response

#### Destination

```java
// Send to queue
jms("RequestName").send().queue("queueName")

// Send to topic
jms("RequestName").send().topic("topicName")

// Custom destination
jms("RequestName").send().destination(jmsDestination)

// With reply queue (requestReply only)
jms("RequestName").requestReply()
    .queue("requestQueue")
    .replyQueue("responseQueue")

// Without JMSReplyTo header
jms("RequestName").requestReply()
    .queue("requestQueue")
    .noJmsReplyTo()

// With JMS selector for reply
jms("RequestName").requestReply()
    .queue("requestQueue")
    .replyQueue("responseQueue")
    .selector("JMSType = 'response'")

// With tracker destination (measure arrival time)
jms("RequestName").requestReply()
    .queue("requestQueue")
    .replyQueue("responseQueue")
    .trackerDestination(jmsDestination)
```

#### Message Types

```java
// Text message (static)
jms("Name").send().queue("queueName")
    .textMessage("message")

// Text message (EL string)
jms("Name").send().queue("queueName")
    .textMessage("#{message}")

// Text message (function)
jms("Name").send().queue("queueName")
    .textMessage(session -> session.getString("message"))

// Text message (file template)
jms("Name").send().queue("queueName")
    .textMessage(ElFileBody("templatePath"))

// Bytes message
jms("Name").send().queue("queueName")
    .bytesMessage(new byte[] { 0, 1, 2 })
    .bytesMessage(RawFileBody("binaryFile.bin"))

// Map message
jms("Name").send().queue("queueName")
    .mapMessage(Map.of("key1", "value1", "key2", 123))

// Object message (Serializable)
jms("Name").send().queue("queueName")
    .objectMessage(new MySerializableObject())
```

#### Extra Options

```java
jms("Name").send().queue("queueName")
    .textMessage("message")
    .jmsType("messageType")
    .property("foo", "bar")
    .property("number", 42);
```

### JMS Checks

Supported check types:

```java
jms("Name").requestReply().queue("queueName")
    .textMessage("message")
    .check(
        // Body checks
        bodyString().is("expected"),
        bodyString().contains("text"),
        bodyBytes().length().is(100),
        
        // JSON path
        bodyJson().path("$.field").is("value"),
        
        // XPath
        bodyXml().xpath("//element").is("value"),
        
        // JMS property checks
        jmsProperty("foo").is("bar"),
        jmsProperty("count").ofInt().is(5),
        jmsProperty("priority").ofInt().gt(3),
        
        // Save property to session
        jmsProperty("correlationId").saveAs("corrId"),
        
        // Custom check
        simpleCheck(message -> {
            if (message instanceof TextMessage) {
                return ((TextMessage) message).getText().equals("EXPECTED");
            }
            return false;
        })
    );
```

### Complete JMS Example

```java
package simulations;

import jakarta.jms.*;
import io.gatling.javaapi.core.*;
import io.gatling.javaapi.jms.*;
import static io.gatling.javaapi.core.CoreDsl.*;
import static io.gatling.javaapi.jms.JmsDsl.*;
import java.time.Duration;

public class JmsSimulation extends Simulation {

    // Create ConnectionFactory (ActiveMQ example)
    ConnectionFactory connectionFactory = 
        new org.apache.activemq.ActiveMQConnectionFactory("tcp://localhost:61616");

    // Configure JMS protocol
    JmsProtocolBuilder jmsProtocol = jms
        .connectionFactory(connectionFactory)
        .usePersistentDeliveryMode()
        .matchByCorrelationId()
        .replyTimeout(5000);

    // Define scenario
    ScenarioBuilder scn = scenario("JMS Test")
        .repeat(10).on(
            // Fire and forget
            exec(
                jms("Send Message").send().queue("testQueue")
                    .textMessage("Hello from Gatling")
                    .jmsType("test")
                    .property("sender", "gatling")
            )
            .pause(1)
            
            // Request-reply pattern
            .exec(
                jms("Request-Reply").requestReply()
                    .queue("requestQueue")
                    .replyQueue("responseQueue")
                    .textMessage("Request #{requestId}")
                    .jmsType("request")
                    .check(
                        bodyString().contains("Response"),
                        jmsProperty("status").is("OK")
                    )
            )
            .pause(2)
        );

    {
        setUp(
            scn.injectOpen(
                rampUsersPerSec(10).to(100).during(Duration.ofMinutes(2)),
                constantUsersPerSec(100).during(Duration.ofMinutes(5))
            )
        ).protocols(jmsProtocol);
    }
}
```

---

## Kafka Protocol

Kafka support is provided via a **community plugin** (not built-in). The official plugin is `org.galaxio:gatling-kafka-plugin`.

### Prerequisites

#### Add Dependencies

**Maven:**

```xml
<repositories>
  <repository>
    <id>confluent</id>
    <url>https://packages.confluent.io/maven/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>org.galaxio</groupId>
    <artifactId>gatling-kafka-plugin_2.13</artifactId>
    <version>1.0.0-RC1</version>
    <scope>test</scope>
  </dependency>
</dependencies>
```

**Gradle:**

```gradle
repositories {
  mavenCentral()
  maven {
    url "https://packages.confluent.io/maven/"
  }
}

dependencies {
  gatling "org.galaxio:gatling-kafka-plugin_2.13:1.0.0-RC1"
}
```

#### Required Imports

```java
import org.galaxio.gatling.kafka.javaapi.protocol.*;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.header.*;
import org.apache.kafka.common.header.internals.*;

import static io.gatling.javaapi.core.CoreDsl.*;
import static org.galaxio.gatling.kafka.javaapi.KafkaDsl.*;
```

### Kafka Protocol Configuration

#### Basic Configuration

```java
KafkaProtocolBuilder kafkaProtocol = kafka()
    .topic("test-topic")
    .properties(Map.of(
        ProducerConfig.ACKS_CONFIG, "1",
        ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092",
        ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, 
            "org.apache.kafka.common.serialization.StringSerializer",
        ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, 
            "org.apache.kafka.common.serialization.StringSerializer"
    ));
```

#### Advanced Configuration (SASL/SSL Authentication)

```java
KafkaProtocolBuilder kafkaProtocol = kafka()
    .topic("secure-topic")
    .properties(Map.of(
        ProducerConfig.ACKS_CONFIG, "1",
        ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "broker1:9092,broker2:9092",
        ProducerConfig.MAX_REQUEST_SIZE_CONFIG, "2097152",
        
        // Security
        "security.protocol", "SASL_SSL",
        "sasl.mechanism", "PLAIN",
        "client.dns.lookup", "use_all_dns_ips",
        "sasl.jaas.config", 
            "org.apache.kafka.common.security.plain.PlainLoginModule required " +
            "username=\"$USERNAME_BROKER\" password=\"$PASSWORD_BROKER\";",
        
        // Schema Registry (Avro)
        "schema.registry.url", "https://schema-registry.example.com",
        "basic.auth.credentials.source", "USER_INFO",
        "basic.auth.user.info", "username:password"
    ));
```

**Tip:** Use environment variables for sensitive configuration:

```java
private static final String BOOTSTRAP_SERVERS = 
    System.getProperty("KAFKA_BOOTSTRAP_SERVERS", "localhost:9092");
private static final String USERNAME = 
    System.getProperty("KAFKA_USERNAME", "");
private static final String PASSWORD = 
    System.getProperty("KAFKA_PASSWORD", "");
```

### Kafka Requests

#### Send (Fire and Forget)

```java
ScenarioBuilder kafkaProducer = scenario("Kafka Producer")
    .exec(
        kafka("Send Message")
            .send("key", "value")
    );
```

#### Send with Headers

```java
Headers headers = new RecordHeaders(new Header[]{
    new RecordHeader("header1", "value1".getBytes()),
    new RecordHeader("header2", "value2".getBytes())
});

ScenarioBuilder kafkaProducer = scenario("Kafka Producer")
    .exec(
        kafka("Send with Headers")
            .send("key", "value", headers)
    );
```

#### Send with Dynamic Values (EL)

```java
ScenarioBuilder kafkaProducer = scenario("Kafka Producer")
    .feed(csv("messages.csv").circular())
    .exec(
        kafka("Dynamic Message")
            .send("#{messageKey}", "#{messageValue}")
    );
```

#### Request-Reply Pattern

```java
ScenarioBuilder kafkaReqReply = scenario("Kafka Request-Reply")
    .exec(
        kafka("Request-Reply")
            .requestReply()
            .topic("request-topic")
            .replyTopic("response-topic")
            .send("request-key", "request-payload")
            .check(
                bodyString().contains("response"),
                // Custom matching logic
            )
    );
```

#### Avro Serialization

```java
// Define serializers for Avro classes
public static Serializer<MyAvroClass> avroSerializer = 
    (Serializer) new KafkaAvroSerializer(
        new CachedSchemaRegistryClient(
            Arrays.asList("https://schema-registry.example.com"), 
            16
        )
    );

public static Deserializer<MyAvroClass> avroDeserializer = 
    (Deserializer) new KafkaAvroDeserializer(
        new CachedSchemaRegistryClient(
            Arrays.asList("https://schema-registry.example.com"), 
            16
        )
    );

// Use in protocol
KafkaProtocolBuilder kafkaProtocol = kafka()
    .topic("avro-topic")
    .properties(Map.of(
        ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, 
            "org.apache.kafka.common.serialization.StringSerializer",
        ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, 
            MyAvroClassSerializer.class.getName()
    ));
```

### Complete Kafka Example

```java
package simulations;

import io.gatling.javaapi.core.*;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.header.*;
import org.apache.kafka.common.header.internals.*;
import org.galaxio.gatling.kafka.javaapi.protocol.*;

import java.util.Map;

import static io.gatling.javaapi.core.CoreDsl.*;
import static org.galaxio.gatling.kafka.javaapi.KafkaDsl.*;

public class KafkaSimulation extends Simulation {

    // Configuration from environment
    private static final String BOOTSTRAP_SERVERS = 
        System.getProperty("KAFKA_BOOTSTRAP_SERVERS", "localhost:9092");

    // Kafka protocol
    private final KafkaProtocolBuilder kafkaProtocol = kafka()
        .topic("test-topic")
        .properties(Map.of(
            ProducerConfig.ACKS_CONFIG, "1",
            ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, BOOTSTRAP_SERVERS,
            ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, 
                "org.apache.kafka.common.serialization.StringSerializer",
            ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, 
                "org.apache.kafka.common.serialization.StringSerializer"
        ));

    // Message headers
    private final Headers headers = new RecordHeaders(new Header[]{
        new RecordHeader("source", "gatling-test".getBytes()),
        new RecordHeader("version", "1.0".getBytes())
    });

    // Producer scenario
    private final ScenarioBuilder kafkaProducer = scenario("Kafka Producer")
        .feed(csv("messages.csv").circular())
        .exec(
            kafka("Send Message")
                .send("#{key}", "#{value}", headers)
        )
        .pause(100);

    {
        setUp(
            kafkaProducer.injectOpen(
                // Capacity test: increment load in stages
                incrementUsersPerSec(1000.0)
                    .times(4)              // 4 stages
                    .eachLevelLasting(60)  // 60 seconds each
                    .separatedByRampsLasting(10)  // 10s ramps
                    .startingFrom(100.0)   // Start at 100 users/sec
            )
        ).protocols(kafkaProtocol);
    }
}
```

### Docker Kafka Setup for Testing

```yaml
# docker-compose.yml
version: "3"
services:
  kafka:
    container_name: kafka
    image: bitnami/kafka:latest
    ports:
      - 9092:9092
    environment:
      - KAFKA_ENABLE_KRAFT=yes
      - KAFKA_CFG_NODE_ID=1
      - KAFKA_CFG_PROCESS_ROLES=broker,controller
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://127.0.0.1:9092
      - KAFKA_BROKER_ID=1
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=1@127.0.0.1:9093
      - ALLOW_PLAINTEXT_LISTENER=yes
```

**Start Kafka:**

```bash
docker compose up -d
```

**Create test topic:**

```bash
docker exec -it kafka /opt/bitnami/kafka/bin/kafka-topics.sh \
  --create \
  --bootstrap-server localhost:9092 \
  --replication-factor 1 \
  --partitions 1 \
  --topic test
```

**View messages:**

```bash
docker exec -it kafka /opt/bitnami/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --from-beginning \
  --topic test
```

---

## Timings and Metrics

### Users Start Rate

Number of users started per second (matches open injection profile).

### Concurrent Users

Number of active users at any time (matches closed injection profile).

### Request Response Time

Elapsed time from:
- **Start**: Gatling tries to send request (includes DNS, TCP connect, TLS handshake)
- **End**: Complete response received or error occurs

**Metrics:**
- Min, Max, Mean
- Standard Deviation
- Percentiles (50th, 75th, 95th, 99th, custom)

### Group Metrics

#### Count
Number of group executions (not sum of individual requests).

#### Response Time
Response times for all requests in the group.

#### Cumulated Response Time
Time when requests are flying (excludes pauses).
- **Formula**: Group duration - pauses

#### Duration
Total elapsed time from entering to exiting group (includes pauses).

### Console Output

Gatling displays real-time metrics in console:
- Active users
- Requests per second
- Response time percentiles
- Failure count

### HTML Reports

Static HTML reports generated after simulation:
- Response time distributions
- Request counts
- Active users over time
- Assertions results

---

## Complete Example

```java
package simulations;

import io.gatling.javaapi.core.*;
import io.gatling.javaapi.http.*;
import static io.gatling.javaapi.core.CoreDsl.*;
import static io.gatling.javaapi.http.HttpDsl.*;
import java.time.Duration;
import java.util.Map;

public class ApiLoadTest extends Simulation {

    // Define HTTP protocol
    HttpProtocolBuilder httpProtocol = http
        .baseUrl("https://api.example.com")
        .acceptHeader("application/json")
        .contentTypeHeader("application/json")
        .userAgentHeader("Gatling Load Test")
        .disableCaching()
        .enableHttp2();

    // Define feeder
    FeederBuilder.Simple<Map<String, Object>> userFeeder = 
        csv("users.csv").circular();

    // Define scenario
    ScenarioBuilder scn = scenario("API Load Test")
        .feed(userFeeder)
        .exec(
            http("Login")
                .post("/auth/login")
                .body(StringBody("{\"email\":\"#{email}\",\"password\":\"#{password}\"}"))
                .check(
                    status().is(200),
                    bodyJson().path("$.token").saveAs("authToken")
                )
        )
        .exec(
            session -> {
                System.out.println("User " + session.getString("email") + " logged in");
                return session;
            }
        )
        .pause(1, 3)
        .exec(
            http("Get Profile")
                .get("/users/profile")
                .header("Authorization", "Bearer #{authToken}")
                .check(
                    status().is(200),
                    bodyJson().path("$.id").saveAs("userId")
                )
        )
        .group("Browse Products")
            .on(
                repeat(5,
                    exec(
                        http("List Products")
                            .get("/products?page=#{pageNumber}")
                            .header("Authorization", "Bearer #{authToken}")
                            .queryParam("page", "#{pageNumber}")
                            .queryParam("limit", 20)
                            .check(
                                status().is(200),
                                bodyJson().path("$.products[*].id")
                                    .findAll()
                                    .saveAs("productIds")
                            )
                    )
                    .exec(
                        session -> {
                            int page = session.getInt("pageNumber");
                            return session.set("pageNumber", page + 1);
                        }
                    )
                    .pause(2)
                )
            )
        .exec(
            http("Add to Cart")
                .post("/cart/items")
                .header("Authorization", "Bearer #{authToken}")
                .body(StringBody("{\"productId\":\"#{productIds(0)}\",\"quantity\":1}"))
                .check(status().is(201))
        )
        .pause(1);

    // Set up simulation
    {
        setUp(
            scn.injectOpen(
                nothingFor(10),
                rampUsersPerSec(1.0).to(10.0).during(Duration.ofMinutes(2)),
                constantUsersPerSec(10.0).during(Duration.ofMinutes(5)),
                rampUsersPerSec(10.0).to(20.0).during(Duration.ofMinutes(2)),
                constantUsersPerSec(20.0).during(Duration.ofMinutes(10))
            )
        )
        .protocols(httpProtocol);
    }
}
```

---

## Quick Reference (Cheat Sheet)

### Scenario Definition

#### Scenario
```java
scenario("ScenarioName")  // name appears in reports
```

#### Base Structures

| Method | Description | Syntax |
|--------|-------------|--------|
| `exec` | Execute action | `.exec(action)`, `.exec(chain...)`, `.exec(session -> session)` |
| `group` | Group related requests | `.group("name").on(chain)` |
| `pause` | Fixed/random pause | `.pause(10)`, `.pause(1, 5)`, `.pause(Duration)` |
| `pace` | Adjust wait time based on action duration | `.pace(5)` (every 5 seconds) |
| `rendezVous` | Synchronization point | `.rendezVous(100)` (wait for 100 users) |

#### Loops

| Method | Description | Syntax |
|--------|-------------|--------|
| `repeat` | Loop N times | `.repeat(5).on(chain)`, `.repeat("#{count}").on(chain)` |
| `during` | Loop for duration | `.during(30).on(chain)`, `.during(Duration.ofMinutes(1)).on(chain)` |
| `asLongAs` | Loop while condition true | `.asLongAs("#{condition}").on(chain)` |
| `foreach` | Loop over collection | `.foreach("#{items}", "item").on(chain)` |
| `doWhile` | Loop (condition after) | `.doWhile("#{condition}").on(chain)` |
| `forever` | Infinite loop | `.forever().on(chain)` |

#### Conditions

| Method | Description | Syntax |
|--------|-------------|--------|
| `ifElse` | Execute if condition | `.ifElse("#{cond}", thenChain, elseChain)` |
| `switchOn` | Multiple conditions | `.switchOn("#{key}", casesMap).defaultCase(defaultChain)` |

#### Error Handling

| Method | Description | Syntax |
|--------|-------------|--------|
| `tryMax` | Retry on failure | `.tryMax(3).on(chain)` |
| `exitBlockOnFail` | Exit block on failure | `.exitBlockOnFail(chain)` |
| `exitHereIfFailed` | Exit scenario if failed | `.exitHereIfFailed()` |

---

### Simulation Configuration

#### Time Configuration

```java
setUp(...)
    .disablePauses()           // No pauses
    .constantPauses()          // Exact pauses (default)
    .uniformPauses(0.5)        // ±50% variation
    .exponentialPauses()       // Exponential distribution
    .customPauses(session -> 5L)  // Custom function (ms)
    .maxDuration(Duration.ofMinutes(10))  // Max simulation time
```

#### Throttling (Requests per Second)

```java
setUp(...)
    .throttle(
        reachRps(100).in(10),     // Reach 100 RPS in 10s
        holdFor(Duration.ofMinutes(1)),  // Maintain
        jumpToRps(50),            // Jump to 50 RPS
        holdFor(Duration.ofHours(2))
    );
```

---

### Feeder Definition

#### Feeder Types

| Method | Description | Syntax |
|--------|-------------|--------|
| `csv` | CSV file (comma-separated) | `.feed(csv("users.csv"))` |
| `tsv` | TSV file (tab-separated) | `.feed(tsv("users.tsv"))` |
| `ssv` | SSV file (semicolon-separated) | `.feed(ssv("users.ssv"))` |
| `jsonFile` | JSON array file | `.feed(jsonFile("data.json"))` |
| `jsonUrl` | JSON from URL | `.feed(jsonUrl("http://api.com/data"))` |
| `jdbcFeeder` | Database query | `.feed(jdbcFeeder(url, user, pass, sql))` |
| `redisFeeder` | Redis pool | `.feed(redisFeeder(pool, "key"))` |

#### Feeder Options

```java
csv("data.csv")
    .batch(200)      // Load in chunks
    .unzip()         // Decompress .zip/.gz
    .shard()         // Distribute across nodes (Enterprise)
```

#### Feeder Strategies

| Strategy | Behavior |
|----------|----------|
| `.queue()` | Sequential, fails when empty (default) |
| `.random()` | Random with replacement, never fails |
| `.circular()` | Loops forever |
| `.shuffle()` | Random order, fails when empty |

---

### Injection Profiles

#### Open Model (Arrival Rate)

```java
setUp(
    scn.injectOpen(
        nothingFor(4),                              // Pause 4s
        atOnceUsers(10),                            // 10 users instantly
        rampUsers(10).during(5),                    // 10 users over 5s
        constantUsersPerSec(20).during(15),         // 20 users/sec for 15s
        constantUsersPerSec(20).during(15).randomized(),  // Randomized
        rampUsersPerSec(10).to(20).during(10),      // Ramp 10→20 users/sec
        rampUsersPerSec(10).to(20).during(10).randomized(),
        stressPeakUsers(1000).during(20)            // Peak at 1000 users
    )
);
```

#### Closed Model (Concurrent Users)

```java
setUp(
    scn.injectClosed(
        constantConcurrentUsers(10).during(10),     // 10 concurrent for 10s
        rampConcurrentUsers(10).to(20).during(10)   // Ramp 10→20 concurrent
    )
);
```

#### Staircase Pattern

```java
// Open model
incrementUsersPerSec(5.0)
    .times(5)              // 5 levels
    .eachLevelLasting(10)  // 10s each
    .separatedByRampsLasting(10)  // 10s ramps
    .startingFrom(10)      // Start at 10 users/sec

// Closed model
incrementConcurrentUsers(5)
    .times(5)
    .eachLevelLasting(10)
    .separatedByRampsLasting(10)
    .startingFrom(10)
```

---

### Assertions

#### Structure
```java
assertions(
    scope().statistic().metric().condition(threshold)
);
```

#### Scopes

| Scope | Description |
|-------|-------------|
| `global()` | All requests combined |
| `forAll()` | Each individual request |
| `details("RequestName")` | Specific request/group |

#### Statistics

| Statistic | Description |
|-----------|-------------|
| `responseTime()` | Response time in ms |
| `allRequests()` | Total request count |
| `failedRequests()` | Failed request count |
| `successfulRequests()` | Successful count |
| `requestsPerSec()` | Request rate |

#### Response Time Metrics

```java
.min()         // Minimum
.max()         // Maximum
.mean()        // Average
.stdDev()      // Standard deviation
.percentile1() // 50th percentile
.percentile2() // 75th percentile
.percentile3() // 95th percentile
.percentile4() // 99th percentile
.percentile(90.0)  // Custom percentile
```

#### Conditions

```java
.lt(100)           // Less than
.lte(100)          // Less than or equal
.gt(95.0)          // Greater than
.gte(95.0)         // Greater than or equal
.between(100, 200) // Between (inclusive)
.between(100, 200, false)  // Between (exclusive)
.around(100, 10)   // Around 100 ±10
.around(100, 10, false)  // Exclusive bounds
.deviatesAround(100, 5)  // ±5% relative
.is(200)           // Equals
.in(200, 201, 204) // In sequence
```

#### Examples

```java
.assertions(
    global().responseTime().max().lt(100),
    forAll().failedRequests().percent().lte(5.0),
    details("Login").failedRequests().percent().is(0.0),
    details("API").requestsPerSec().between(100.0, 1000.0)
);
```

---

### HTTP Actions

#### HTTP Verbs

```java
http("Name").get("/path")
http("Name").post("/path")
http("Name").put("/path")
http("Name").delete("/path")
http("Name").patch("/path")
http("Name").head("/path")
http("Name").options("/path")
http("Name").httpRequest("CUSTOM", "/path")  // Custom method
```

#### Query Parameters

```java
.queryParam("key", "value")
.multivaluedQueryParam("key", "val1", "val2", "val3")
.queryParamSeq(Seq(("k1", "v1"), ("k2", "v2")))
.queryParamMap(Map.of("k1", "v1", "k2", "v2"))
```

#### Headers

```java
.header("Content-Type", "application/json")
.headers(Map.of("X-Custom", "value", "X-Another", "value2"))
.ignoreProtocolHeaders()  // Ignore protocol defaults
```

#### Authentication

```java
.basicAuth("user", "password")
.digestAuth("user", "password")
.ntlmAuth("user", "password")
.authRealm(realm)  // Custom Realm
.sign(signatureCalculator)  // Custom signing
.signWithOAuth1(consumerKey, secret, token, tokenSecret)
```

#### Request Body

```java
// String body
.body(StringBody("{\"key\":\"value\"}"))
.body(StringBody("#{elExpression}"))

// File body
.body(RawFileBody("file.bin"))
.body(ELFileBody("template.txt"))  // EL-resolved
.body(PebbleBody("template.peb"))  // Pebble template

// Binary
.body(ByteArrayBody(bytes))
.body(InputStreamBody(stream))

// Form data
.formParam("key", "value")
.multivaluedFormParam("tags", "tag1", "tag2")
.formParamSeq(Seq(("k1", "v1"), ("k2", "v2")))
.formParamMap(Map.of("k1", "v1"))
.form(formMap)  // From form check

// Multipart
.multipart()
    .multipartFile("file", "upload.txt")
    .multipartFile("metadata", "meta.json", "application/json")
    .bodyPart(StringBodyPart("field", "value"))
    .bodyPart(RawFileBodyPart("file", "upload.txt"))
    .bodyParts(part1, part2, ...)

// File upload in form
.formUpload("attachment", "file.pdf")

// Transform body/response
.processRequestBody(body -> transform(body))
.transformResponse((response, session) -> transformedResponse)
```

#### Resources & Inference

```java
// Parallel resources
.resources(
    http("CSS").get("/styles.css"),
    http("JS").get("/app.js")
)

// Automatic inference
.inferHtmlResources()
.inferHtmlResources(AllowList(".*\\.css", ".*\\.js"))
.inferHtmlResources(AllowList(".*"), DenyList(".*\\.png"))

// Naming strategies
.nameInferredHtmlResourcesAfterUrlTail()   // Default
.nameInferredHtmlResourcesAfterPath()
.nameInferredHtmlResourcesAfterAbsoluteUrl()
.nameInferredHtmlResourcesAfterRelativeUrl()
.nameInferredHtmlResources(uri -> customName)
```

#### Request Options

```java
.requestTimeout(Duration.ofMinutes(3))
.disableUrlEncoding()  // URL already encoded
.silent()              // Not logged/reported
.notSilent()           // Force logging
```

---

### Checks

#### Check Declaration

```java
.check(
    status().is(200),
    bodyString().contains("success")
)
.ignoreProtocolChecks()  // Ignore protocol defaults
.checkIf("#{condition}")(thenCheck)  // Conditional check
```

#### Extractors

| Extractor | Description |
|-----------|-------------|
| `find` | First match (default) |
| `findAll` | All matches (returns list) |
| `findRandom` | Random match |
| `findRandom(5)` | 5 random matches |
| `findRandom(5, true)` | Fail if < 5 matches |
| `count` | Count of matches |

#### HTTP Checks

```java
// Status & location
status().is(200)
status().in(200, 201, 204)
currentLocation().is("https://...")

// Headers
header("Content-Type").is("application/json")
headerRegex("Set-Cookie", ".*")

// Response time
responseTimeInMillis().lt(1000)

// Body
bodyString()
bodyBytes()
bodyLength()
bodyStream()

// String operations
substring("text")
regex("pattern(\\d+)")
regex("pattern").find(2)  // 2nd occurrence

// XML/HTML
xpath("//element")
xpath("//ns:element", Map.of("ns", "uri"))
css("div.class")
css("a", "href")  // Extract attribute
form("formName")  // Extract all form fields

// JSON
jsonPath("$.user.id")
jsonPath("$.users[*].name").findAll()
jsonpJsonPath("$.data")
jmesPath("users[*].name")
jsonpJmesPath("$.data")

// Checksums
md5()
sha1()
```

#### Check Transformers

```java
// Transform extracted data
jsonPath("$.count")
    .ofInt()
    .transform(count -> count * 2)
    .saveAs("doubled")

// With session access
.transformWithSession((value, session) -> transform(value, session))

// Handle optional
.transformOption(opt -> opt.orElse(defaultValue))
.transformOptionWithSession((opt, session) -> ...)

// Default value
.withDefault("defaultValue")
```

#### Check Verifiers

```java
.is(expected)           // Equals
.not(expected)          // Not equals
.exists()               // Exists (default)
.notExists()            // Doesn't exist
.in(seq)                // In sequence
.optional()             // Never fail
.isNull()               // JSON null
.notNull()              // Not null
```

#### Save to Session

```java
.check(
    jsonPath("$.userId").saveAs("userId"),
    bodyString().saveAs("responseBody")
)
```

---

### HTTP Protocol Configuration

#### URLs

```java
http
    .baseUrl("https://api.example.com")
    .baseUrls("https://api1.com", "https://api2.com")  // Load balancing
    .virtualHost("mobile.github.com")  // Override virtual host
```

#### Proxy

```java
http
    .proxy(Proxy("proxy.example.com", 8080)
        .credentials("user", "pass")
        .socks4()      // SOCKS4 proxy
        .socks5())     // SOCKS5 proxy
    .noProxyFor("localhost", "127.0.0.1")
    .httpsPort(8443)   // HTTPS proxy port
```

#### Common Headers

```java
http
    .acceptHeader("application/json")
    .acceptCharsetHeader("UTF-8")
    .acceptEncodingHeader("gzip, deflate")
    .acceptLanguageHeader("en-US,en")
    .authorizationHeader("Bearer token")
    .connectionHeader("keep-alive")
    .contentTypeHeader("application/json")
    .doNotTrackHeader("1")
    .userAgentHeader("Gatling/3.9")
```

#### Protocol Options

```java
http
    // Redirects
    .disableFollowRedirect()
    .maxRedirects(5)
    .redirectNamingStrategy((uri, originalName, count) -> customName)
    
    // Referer
    .disableAutomaticReferer()
    
    // Warm-up
    .disableWarmUp()
    .warmUp("https://www.google.com")
    
    // Resources
    .inferHtmlResources(AllowList(".*"))
    .nameInferredHtmlResourcesAfterPath()
    
    // Connections
    .maxConnectionsPerHost(10)
    .shareConnections()
    
    // HTTP/2
    .enableHttp2()
    .http2PriorKnowledge(Map.of("host.com", true))
    
    // DNS
    .asyncNameResolution()
    .asyncNameResolution("8.8.8.8", "8.8.4.4")
    .perUserNameResolution()
    .hostNameAliases(Map.of("host.com", List.of("1.2.3.4")))
    
    // Local addresses
    .localAddress("192.168.1.1")
    .localAddresses("192.168.1.1", "192.168.1.2")
    .useAllLocalAddresses()
    .useAllLocalAddressesMatching("192\\.168\\..*")
    
    // SSL
    .perUserKeyManagerFactory(userId -> keyManagerFactory)
    
    // Caching & encoding
    .disableCaching()
    .disableUrlEncoding()
    
    // Silent requests
    .silentUri(".*\\.png")  // Match URL pattern
    .silentResources()      // Silent resource requests
    
    // Authentication
    .basicAuth("user", "pass")
    .digestAuth("user", "pass")
    .ntlmAuth("user", "pass")
    .authRealm(realm)
```

---

### WebSocket Support

#### Basic Operations

```java
ws("WebSocketName")
    .wsName("connection1")  // Multiple connections
    .connect("wss://api.example.com/ws")
    .onConnected(
        sendText("Hello"),
        sendBytes(bytes)
    )
    .close()
```

#### Messages

```java
sendText("#{message}")  // EL string
sendText("static message")
sendBytes(byteArray)
```

#### Checks

```java
.await(5.seconds)(
    checkTextMessage("Response")
        .bodyString().is("expected"),
    checkBinaryMessage("Binary")
        .bodyBytes().length().gt(0)
)
.silent()  // Don't include in stats
```

#### Protocol Configuration

```java
wsBaseUrl("wss://api.example.com")
wsBaseUrls("wss://api1.com", "wss://api2.com")  // Round-robin
wsReconnect()  // Auto-reconnect
wsMaxReconnects(5)
wsAutoReplyTextFrame({ case "ping" => "pong" })  // Scala syntax
wsAutoReplySocketIo4()  // Engine.IO v4 support
```

---

### SSE (Server-Sent Events)

#### Basic Operations

```java
sse("SSEName")
    .sseName("stream1")  // Multiple streams
    .connect("https://api.example.com/events")
    .close()
```

---

### JMS (Jakarta Messaging)

#### Request Types

```java
jms("JMSRequest")
    .send().queue("queueName")
    .send().topic("topicName")
    .send().destination(jmsDestination)
    
    .requestReply()
        .queue("requestQueue")
        .replyQueue("responseQueue")
        .noJmsReplyTo()
        .selector("JMSType = 'response'")
        .trackerQueue("trackerQueue")
        .trackerDestination(jmsDestination)
```

#### Message Types

```java
.textMessage("static")
.textMessage("#{elExpression}")
.textMessage(session -> session.getString("msg"))
.textMessage(ElFileBody("template.txt"))

.bytesMessage(byteArray)
.bytesMessage(RawFileBody("file.bin"))

.mapMessage(Map.of("key", "value"))

.objectMessage(serializableObject)
```

#### Message Properties

```java
.jmsType("messageType")
.property("foo", "bar")
.property("number", 42)
```

#### JMS Checks

```java
.check(
    bodyString().is("expected"),
    bodyBytes().length().is(100),
    bodyJson().path("$.field").is("value"),
    bodyXml().xpath("//element").is("value"),
    jmsProperty("foo").is("bar"),
    jmsProperty("count").ofInt().is(5),
    jmsProperty("correlationId").saveAs("corrId"),
    simpleCheck(message -> message instanceof TextMessage)
)
```

#### JMS Protocol Configuration

```java
jms
    // Connection (required)
    .connectionFactory(
        jmsJndiConnectionFactory
            .connectionFactoryName("ConnectionFactory")
            .url("tcp://localhost:61616")
            .credentials("user", "pass")
            .contextFactory("org.apache.activemq.jndi.ActiveMQInitialContextFactory")
            .property("foo", "bar")
    )
    .connectionFactory(connectionFactory)  // Direct instance
    
    // Authentication
    .credentials("user", "pass")
    
    // Delivery
    .useNonPersistentDeliveryMode()  // Default
    .usePersistentDeliveryMode()
    
    // Listeners
    .listenerThreadCount(5)  // For IBM MQ etc.
    
    // Message matching
    .matchByMessageId()  // Default
    .matchByCorrelationId()  // For ActiveMQ
    .messageMatcher((request, response) -> customMatch)
    
    // Timeout
    .replyTimeout(5000)  // 5 seconds
```

---

### MQTT Support

#### Basic Operations

```java
mqtt("MQTTRequest")
    .subscribe("topic/+/name")
    .publish("topic/name").message(body)
    
    // Non-blocking check
    .expect(5.seconds)
    .expect(5.seconds, "topic")
    .expect(5.seconds, "topic").check(jsonPath("$.status").is("ok"))
    
    // Blocking check
    .await(5.seconds)
    .await(5.seconds, "topic")
    .await(5.seconds, "topic").check(bodyString().contains("response"))
    
    // Wait for pending checks
    .waitForMessages().timeout(Duration.ofSeconds(10))
```

#### MQTT Protocol Configuration

```java
mqtt
    // Version
    .mqttVersion_3_1()
    .mqttVersion_3_1_1()
    
    // Broker
    .broker("localhost", 1883)
    .useTls(true)
    
    // Client
    .clientId("client-123")
    .cleanSession(true)
    .credentials("user", "password")
    .keepAlive(60)  // seconds
    
    // QoS
    .qosAtMostOnce()
    .qosAtLeastOnce()
    .qosExactlyOnce()
    
    // Retain
    .retain(true)
    
    // Last will
    .lastWill("topic", "message")
        .qosAtLeastOnce()
        .retain(false)
    
    // Reconnect
    .reconnectAttemptsMax(5)
    .reconnectDelay(1000)  // ms
    .reconnectBackoffMultiplier(2.0)
    
    // Resend
    .resendDelay(1000)
    .resendBackoffMultiplier(2.0)
    
    // Timeout checks
    .timeoutCheckInterval(Duration.ofSeconds(1))
    
    // Correlation
    .correlateBy(jsonPath("$.correlationId"))
```

---

### EL (Expression Language) Quick Reference

#### Syntax

```java
// Direct attribute
"#{userId}"

// Array/List access
"#{items(0)}"      // First element
"#{items(-1)}"     // Last element

// Map/POJO access
"#{user.name}"
"#{user.address.city}"

// Combined
"#{users(0).name}"
```

#### Built-in Functions

```java
// Collections
"#{items.size()}"      // Size
"#{items.random()}"    // Random element

// Existence
"#{userId.exists()}"      // true if exists
"#{userId.isUndefined()}" // true if not exists

// JSON
"#{data.jsonStringify()}"  // JSON stringify

// Time
"#{currentTimeMillis()}"
"#{currentDate(yyyy-MM-dd HH:mm:ss)}"

// HTML
"#{content.htmlUnescape()}"

// UUID
"#{randomUuid()}"          // Fast, insecure
"#{randomSecureUuid()}"    // Slower, secure

// Numbers
"#{randomInt()}"           // Full range
"#{randomInt(5, 10)}"      // 5 to 9 (right excluded)
"#{randomLong(100, 200)}"
"#{randomDouble(0.0, 1.0)}"
"#{randomDouble(0.0, 1.0, 3)}"  // 3 decimals

// Strings
"#{randomAlphanumeric(10)}"

// Combining
"#{foo(0)(0)}"           // First element of first list
"#{user.lists.random()}" // Random from map key
```

#### Escaping

```java
"\\#{foo}"   // Becomes "#{foo}"
"$$#{foo}"   // Becomes "$value" (if foo=value)
```

---

### Session API

```java
.exec(session -> {
    // Get values
    String value = session.getString("key");
    Integer count = session.getInt("count");
    Boolean flag = session.getBoolean("flag");
    <T> T get(String key);  // Generic
    
    // Set values
    session = session.set("newKey", "newValue");
    session = session.set("count", 42);
    
    // Remove values
    session = session.remove("oldKey");
    
    // Check existence
    boolean exists = session.contains("key");
    
    return session;  // Must return session
});
```

---

### Common HTTP Methods Quick Reference

```java
// GET
http("Name").get("/path")
    .queryParam("key", "value")
    .queryParamMap(Map.of("k1", "v1", "k2", "v2"))
    .header("Accept", "application/json")
    .headers(Map.of("X-Custom", "value"))
    .check(status().is(200))

// POST
http("Name").post("/path")
    .body(StringBody("{\"key\":\"value\"}"))
    .formParam("key", "value")
    .formParamMap(Map.of("k1", "v1"))
    .multipart()
        .multipartFile("file", "upload.txt")
    .header("Content-Type", "application/json")
    .check(status().is(201))

// PUT
http("Name").put("/path")
    .body(StringBody("{\"key\":\"updated\"}"))
    .check(status().is(200))

// DELETE
http("Name").delete("/path")
    .queryParam("id", "123")
    .check(status().is(204))

// PATCH
http("Name").patch("/path")
    .body(StringBody("{\"key\":\"patched\"}"))
    .check(status().is(200))
```

---

### Injection Profile Patterns

#### Load Test Patterns

```java
// Basic load test
setUp(
    rampUsersPerSec(0).to(100).during(Duration.ofMinutes(5)),
    constantUsersPerSec(100).during(Duration.ofMinutes(30))
)

// Stress test
setUp(
    stressPeakUsers(1000).during(Duration.ofMinutes(10))
)

// Endurance test
setUp(
    constantUsersPerSec(50).during(Duration.ofHours(4))
)

// Spike test
setUp(
    atOnceUsers(100),
    nothingFor(Duration.ofMinutes(5)),
    atOnceUsers(500),
    nothingFor(Duration.ofMinutes(2)),
    atOnceUsers(1000)
)

// Step load test
setUp(
    incrementUsersPerSec(10.0)
        .times(5)
        .eachLevelLasting(Duration.ofMinutes(10))
        .separatedByRampsLasting(Duration.ofMinutes(2))
        .startingFrom(5.0)
)
```

#### Concurrent User Patterns

```java
// Constant load
setUp(
    constantConcurrentUsers(100).during(Duration.ofMinutes(30))
)

// Ramp concurrent
setUp(
    rampConcurrentUsers(0).to(100).during(Duration.ofMinutes(10)),
    constantConcurrentUsers(100).during(Duration.ofMinutes(20))
)

// Step concurrent
setUp(
    incrementConcurrentUsers(20)
        .times(5)
        .eachLevelLasting(Duration.ofMinutes(10))
        .separatedByRampsLasting(Duration.ofMinutes(2))
        .startingFrom(10)
)
```

---

### Performance Tips

1. **Use open model** for most realistic load simulation
2. **Enable HTTP/2** for modern APIs: `.enableHttp2()`
3. **Share connections** for high concurrency: `.shareConnections()`
4. **Use async DNS**: `.asyncNameResolution()`
5. **Disable caching** for accurate tests: `.disableCaching()`
6. **Use throttling** for RPS-based tests
7. **Group related requests** for better reporting
8. **Use silent()** for setup/teardown requests
9. **Batch feeders** for large datasets: `.batch(200)`
10. **Use EL expressions** for dynamic data

---

### Common Pitfalls

1. **Don't** name Simulation class starting with `Test` (Maven Surefire issue)
2. **Don't** use SDK components inside functions
3. **Don't** forget to return session in `.exec(session -> ...)`
4. **Do** use proper feeder strategies (circular vs queue)
5. **Do** set realistic pause times
6. **Do** use checks to validate responses
7. **Do** use groups for logical organization
8. **Don't** ignore protocol headers when needed
9. **Do** warm up connections before test
10. **Do** use assertions to validate SLAs

---

## Additional Resources

- **Official Documentation**: https://docs.gatling.io
- **GitHub**: https://github.com/gatling
- **Community Forum**: https://community.gatling.io
- **Gatling Expression Language Reference**: https://docs.gatling.io/concepts/session/el/
- **HTTP Protocol Reference**: https://docs.gatling.io/reference/script/http/protocol/
- **Assertions Reference**: https://docs.gatling.io/concepts/assertions/

---

*Documentation compiled from official Gatling documentation (https://docs.gatling.io)*
*Excludes Enterprise Edition features*
