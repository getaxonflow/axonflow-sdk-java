# AxonFlow Java SDK

Official Java SDK for [AxonFlow](https://getaxonflow.com) - AI Governance Platform for Enterprise LLM Applications.

[![CI](https://github.com/getaxonflow/axonflow-sdk-java/actions/workflows/ci.yml/badge.svg)](https://github.com/getaxonflow/axonflow-sdk-java/actions/workflows/ci.yml)
[![Maven Central](https://img.shields.io/maven-central/v/com.getaxonflow/axonflow-sdk.svg)](https://search.maven.org/artifact/com.getaxonflow/axonflow-sdk)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Upgrade strongly recommended.** AxonFlow ships substantial monthly security and quality hardening; staying on the latest major is the security-supported release line. [Latest release](https://github.com/getaxonflow/axonflow-sdk-java/releases/latest) · [Security advisories](https://github.com/getaxonflow/axonflow-sdk-java/security/advisories)

> **Taking a sponsored workflow to production?**
>
> Choose the path that fits:
> - **Self-serve:** free 90-day [Evaluation License](https://getaxonflow.com/evaluation-license?utm_source=readme_sdk_java_eval)
> - **Paid production program:** [Design Partner or Confidential Pilot](https://getaxonflow.com/design-partner?utm_source=readme_sdk_java)  -  one scoped workflow over 60 or 75 days, founder-led rollout support, upfront conversion pricing, and a fixed decision date; public track from $2,000 or confidential track from $4,000
>
> The paid program requires a dated forcing event, written controls, an executive sponsor, and a technical owner. Prices are subject to eligibility and a signed agreement.

> **Questions or feedback?**
>
> Comment in [GitHub Discussions](https://github.com/getaxonflow/axonflow/discussions/239) or email [hello@getaxonflow.com](mailto:hello@getaxonflow.com) for private feedback.

## Try the hosted connector, no deployment

**AxonFlow Agent Guardrails** is AxonFlow's hosted MCP connector at `https://mcp.getaxonflow.com/mcp`. Add it to your assistant and sign in with your email address. You do not need an AxonFlow deployment, policies or agents first; your first connection creates a Hosted organization with a monthly trial, and no card is needed.

**[Add to Claude](https://claude.ai/directory/axonflow)** · **[Add to Cursor](https://cursor.com/install-mcp?name=axonflow&config=eyJ1cmwiOiJodHRwczovL21jcC5nZXRheG9uZmxvdy5jb20vbWNwIn0%3D)**

It gives your assistant four read-only checks: review an MCP or agent setup for risky tools and secrets written into the configuration, mask personal data and secrets in text, check whether an agent action would be allowed, blocked or need approval (with the rule that decided it), and list the rule sets it checks against.

The connector needs nothing from this SDK: there is nothing to install and no code to write.

Every answer from the connector is **advisory**: it says what AxonFlow's built-in rules would decide. To enforce policy on every call your application makes, use this SDK with an AxonFlow deployment, as described below. See the [connector reference](https://docs.getaxonflow.com/docs/mcp/public-connector/).

---

## How This SDK Fits with AxonFlow

This SDK is a client library for interacting with a running AxonFlow control plane. It is used from application or agent code to send execution context, policies, and requests at runtime.

A deployed AxonFlow platform (self-hosted or cloud) is required for end-to-end AI governance. SDKs alone are not sufficient—the platform and SDKs are designed to be used together.

### See AxonFlow in Action

Videos covering different angles of the platform:

- **[Product demos: Platform + Fraud & Risk](https://getaxonflow.com/demo/?utm_source=github&utm_medium=readme&utm_campaign=product_demo&utm_content=axonflow-sdk-java)** - runtime enforcement, HITL approvals, audit evidence, cost visibility, and agentic payment controls
- **[Community Quickstart walkthrough (2 min)](https://youtu.be/BSqU1z0xxCo)** - governed calls, PII blocking, Gateway Mode with LangChain/CrewAI, and MAP from YAML
- **[Architecture deep dive (12 min)](https://youtu.be/Q2CZ1qnquhg)** - how the control plane works, policy enforcement flow, and multi-agent planning

## Requirements

- Java 11 or higher
- Maven 3.6+ or Gradle 6.0+

## Installation

### Maven

```xml
<dependency>
    <groupId>com.getaxonflow</groupId>
    <artifactId>axonflow-sdk</artifactId>
    <version>9.5.1</version>
</dependency>
```

### Gradle

```groovy
implementation 'com.getaxonflow:axonflow-sdk:9.5.1'
```

## Evaluation Tier (Free License)

Need more capacity than Community without moving to Enterprise? Evaluation uses the same core features with higher limits:

| Limit | Community | Evaluation (Free) | Enterprise |
|-------|-----------|-------------------|------------|
| Tenant policies | 20 | 50 | Unlimited |
| Org-wide policies | 0 | 5 | Unlimited |
| Audit retention | 3 days | 14 days | 3650 days |
| Concurrent executions | 5 | 25 | Unlimited |
| Pending execution approvals | 5 | 25 | Unlimited |
| Evidence export (CSV / JSON) | — | 5,000 records · 14d window · 3/day | Unlimited |
| Policy simulation | — | 300 / day | Unlimited |

Concurrent executions applies to MAP and WCP executions per tenant. Pending execution approvals applies to MAP confirm/step mode and WCP approval queues.

> **Note:** Evidence export and policy simulation are licensed AxonFlow platform capabilities available alongside the SDK on your deployed platform — not language-specific SDK helpers. Access them via the platform API or customer portal. The SDK row is included to show what your licensed deployment unlocks at each tier.

[Get a free Evaluation license](https://getaxonflow.com/evaluation-license?utm_source=readme_sdk_java_eval) · [Run a paid production program](https://getaxonflow.com/design-partner?utm_source=readme_sdk_java_eval) · [Full feature matrix](https://docs.getaxonflow.com/docs/features/community-vs-enterprise?utm_source=readme_sdk_java_eval)

## Hosted without installing the platform

Start at the [AxonFlow website](https://getaxonflow.com/) and follow Hosted signup to the [verified Portal](https://portal.try.getaxonflow.com/hosted/start). Verify your email and activate a plan, then download the Hosted API link command from the Portal. Run it locally and approve its device code from your signed-in owner session. It writes a separate revocable API credential to the protected `~/.config/axonflow/hosted-api.json` file. Use the file's `endpoint`, `clientId`, and `clientSecret` values for SDK configuration; keep the secret out of source control and prompts. A newly registered unpaid Basic account cannot obtain a linked credential through the Portal.

```bash
export AXONFLOW_TRY=1
export AXONFLOW_CLIENT_ID='<linked-client-id>'
export AXONFLOW_CLIENT_SECRET='<linked-client-secret>'
```

Use `AxonFlow.create(AxonFlowConfig.fromEnvironment())` or pass the linked file's `clientId` and `clientSecret` to `AxonFlowConfig.builder()` with its `endpoint` (normally `https://try.getaxonflow.com`). An explicitly configured endpoint takes precedence over `AXONFLOW_TRY=1`, so an existing self-hosted Community client stays on its own Agent. The legacy `AxonFlowTry.register()` overloads now point new Hosted buyers to the Portal; `register(label, endpoint)` remains available for a custom self-hosted Community server. An answered Hosted 402 payment refusal or 429 allowance refusal remains an error, so resolve the plan or allowance before retrying. [Learn more](https://docs.getaxonflow.com/docs/deployment/community-saas).

## Quick Start

### Gateway Mode (Recommended)

Gateway mode provides the most control, allowing you to pre-check requests before making LLM calls:

```java
import com.getaxonflow.sdk.AxonFlow;
import com.getaxonflow.sdk.AxonFlowConfig;
import com.getaxonflow.sdk.types.*;

public class GatewayExample {
    public static void main(String[] args) {
        // Initialize client
        AxonFlow client = AxonFlow.create(AxonFlowConfig.builder()
            .endpoint("https://agent.getaxonflow.com")
            .clientId("your-client-id")
            .clientSecret("your-client-secret")
            .build());

        // Step 1: Pre-check the request
        PolicyApproval approval = client.getPolicyApprovedContext(
            ClientRequest.builder()
                .userPrompt("What are the latest AI regulations?")
                .userId("user-123")
                .sessionId("session-456")
                .metadata(Map.of("source", "web-app"))
                .build()
        );

        // Step 2: Check if request is allowed
        if (approval.isAllowed()) {
            // Make your LLM call here
            String llmResponse = callYourLLM(approval.getModifiedPrompt());

            // Step 3: Audit the response
            ClientResponse response = client.auditLLMCall(
                AuditRequest.builder()
                    .requestId(approval.getRequestId())
                    .llmResponse(llmResponse)
                    .model("gpt-4")
                    .tokenUsage(TokenUsage.builder()
                        .promptTokens(150)
                        .completionTokens(200)
                        .totalTokens(350)
                        .build())
                    .latencyMs(450)
                    .build()
            );

            System.out.println("Response: " + response.getLlmResponse());
        } else {
            System.out.println("Request blocked: " + approval.getBlockedReason());
        }
    }
}
```

### Proxy Mode

Proxy mode is simpler but provides less control - AxonFlow handles the LLM call:

```java
import com.getaxonflow.sdk.AxonFlow;
import com.getaxonflow.sdk.AxonFlowConfig;
import com.getaxonflow.sdk.types.*;

public class ProxyExample {
    public static void main(String[] args) {
        AxonFlow client = AxonFlow.create(AxonFlowConfig.builder()
            .endpoint("https://agent.getaxonflow.com")
            .clientId("your-client-id")
            .clientSecret("your-client-secret")
            .build());

        ClientResponse response = client.proxyLLMCall(
            ClientRequest.builder()
                .userPrompt("Summarize the key points of GDPR compliance")
                .userId("user-123")
                .model("gpt-4")
                .build()
        );

        if (response.isAllowed()) {
            System.out.println(response.getLlmResponse());
        } else {
            System.out.println("Blocked: " + response.getBlockedPolicyName());
        }
    }
}
```

## Configuration

### Builder Pattern

```java
AxonFlowConfig config = AxonFlowConfig.builder()
    .endpoint("https://agent.getaxonflow.com")  // Required
    .clientId("your-client-id")
            .clientSecret("your-client-secret")             // Required for cloud
    .timeout(Duration.ofSeconds(30))            // Default: 60s
    .debug(true)                                // Enable request logging
    .insecureSkipVerify(false)                  // SSL verification (default: false)
    .build();

AxonFlow client = AxonFlow.create(config);
```

### Environment Variables

The SDK supports configuration via environment variables:

| Variable | Description |
|----------|-------------|
| `AXONFLOW_AGENT_URL` | AxonFlow agent URL |
| `AXONFLOW_CLIENT_ID` | OAuth2 client ID for authentication |
| `AXONFLOW_CLIENT_SECRET` | OAuth2 client secret for authentication |
| `AXONFLOW_DEBUG` | Enable debug logging (`true`/`false`) |

## API Reference

### Core Methods

| Method | Description |
|--------|-------------|
| `getPolicyApprovedContext(request)` | Pre-check request against policies (Gateway Mode step 1) |
| `auditLLMCall(request)` | Audit LLM response (Gateway Mode step 2) |
| `proxyLLMCall(request)` | Execute query through proxy (Proxy Mode) |
| `healthCheck()` | Check agent health status |

### Multi-Agent Planning (MAP)

```java
// Generate a plan
PlanRequest planRequest = PlanRequest.builder()
    .goal("Research and summarize AI regulations")
    .domain("legal")
    .userId("user-123")
    .maxSteps(5)
    .build();

PlanResponse plan = client.generatePlan(planRequest);

// Execute a plan step
StepExecutionRequest stepRequest = StepExecutionRequest.builder()
    .planId(plan.getPlanId())
    .stepIndex(0)
    .build();

StepExecutionResponse result = client.executeStep(stepRequest);

// Get plan status
PlanStatusResponse status = client.getPlanStatus(plan.getPlanId());
```

### MCP Connectors

```java
// Query an MCP connector
MCPQueryRequest query = MCPQueryRequest.builder()
    .connectorName("amadeus-flights")
    .operation("search")
    .parameters(Map.of(
        "origin", "JFK",
        "destination", "LAX",
        "date", "2024-03-15"
    ))
    .build();

MCPQueryResponse response = client.queryConnector(query);
```

### MCP Policy Features (v3.2.0)

**Exfiltration Detection** - Prevent large-scale data extraction:

```java
// Query with exfiltration limits (default: 10K rows, 10MB)
MCPQueryResponse response = client.queryConnector(query);

// Check exfiltration info
PolicyInfo.ExfiltrationCheck exCheck = response.getPolicyInfo().getExfiltrationCheck();
if (exCheck.isExceeded()) {
    System.out.println("Limit exceeded: " + exCheck.getLimitType());
    // LimitType: "rows" or "bytes"
}

// Configure: MCP_MAX_ROWS_PER_QUERY=1000, MCP_MAX_BYTES_PER_QUERY=5242880
```

**Dynamic Policy Evaluation** - Orchestrator-based rate limiting, budget controls:

```java
// Response includes dynamic policy info when enabled
PolicyInfo.DynamicPolicyInfo dynamicInfo = response.getPolicyInfo().getDynamicPolicyInfo();
if (dynamicInfo.isOrchestratorReachable()) {
    System.out.println("Policies evaluated: " + dynamicInfo.getPoliciesEvaluated());
    for (PolicyMatch match : dynamicInfo.getMatchedPolicies()) {
        System.out.println("  " + match.getPolicyName() + ": " + match.getAction());
    }
}

// Enable: MCP_DYNAMIC_POLICIES_ENABLED=true
```

### Policy Management

```java
// List policies
List<Policy> policies = client.listPolicies();

// Get specific policy
Policy policy = client.getPolicy("sql-injection-prevention");
```

## AuthZEN-native authorization (ADR-065)

`POST /api/v1/access/evaluation` is the AuthZEN-shaped authorization surface. It is the surface to write **new** integrations against: at v11 the engine behind it becomes the ADR-065 Policy Decision Point with no wire change, so an integration written against it migrates once rather than twice. Nothing here is deprecated — the existing decision surface stays wire-stable through all of v11. See `docs/AUTHZEN_MIGRATION_DRAFT.md`.

```java
import com.getaxonflow.sdk.authzen.*;

AuthZENDecision decision =
    client.evaluate(
        AuthZENEvaluation.of(
                new AuthZENSubject("gateway", "llm-gateway-01"),
                new AuthZENAction("llm.completion"),
                new AuthZENResource("llm", "llm"))
            .query(Attribute.known(userPrompt))
            .correlation("x-session-id", Attribute.known(sessionId))
            .build());

if (!decision.isAllowed()) {
    throw new IllegalStateException("blocked: " + decision.getState() + " (" + decision.getCategory() + ")");
}
for (AuthZENObligation obligation : decision.getMandatoryObligations()) {
    // An allow with an undischarged mandatory obligation is NOT an allow.
    discharge(obligation);
}
```

`evaluateAll` takes several preconditions of **one** operation and returns **one** decision: the entries combine to the least permissive outcome, so one denied entry denies the operation. An API returning a list would invite a caller to act on the entry it liked.

### Known gotchas

**A resolved attribute has three states, and `Optional` carries two.** Every attribute bag — `subject.properties`, `action.properties`, `resource.properties`, and `context` — holds `Attribute<T>` values, not nullable ones:

| | meaning | wire | outcome |
|---|---|---|---|
| `Attribute.known(v)` | the source answered with `v` | the member, with its value | evaluated |
| `Attribute.absent()` | the source answered: there is no value | the MEMBER is omitted from the bag; the bag itself is still sent, so `properties` arrives as `{}` | evaluated; a fact with no value changes nothing |
| `Attribute.unknown(why)` | the source **could not answer** | never reaches the wire | `AuthZENUnresolvedException`, before the round trip, NOT retryable |

Absent and unknown are not the same event. Dropping an unknown attribute from the request would obtain a decision that weighed every attribute except the one nobody could read — and report it as complete. That is the exact failure the server refuses on its side of the wire ("accepting it would report that it was considered when it was not"); `Attribute` is the same refusal on yours. Read a value with `Attribute.fold`, which does not compile until you have said what all three states mean; `asKnown()` collapses two of them and is for logging.

**A later write never overwrites an unresolved attribute.** `query(...)` and `correlation(...)` decline a write over an `Attribute.unknown`, at both the bag and the leaf, so a caller that recorded "nobody could read the request body" and then wrote a recovered partial query does not end up sending a complete-looking envelope. The declined write is not silent: the surviving unknown refuses the envelope at its own pointer, carrying the reason. `AttributeMap.put` is the ordinary map write and DOES replace - use `record` if you want the rule. Replacing the whole bag with `setContext(...)` replaces its contents, as any assignment does.

**Only one refusal code is worth retrying.** `AuthZENEvaluationException.isRetryable()` is the whole set in one place: a refusal only when its code is `evaluation_unavailable`; a transport failure with a `5xx`, a `429`, or no response at all; never an unreadable profile (retrying cannot make an older SDK able to read a newer one), never an unusable response, and never a `4xx` naming the caller's credentials. Every other refusal code names something about the request, which will not change on a retry.

This surface does **not** go through the client's `RetryConfig`. That executor is wired to the proxy path's request type, and retrying an authorization decision on your behalf is a policy decision this SDK does not make for you - a retried allow is a second evaluation the audit trail did not ask for. Retry is yours, guided by `isRetryable()`.

**A refusal is not a denial.** `decision: false` says the request was evaluated and denied. A refusal says it was never evaluated. They arrive as different things — a returned `AuthZENDecision` versus a thrown `AuthZENRefusedException` — so no caller branch can conflate an auth failure, a malformed envelope or an outage with a policy denial.

**A local refusal names the same MEMBER the server would.** The SDK validates before sending, and a local refusal carries the JSON Pointer the server would have sent for the same bytes - verified against a live server by `runtime-e2e/authzen_evaluation`. The CODE may be narrower on the server side, and that is not a defect in either: this client knows only that a required member is missing and says `incomplete_evaluation`, while the server additionally knows which values it can evaluate and narrows the same condition to `unsupported_subject` with a `supported` list. Branch on `getPointer()` for "which member"; read the code as the server's more specific reading when there is one.

**`isAllowed()` requires the state, not just the boolean.** It is true only when the collapsed boolean *and* the four-valued operational state both say `ALLOW`. A body where they disagree, one carrying no profile payload at all, or one written in a profile this build cannot read never becomes a decision — it becomes an exception. There is no path that returns an allow the SDK could not fully read.

**The WIRE TYPES are generated, never hand-written.** Every file in `com.getaxonflow.sdk.authzen` carrying the `Code generated by` header - the 13 wire types, the 6 enum classes and `AuthZENContract` - is emitted from `testdata/authzen-surface.json`, the platform's canonical contract artifact. Regenerate with `./scripts/gen-authzen-types.sh`; `mvn test` fails if a committed one is not what the artifact generates, and fails again if one is left behind after the contract stops describing it.

The rest of the package is hand-written and is meant to be edited: `Attribute`, `AttributeValue`, `AttributeMap`, `AuthZENDecision`, `AuthZENEvaluation`, `AuthZENRefusals`, and the six exception types (`AuthZENEvaluationException` and its five subclasses).

### PEP capability handshake (v10.4.0+)

A platform from v10.4.0 lets an enforcement point declare, on each call, the exact obligation types and schema versions it can discharge. Build the declaration once and give it to the client:

```java
PEPHandshake declared =
    PEPHandshake.of(
        "checkout-gateway", // names this enforcement point within your credential
        "https://pep.example.com", // what a decision proof is bound to
        List.of(PEPCapability.of(AuthZENObligationType.FIELD_REDACT, 1)));

AxonFlow client =
    AxonFlow.create(
        AxonFlowConfig.builder()
            .endpoint("...")
            .clientId("...")
            .clientSecret("...")
            .pepHandshake(declared)
            .build());

DecideResponse decision = client.decide(request); // carries X-Axonflow-PEP-Handshake
```

The client sends it on every call to a plane that reads it: `decide`, the engine round-trip of `fulfillRequest` and `decideAndFulfill`, `evaluate` and `evaluateAll`, `mcpCheckInput` and `mcpCheckOutput` (and their `checkTool*` aliases), and the gateway pre-check (`getPolicyApprovedContext`, `preCheck`), the async forms included. It does **not** send it to `proxyLLMCall` (`/api/request`), the OpenAI-compatible route or any other route, because none of them reads it.

One process can be two enforcement points: a request path and a response path that discharge different obligations. `client.withPEPHandshake(other)` derives a client presenting `other` in place of the client's declaration. Like `asUser`, it shares the parent's connection pool, so never close a derived client.

- **There is no default.** A client given no declaration sends no header. From v11.0.0 an absent declaration has a consequence: on both editions, a decide under an organization's redact override refuses a caller that does not declare redaction, so declare what your enforcement point discharges. `List.of()` declares that the enforcement point discharges nothing; a null list is refused.
- **What a declaration changes.** On an Enterprise deployment, an allow verdict carrying a mandatory obligation the declared set cannot discharge becomes a deny, so declare every obligation your enforcement point carries out, and only those. A Community deployment records the declaration without denying on it, and drops any capability in a family it does not issue.
- **Refused before it is sent.** `PEPHandshake.of` and `PEPCapability.of` apply the platform's own rules and throw `PEPHandshakeException` naming the member at fault (`getPointer()` is `/pep_id`, `/audience` or `/capabilities`), instead of the first governed call coming back `400`. A `PEPHandshake` is immutable and computes its header once, so every request carries exactly the value that was validated.

## The v11.0.0 platform

What each part of this SDK needs from the platform:

| Chapter | Platform minimum |
|---|---|
| [PEP capability handshake](#pep-capability-handshake-v1040) (`pepHandshake`, `withPEPHandshake`) | v10.4.0: every plane that reads the header records it; an older platform ignores it |
| [Typed policy authoring](#typed-policy-authoring-v1100) (`typedPolicies()`) | v11.0.0 |
| Decision provenance (`getEngine()`, `getSubjectType()`, `getPolicyBundle()`, `getPolicyIdentities()` and the rest) | v11.0.0; against an older platform they read null or empty |
| Route deprecation reports (`onRouteDeprecation`) | v11.0.0 stamps the legacy policy routes |
| The legacy policy write freeze (`LegacyPolicyWriteFrozenException`) | v11.0.0 |

Upgrade the SDK before the platform: from v11.0.0, a decide under an organization's redact override refuses a caller that does not declare redaction, and only a release that sends the handshake can declare it. Against an older platform the SDK works unchanged.

## Typed policy authoring (v11.0.0+)

A v11 platform authors policy as a typed document: validated, published as a signed artifact pinned by its digest, and promoted to active. `client.typedPolicies()` reaches the six routes the agent proxies under `/api/v1/typed-policies`:

```java
AxonFlow.TypedPoliciesNamespace typed = client.typedPolicies();
TypedAuthoringEdition edition = typed.edition(); // what this deployment may author
TypedPolicyValidation validation = typed.validate(document, fixtures); // every finding
TypedPolicyPublication published = typed.publish(document, fixtures); // signed, pinned by digest
typed.activate(published.getDigest(), null); // promote to active
Optional<ActiveTypedPolicy> active = typed.active(); // the signed source in force, if any
TypedPolicySystemCorpus system = typed.system(); // the platform's own controls
```

- **Activation promotes.** A digest whose version does not advance past the active one is refused. Rolling back to an earlier document, and withdrawing the active one, are operations of the customer portal behind its session; the agent does not proxy them, so the SDK has no method for either.
- **Activation replaces the organization template.** Activating a document that omits the organization template's controls removes those controls for the organization. The template's controls carry the destructive-command blocks, DROP and TRUNCATE prevention and the blocking SQL-injection rows. `publish()` and `activate()` report which ones a document omits as `getTemplateOmissions()`, and the example prints that report. The publish fixture the example uses is a minimal example, not a starting point for production: it omits all of them.
- **The agent stamps the organization and the author.** The platform signs the caller as author whatever the document names. The organization is the one your credentials resolve to; on Community it is the deployment's (`ORG_ID`). A client derived with `asUser` has its own namespace, and its user token is the caller.
- **Refusals are typed.** Every refusal is a `TypedPolicyRefusalException` with the HTTP status, the platform's reason (such as `publication_refused`, `activation_refused` or `tier_limit`), any findings, `getPolicy()` for the policy a tier refusal names, and `getRetryAfter()` when the refusal is retryable; a 401 is the client's `AuthenticationException`. On an edition with separation of duties, publishing refuses with the finding code `APPROVER_IS_AUTHOR`: the route names no approver, and such a deployment approves in the customer portal.
- **`active()` is empty only for the platform's `nothing_active`.** Any other 404, from a platform before v11.0.0 or an endpoint that is not an agent, throws `TypedPolicyRefusalException` with status 404. A v11.0.0 platform answers a document store it cannot read with 503 `storage_unavailable`, which throws `TypedPolicyRefusalException` too (getaxonflow/axonflow-enterprise#4255).
- **The document is the authoring model itself,** a `Map<String, Object>` rather than Java types, so a field the policy vocabulary gains is authorable without an SDK release. A null fixtures list sends none; an empty one sends `[]`. `validate` answers identically on every edition; the edition's boundary is applied when you publish.
- **System controls are changed in the document, not per policy.** A v11.0.0 platform retires per-policy overrides: `createPolicyOverride` and `deletePolicyOverride` answer 409 `LEGACY_POLICY_WRITE_FROZEN` (agent-api's `PerPolicyOverrideRetired` response), and a system control is enabled, disabled or re-actioned in the organization's typed document, in its `system_controls` section.

## v11.0.0 deprecations

A v11.0.0 platform deprecates its legacy policy routes and removes them in v11.1. Every response from them carries `X-AxonFlow-Removed-In: v11.1` and a successor `Link` naming `/api/v1/typed-policies`, plus an RFC 9745 `Deprecation` header once v11.0.0 is tagged, and the client reports each such route once through `AxonFlowConfig.Builder.onRouteDeprecation` (or logs it once at WARN when that is unset). A client derived with `asUser` shares that record, so a route is reported once per client family, and a route whose path carries an id is reported as its template, such as `POST /api/v1/static-policies/{id}/override`.

- **Policy simulation.** `simulatePolicies`, `getPolicyImpactReport` and `detectPolicyConflicts`, and their `Async` forms, are `@Deprecated` and keep answering until v11.1, but on a v11.0.0 platform their results come from the legacy engine, which no longer decides, so they do not predict what the platform enforces; policy is authored and tested through `client.typedPolicies()` (see [Typed policy authoring](#typed-policy-authoring-v1100)).
- **The other legacy policy routes.** The SDK's other methods on `/api/v1/static-policies` and `/api/v1/dynamic-policies` reach routes the platform stamps and removes the same way (it stamps its other legacy families too). The client reports each at runtime; those methods are not marked `@Deprecated` in this release.
- **Per-policy overrides.** A v11.0.0 platform retires them: `createPolicyOverride` and `deletePolicyOverride` throw a `LegacyPolicyWriteFrozenException` (409, `LEGACY_POLICY_WRITE_FROZEN`) whose message names the typed policy route, where a system control is changed in the organization's typed document.

## Reading decisions: who is asking decides what comes back

`explainDecision` and `listDecisions` — and the audit reads — are scoped to the
**per-user identity** you present, not to the tenant credential. Since platform
#2922:

| What you present | What an enterprise stack returns |
|---|---|
| a tenant-wide role (`admin`, `owner`, `policy_admin`) | the whole tenant |
| any other identity (`developer`, `viewer`) | only the rows attributed to it |
| **no identity** | **nothing at all** — every list is empty, every explain is not-found |

`clientId`/`clientSecret` authenticate the **organization**. They do not say who
is asking, so on their own they land in the third row. Community and
Community-SaaS deployments are single-operator and read tenant-wide with no
identity needed.

```java
AxonFlow client = AxonFlow.create(
    AxonFlowConfig.builder()
        .endpoint("http://localhost:8080")
        .clientId(System.getenv("AXONFLOW_CLIENT_ID"))
        .clientSecret(System.getenv("AXONFLOW_CLIENT_SECRET"))
        .userToken(System.getenv("AXONFLOW_USER_TOKEN"))   // the per-user identity
        .build());

// Per call:
DecisionExplanation exp = client.explainDecision(decisionId, usersToken);

// Or, for a process acting on behalf of several people, derive a client bound
// to one person. Unlike the per-call overload, which only the read methods
// have, this reaches EVERY method.
List<DecisionSummary> rows = client.asUser(alicesToken).listDecisions(null);
```

The token is a per-user JWT — minted by the customer portal's user-token API, or
for local testing by `scripts/generate-jwt.sh --kind user`. It is **not** the
tenant JWT and not `clientSecret`. It is sent as `X-User-Token`, is never
logged, never reaches telemetry, and is never sent to any origin but the
configured endpoint.

### Telling the outcomes apart

"Not found", "not yours" and "no identity resolved" used to arrive as the same
`404`, and an unscoped list arrived as an ordinary empty page. Both now carry a
cause:

```java
try {
    List<DecisionSummary> decisions = client.listDecisions(null);
} catch (ReadScopeException e) {
    if (e.isIdentityMissing()) {
        // The platform resolved no identity, so it returned zero rows by
        // construction. The empty answer was never evidence about your data.
    }
}
```

`explainDecision` is where the other scope shows up. Under `own-rows` the
platform answers "not attributed to you" and "not there at all" with the **same
404**, deliberately, so that a miss cannot be used to probe for another user's
rows — the exception reports the scope the read ran under, never a claim about
what exists.

> **A valid token can still resolve to nobody.** The platform reserves the whole
> of `@axonflow.local` and `@axonflow.internal` for *shared* identities and
> censuses them to nothing before scoping. A correctly-signed developer token
> minted at `demo-user@axonflow.local` — which is `generate-jwt.sh`'s own
> default — reads zero rows and reports `isIdentityMissing()`, exactly like no
> token at all. Mint per-user identities at a real domain.

> **Setting `userToken` affects more than reads.** The header rides every
> request and the agent validates it on every route it proxies — not just the
> scoped reads. A stale or rotated token therefore turns `listConnectors`,
> `installConnector` and policy CRUD into `401`s rather than merely unscoping a
> read. That is the correct, fail-closed direction, but it puts this value in
> the same rotation story as `clientSecret`.

## Error Handling

The SDK provides typed exceptions for different error scenarios:

```java
try {
    PolicyApproval approval = client.getPolicyApprovedContext(request);
} catch (AxonFlowAuthenticationException e) {
    // Invalid or missing credentials
    System.err.println("Authentication failed: " + e.getMessage());
} catch (AxonFlowRateLimitException e) {
    // Rate limit exceeded
    System.err.println("Rate limited. Retry after: " + e.getRetryAfterSeconds() + "s");
} catch (AxonFlowValidationException e) {
    // Invalid request parameters
    System.err.println("Validation error: " + e.getMessage());
} catch (AxonFlowNetworkException e) {
    // Network/connectivity issues
    System.err.println("Network error: " + e.getMessage());
} catch (AxonFlowException e) {
    // Other SDK errors
    System.err.println("Error: " + e.getMessage());
}
```

## Retry Configuration

The SDK includes automatic retry with exponential backoff. The retry policy
itself is not configurable per HTTP status — retries fire on connect/timeout
errors, `5xx` server errors, and ordinary `429 Too Many Requests` capacity responses. An answered Hosted monthly-governance-cap 429 is terminal, including when the Agent's tier-limit header survives a truncated body. Authentication
failures (`401`/`403`), policy violations, and other `4xx` client errors are
always terminal and never retried (see `RetryExecutor.isRetryable`). This
contract is locked in as a regression test for
[getaxonflow/axonflow-enterprise#2275](https://github.com/getaxonflow/axonflow-enterprise/issues/2275)
— a retry storm on `401` against a misconfigured agent.

The `RetryConfig.Builder` exposes the following knobs:

- `enabled(boolean)` — turn retries off entirely (defaults to `true`).
- `maxAttempts(int)` — total attempts including the first, `1`–`10` (default `3`).
- `initialDelay(Duration)` — base delay before the second attempt (default `1s`).
- `maxDelay(Duration)` — cap on the exponential backoff (default `30s`).
- `multiplier(double)` — backoff multiplier, ≥ `1.0` (default `2.0`).

```java
import java.time.Duration;

AxonFlowConfig config = AxonFlowConfig.builder()
    .endpoint("https://agent.getaxonflow.com")
    .clientId("your-client-id")
    .clientSecret("your-client-secret")
    .retryConfig(RetryConfig.builder()
        .maxAttempts(3)
        .initialDelay(Duration.ofMillis(100))
        .maxDelay(Duration.ofSeconds(5))
        .multiplier(2.0)
        .build())
    .build();
```

## Response Caching

Enable caching for repeated policy checks:

```java
AxonFlowConfig config = AxonFlowConfig.builder()
    .endpoint("https://agent.getaxonflow.com")
    .clientId("your-client-id")
            .clientSecret("your-client-secret")
    .cacheEnabled(true)
    .cacheTtl(Duration.ofMinutes(5))
    .cacheMaxSize(1000)
    .build();
```

## LLM Interceptors

The SDK provides interceptors for wrapping OpenAI and Anthropic API calls with automatic governance, enabling transparent policy enforcement without changing your application code.

### OpenAI Interceptor

```java
import com.getaxonflow.sdk.AxonFlow;
import com.getaxonflow.sdk.AxonFlowConfig;
import com.getaxonflow.sdk.interceptors.*;

// Initialize AxonFlow client
AxonFlow axonflow = AxonFlow.create(AxonFlowConfig.builder()
    .endpoint("https://agent.getaxonflow.com")
    .clientId("your-client-id")
            .clientSecret("your-client-secret")
    .build());

// Create interceptor
OpenAIInterceptor interceptor = OpenAIInterceptor.builder()
    .axonflow(axonflow)
    .userToken("user-123")
    .asyncAudit(true)  // Fire-and-forget audit logging
    .build();

// Wrap your OpenAI call
ChatCompletionResponse response = interceptor.wrap(request -> {
    // Your actual OpenAI SDK call here
    return yourOpenAIClient.createChatCompletion(request);
}).apply(ChatCompletionRequest.builder()
    .model("gpt-4")
    .addUserMessage("Hello, world!")
    .temperature(0.7)
    .maxTokens(1024)
    .build());

// Or use the static wrapper for one-off calls
ChatCompletionResponse response = OpenAIInterceptor.wrapChatCompletion(
    axonflow,
    "user-123",
    request -> yourOpenAIClient.createChatCompletion(request)
).apply(request);
```

### Anthropic Interceptor

```java
import com.getaxonflow.sdk.interceptors.AnthropicInterceptor;
import com.getaxonflow.sdk.interceptors.AnthropicInterceptor.*;

// Create interceptor
AnthropicInterceptor interceptor = AnthropicInterceptor.builder()
    .axonflow(axonflow)
    .userToken("user-123")
    .build();

// Wrap your Anthropic call
AnthropicResponse response = interceptor.wrap(request -> {
    // Your actual Anthropic SDK call here
    return yourAnthropicClient.createMessage(request);
}).apply(AnthropicRequest.builder()
    .model("claude-3-sonnet-20240229")
    .maxTokens(1024)
    .system("You are a helpful assistant.")
    .addUserMessage("Hello, Claude!")
    .temperature(0.7)
    .build());
```

### Async Support

Both interceptors support async operations with `CompletableFuture`:

```java
// Async OpenAI call
CompletableFuture<ChatCompletionResponse> future = interceptor.wrapAsync(
    request -> yourOpenAIClient.createChatCompletionAsync(request)
).apply(request);

future.thenAccept(response -> {
    System.out.println("Response: " + response.getContent());
});
```

### Policy Violations

When a request is blocked by policy, the interceptor throws a `PolicyViolationException`:

```java
try {
    ChatCompletionResponse response = interceptor.wrap(openaiCall).apply(request);
} catch (PolicyViolationException e) {
    System.err.println("Blocked by policy: " + e.getPolicyName());
    System.err.println("Reason: " + e.getBlockReason());
}
```

## Thread Safety

The `AxonFlow` client is thread-safe and designed for reuse. Create a single instance and share it across your application:

```java
// Create once at application startup
AxonFlow client = AxonFlow.create(config);

// Reuse across threads
executorService.submit(() -> client.proxyLLMCall(request1));
executorService.submit(() -> client.proxyLLMCall(request2));
```

## Logging

The SDK uses SLF4J for logging. Add your preferred logging implementation:

```xml
<!-- Logback -->
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.4.14</version>
</dependency>
```

Enable debug logging for request/response details:

```java
AxonFlowConfig config = AxonFlowConfig.builder()
    .endpoint("https://agent.getaxonflow.com")
    .debug(true)
    .build();
```

## Spring Boot Integration

See our [Spring Boot Integration Guide](https://docs.getaxonflow.com/docs/sdk/java-getting-started) for:

- Auto-configuration
- Spring Security integration
- Request interceptors
- Health indicators

## Examples

Complete working examples for all features are available in the [examples folder](https://github.com/getaxonflow/axonflow/tree/main/examples).

Runnable in this repository, against a live agent:

```bash
mvn -q -DskipTests -DskipUnitTests=true install  # put the SDK on the local classpath
AXONFLOW_AGENT_URL=http://localhost:8080 \
  mvn -q -f examples/pep-handshake/pom.xml compile exec:java  # the PEP capability handshake
AXONFLOW_AGENT_URL=http://localhost:8080 AXONFLOW_TYPED_POLICY_PUBLISH=1 \
  mvn -q -f examples/typed-policies/pom.xml compile exec:java  # validate, publish, activate
AXONFLOW_AGENT_URL=http://localhost:8080 \
  mvn -q -f examples/authzen/pom.xml compile exec:java  # AuthZEN: 9 steps, 4 of them refusals
```

Run `pep-handshake` before `typed-policies`. After a document with an organization-scope constraint is activated, a decide that does not supply the attribute the constraint conditions on is denied fail-closed with reasons ["unknown_constraint"]; supply the attribute or run the example on a fresh stack. From v11.0.0 the deny's first reason is that code, followed by one naming each constraint it could not evaluate and the attribute it needed (getaxonflow/axonflow-enterprise#4247). On Enterprise the client id is the organization id and the secret its license key; a Community deployment accepts any credentials.

### Community Features

```java
// PII Detection - Automatically detect sensitive data
PolicyApproval result = client.getPolicyApprovedContext(
    ClientRequest.builder()
        .userPrompt("My SSN is 123-45-6789")
        .userId("user-123")
        .build()
);
// result.isAllowed() = true, result.requiresRedaction() = true (SSN detected)

// SQL Injection Detection - Block malicious queries
PolicyApproval result = client.getPolicyApprovedContext(
    ClientRequest.builder()
        .userPrompt("SELECT * FROM users; DROP TABLE users;")
        .userId("user-123")
        .build()
);
// result.isAllowed() = false, result.getBlockedReason() = "SQL injection detected"

// Static Policies - List and manage built-in policies
List<Policy> policies = client.listPolicies();
// Returns: [Policy{name="pii-detection", enabled=true}, ...]

// Dynamic Policies - Create runtime policies
client.createDynamicPolicy(DynamicPolicyRequest.builder()
    .name("block-competitor-queries")
    .conditions(Map.of("contains", List.of("competitor", "pricing")))
    .action("block")
    .build());

// MCP Connectors - Query external data sources
MCPQueryResponse resp = client.queryConnector(MCPQueryRequest.builder()
    .connectorName("postgres-db")
    .operation("query")
    .parameters(Map.of("sql", "SELECT name FROM customers"))
    .build());

// Multi-Agent Planning - Orchestrate complex workflows
PlanResponse plan = client.generatePlan(PlanRequest.builder()
    .goal("Research AI governance regulations")
    .domain("legal")
    .build());
StepExecutionResponse result = client.executePlan(plan.getPlanId());

// Audit Logging - Track all LLM interactions
client.auditLLMCall(AuditRequest.builder()
    .requestId(approval.getRequestId())
    .llmResponse(llmResponse)
    .model("gpt-4")
    .tokenUsage(TokenUsage.builder()
        .promptTokens(100)
        .completionTokens(200)
        .totalTokens(300)
        .build())
    .latencyMs(450)
    .build());
```

### Enterprise Features

These features require an AxonFlow Enterprise license:

```java
// Code Governance - Automated PR reviews with AI
PRReviewResponse prResult = client.reviewPullRequest(PRReviewRequest.builder()
    .repoOwner("your-org")
    .repoName("your-repo")
    .prNumber(123)
    .checkTypes(List.of("security", "style", "performance"))
    .build());

// Cost Controls - Budget management for LLM usage
Budget budget = client.getBudget("team-engineering");
// Returns: Budget{limit=1000.00, used=234.56, remaining=765.44}

// MCP Policy Enforcement - Automatic PII redaction in connector responses
MCPQueryResponse resp = client.queryConnector(query);
// resp.getPolicyInfo().isRedacted() = true
// resp.getPolicyInfo().getRedactedFields() = ["ssn", "credit_card"]
```

For enterprise features, contact [sales@getaxonflow.com](mailto:sales@getaxonflow.com).

## Telemetry

This SDK sends anonymous usage telemetry (SDK version, OS, enabled features) to help improve AxonFlow.
No prompts, payloads, or PII are ever collected. Opt out: `AXONFLOW_TELEMETRY=off`.

`AXONFLOW_TELEMETRY=off` is the **sole opt-out lever** as of v8.0. The
v7.x `telemetry(Boolean)` config-builder method has been removed; the
previous silent suppression of sandbox-mode pings has also been removed
(sandbox-mode pings now fire and are tagged `stream="sandbox"` so
they're distinguishable from production heartbeat).

### Scope of `AXONFLOW_TELEMETRY=off`

`AXONFLOW_TELEMETRY=off` disables the anonymous SDK heartbeat (version, OS, architecture). On **self-hosted** and **in-VPC** deployments, that heartbeat is the only data the SDK sends to AxonFlow, so setting `=off` means we receive nothing. On **Community SaaS** (`try.getaxonflow.com`) the hosted service also processes operational data — registrations, audit logs, policy enforcement records, workflow state, plan data, and request-header metadata aggregated for usage analytics — as part of running the platform; that operational data flow is governed by the [Privacy Policy](https://getaxonflow.com/privacy/), not by `AXONFLOW_TELEMETRY`.

### Platform licence tier (`license_tier`)

Each heartbeat also reports the licence tier of the AxonFlow platform the SDK is configured to talk to — for example `community`, `evaluation`, `Enterprise`, or the transient `starting` while a platform is still booting. This lets us tell an enterprise-licensed deployment apart from an unlicensed community one in aggregate adoption figures, which the heartbeat previously could not distinguish.

What is and is not collected:

- **Collected:** the coarse tier string only.
- **Not collected:** your licence key, its expiry, its seat or node count, your organisation's name, and any other licence detail. The SDK never reads your licence key.

The value is read from the `tier` field of the platform's own `/health` response — the same response the heartbeat already fetches to report the platform version, and an endpoint that returns this field to any caller without authentication. **No additional network request is made, and the SDK gains no access to anything `/health` does not already return.**

**This is an adoption-analytics signal, not an entitlement one.** The value is whatever the platform at your configured endpoint reported about itself, relayed unchanged: the SDK derives nothing and verifies nothing, and the receiver cannot verify the relay either. Whoever operates that endpoint controls the value completely, so it must never gate entitlement, unlock a feature, or enter any authorization or billing decision. It is used only for aggregate adoption figures.

The field is **omitted entirely** whenever the tier could not be determined — the platform is unreachable, returns an error, returns an unparseable body, or returns no `tier` field. It is never defaulted to a guessed value, so an absent field means "not known", never "community".

`AXONFLOW_TELEMETRY=off` suppresses this field along with the rest of the heartbeat.

### Platform build and deployment mode (`edition`, `platform_deployment_mode`)

Each heartbeat also reports which **build** the connected platform is running (`edition`: `community` or `enterprise`) and the platform's **own deployment mode** (`platform_deployment_mode`). Neither is derivable from the other or from the licence tier — the Community SaaS fleet runs the *enterprise* build against the *community-saas* schema.

Both are read from the platform's own `/health` response — the **same response** the heartbeat already fetches for the platform version and licence tier. **No additional network request is made.** Both are **omitted entirely** when the platform did not report them; an absent field means "not known" and is never defaulted.

These are adoption-analytics signals, **not entitlement ones**: whoever operates your configured endpoint controls both values and the SDK verifies neither.

> One naming caution for anyone reading raw payloads: the heartbeat's own `deployment_mode` field is a **different** dimension — a coarse topology this SDK derives from the endpoint URL you configured. The platform's own mode travels as `platform_deployment_mode`.

### Declaring a framework adapter (`registerAdapter`)

If you are building a framework integration on top of this SDK, you can declare it so aggregate adoption figures can tell adapter-driven usage apart from bare SDK usage. Without this they are indistinguishable: an adapter reports the same `sdk`, the same `sdk_version` and the same endpoint as any other client.

```java
import com.getaxonflow.sdk.telemetry.TelemetryReporter;

TelemetryReporter.registerAdapter("my-framework");
```

**The SDK's own `LangGraphAdapter` already does this**, so simply using it is enough — no telemetry code in your application.

The name is added to the `features` array of the heartbeat that already fires, as `adapter:my-framework`. **It adds no network request**, and calling `registerAdapter` does not itself send anything. It is idempotent and thread-safe.

The heartbeat fires on the client's **first outbound request**, not at construction, so anything registered before that request is on the very first ping. A name registered afterwards rides the next heartbeat.

What is and is not collected:

- **Collected:** the adapter name you pass, lowercased and trimmed.
- **Not collected:** anything about what the adapter *does* — no prompts, no payloads, no tool names, no user identities, no configuration.

Bounds, so a malformed call cannot damage the ping it rides on:

- A name longer than **64 bytes** is **dropped whole**, never truncated — a truncated adapter name is a name nothing is running. A name that is empty after trimming, or `null`, is ignored.
- The `features` array carries at most **32 entries**, none longer than **128 bytes**.

The name is **not** validated against a list of known frameworks. The canonical vocabulary lives on the receiving service, which folds an unrecognised name into an `adapter:unknown` bucket while keeping the raw name on the row.

### When the heartbeat fires, and how often

The heartbeat fires on the client's **first outbound request**, not at construction — so a client that is created and never used does not ping at all. At most one ping per machine per **7 days** is delivered; the cadence is held by a stamp file, and additionally in memory for runtimes where that file cannot be written (distroless and scratch containers, Lambda custom runtimes, read-only root filesystems), where it is enforced per process instead.

If the checkpoint service cannot be reached — the normal state of air-gapped and in-VPC deployments — the SDK backs off rather than retrying hourly forever: the re-check interval doubles from **1 hour** through 2, 4, 8 … to a ceiling of **7 days (604,800 seconds)**, reached after 8 consecutive failures, and a single successful delivery resets it. No ping is lost by backing off, because the 7-day stamp is only advanced on delivery.

The whole telemetry path is bounded at **3 seconds** — the `/health` probe and the checkpoint POST share one deadline rather than stacking — so the most it can add to a first request is 3 seconds, and only when a ping is actually due.

`DO_NOT_TRACK` is **not** honored as an opt-out for AxonFlow telemetry. It is commonly inherited from host tools and developer environments, which makes it an unreliable expression of user intent.

See [Telemetry Documentation](https://docs.getaxonflow.com/docs/telemetry) for full details.

## Contributing

We welcome contributions. Please see our [Contributing Guide](CONTRIBUTING.md) for details.

## License

This SDK is licensed under the [MIT License](LICENSE), matching the other AxonFlow SDKs and plugins. Artifacts published up to and including 9.2.0 were released under Apache-2.0 and remain so as published.

## Support

- **Documentation**: https://docs.getaxonflow.com
- **Issues**: https://github.com/getaxonflow/axonflow-sdk-java/issues
- **Email**: hello@getaxonflow.com

If you are evaluating AxonFlow in a company setting and cannot open a public issue, you can share feedback or blockers confidentially here:
[Anonymous evaluation feedback form](https://getaxonflow.com/feedback)

No email required. Optional contact if you want a response.
