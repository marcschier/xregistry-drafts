# xRegistry MQTT 5.0 RPC Binding

<!-- words: djik mqtt mqtts topicbase uuids xids memberorigins selectedxid -->
<!-- words: correlationdata messageexpiryinterval payloadformatindicator responsetopic userproperties -->
<!-- words: capabilitiesoffered contentlocation setdefaultversionid txid xregtxid -->
<!-- words: assetid protver stat upsert -->
<!-- words: maxchunkbytes maxcontrolbytes nextoffset ywi -->
<!-- words: registryuri -->

## Abstract

This binding defines remote procedure calls (RPC) for the xRegistry API
using MQTT 5.0 PUBLISH properties and JSON payloads. Clients can access
a Registry directly without a Federation catalog or an HTTP endpoint.
Resolvers use the same read operations for
[xRegistry Federation](../federation/spec.md).
The binding also defines an OPTIONAL mapping for
[Registry events](#registry-events).
The OPTIONAL [downstream deployment profile](#downstream-deployment)
defines a separate MQTT API.

**Status:** Unreleased working draft using xRegistry Core Version 1.0-rc4.

## Table of Contents

- [Scope and Terminology](#scope-and-terminology)
- [Advertisement](#advertisement)
- [MQTT PUBLISH Properties](#mqtt-publish-properties)
  - [Reply Status](#reply-status)
- [Request Topics and Validation](#request-topics-and-validation)
- [Reply Payload](#reply-payload)
- [Result Provenance](#result-provenance)
- [Document Bytes](#document-bytes)
- [Read Examples](#read-examples)
- [Security and Reply Limits](#security-and-reply-limits)
- [Registry Events](#registry-events)
- [Downstream Deployment](#downstream-deployment)
- [Annex A: Correspondence to the xRegistry HTTP Binding (normative)](#annex-a-correspondence-to-the-xregistry-http-binding-normative)
  - [A.1. Requests and Targets](#a1-requests-and-targets)
  - [A.2. Inputs and Results](#a2-inputs-and-results)
    - [Navigation URIs](#navigation-uris)
  - [A.3. Request Flags](#a3-request-flags)
  - [A.4. Collection Pagination](#a4-collection-pagination)
- [References](#references)

## Scope and Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [RFC 2119][rfc2119].

The [Core specification][core], [HTTP correspondence][http-api],
[Events][events] and [Pagination][pagination] use the same revision,
`3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71`. The binding's RPC
`__protVer` remains `1.0`.

Clients use the request and response mechanism in [MQTT 5.0][mqtt5]
Section 4.10 to exchange xRegistry messages. The client publishes a request
with a Response Topic. The Registry publishes the reply to that topic with the
same Correlation Data as the request so the client can match them. This binding
defines the request and reply topics, properties, and payloads. Message
delivery is a deployment concern. Only a collection `read` can request
[pages](#a4-native-collection-pagination), each as a separate read.

## Advertisement

An MQTT binding advertisement in the [Registry catalog][advertisements]
MUST set `binding` to `mqtt`. The `endpoint` MUST use the absolute URI
form `mqtts://host[:port]`, with no user information, path, query, or
fragment. An explicit port MUST fall between 1 and 65535 inclusive. The
client MUST use port 8883 when the URI omits the port. The endpoint
identifies the broker, not an xRegistry entity or a document retrieval
URL. `mqtts` requires
MQTT over TLS; see [Security and Reply Limits](#security-and-reply-limits).

The `parameters` object MUST contain a `topicbase` string. Its value
MUST be a concrete MQTT Topic Name: nonempty, representable as an MQTT
UTF-8 Encoded String, and containing neither `+` nor `#`. Its levels
MUST NOT be empty or equal to `.` or `..`. The base and
`/capabilities/read` suffix combined MUST fit in an MQTT UTF-8 Encoded
String. The client MUST use the base as supplied, without percent-decoding
or treating it as a Topic Filter or XID. The broker and base select one
exposed Registry view: the entities and collections made available under
that base and interpreted under that view's model. The
[request topic](#request-topics-and-validation) selects an operation
and its address within that Registry.

The resolver MUST validate common advertisement fields and apply caller
policy as part of [catalog selection][selection]. The resolver MUST check
the parameter names after selecting an advertisement and before contacting
the broker. The resolver MUST report `unsupported_operation` for a key
other than `topicbase`. It MUST report `invalid_package` for a missing or
invalid `topicbase` if there are no unknown parameter names, under the
[Registry catalog error rules][catalog-errors]. These are selection
failures, not PUBLISH replies.

A client can also obtain the broker URI and topic base through local
configuration. The Registry API works without catalog discovery.

```json
{
  "binding": "mqtt",
  "endpoint": "mqtts://broker.example.com",
  "parameters": {
    "topicbase": "registries/supplier"
  }
}
```

## MQTT PUBLISH Properties

The table defines the properties for MQTT RPC requests and replies.
Names and literal values are case-sensitive. `__stat` is a User
Property, not an MQTT Reason Code.

| Property | Request | Reply |
| --- | --- | --- |
| Response Topic | REQUIRED. A concrete Topic Name different from the request topic, authorized as described in [Security and Reply Limits](#security-and-reply-limits). | MUST be absent. The Registry publishes the reply to the request's Response Topic. |
| Correlation Data | REQUIRED: 16 octets. Clients MUST generate a fresh UUID version 4 ([RFC 9562][uuid]) in network byte order for each new request. The Registry treats the octets as opaque. | REQUIRED: the same 16 octets, unchanged. |
| Message Expiry Interval | REQUIRED: a positive lifetime in whole seconds. | A positive lifetime in whole seconds when supplied. |
| Content Type | REQUIRED for a nonempty payload: `application/json`. MUST be absent for an empty payload. | REQUIRED for `200`: `application/json`. MUST be absent for every other status. |
| Payload Format Indicator | REQUIRED for a nonempty payload: `1`. MUST be absent for an empty payload. | REQUIRED for `200`: `1`. MUST be absent for every other status. |
| User Property `__protVer` | REQUIRED: `1.0` exactly once, including for an empty payload. | REQUIRED for `200`: `1.0` exactly once. The Registry MUST omit it for other statuses. |
| User Property `__stat` | MUST be absent. | REQUIRED: exactly one [reply status](#reply-status). |

The client MUST encode a nonempty request payload as UTF-8 JSON.
The Registry applies the [request validation order](#request-topics-and-validation)
before processing the operation.

### Reply Status

| `__stat` | Meaning |
| --- | --- |
| `200` | A JSON xRegistry `result` or `error`, as defined in [Reply Payload](#reply-payload). |
| `204` | Empty reply without an xRegistry outcome. Clients recognize it; Registries MUST NOT send it under this binding. |
| `400` | The envelope has a missing, duplicate, invalid or forbidden field, or the Registry cannot decode the admitted payload as UTF-8 JSON. |
| `408` | The operation timed out and no more specific outcome can be sent. |
| `415` | The request supplies an unsupported content property value after the envelope and protocol version checks pass. |
| `500` | Operation processing or reply construction did not produce a conforming outcome. |
| `503` | No conforming xRegistry error fits, or the Registry cannot supply a conforming outcome because a resource or dependency is unavailable. |
| `505` | The request supplies exactly one unsupported protocol version after structural envelope checks pass. |

The Registry MUST use `200` for a conforming xRegistry outcome it can
send. It MUST send an empty payload without content properties for
other statuses. The client MUST ignore `__protVer` on a non-`200` reply.
The client MUST validate the status and the encoding
applicable to `200`. An absent, repeated, or unknown `__stat`, or a
value other than exactly three ASCII digits, makes the reply invalid.
Only a valid `200` with the matching reply topic and Correlation Data
can establish an xRegistry outcome.

## Request Topics and Validation

The client MUST publish to one of these request topics:

| Topic | Address |
| --- | --- |
| `<topicbase>/<action><target>` | Registry root (`/`), a Registry-relative [entity XID][xid], or a [typed collection path][collections]. |
| `<topicbase>/<service>/<action>` | A Registry service, named `capabilities`, `capabilitiesoffered`, `model`, `modelsource`, `export`, or `discovery`. |
| `<topicbase>/document/<action><target>` | The document address of a Resource or an exact Version, identified by its XID. |

The six case-sensitive actions are `read`, `replace`, `update`, `upsert`,
`delete`, and `options`. [Section A.1](#a1-native-requests-and-targets)
defines which actions apply at each address. For example, the root read
topic for `registries/supplier` is `registries/supplier/read/`, and its
model read topic is `registries/supplier/model/read`.

A serving Registry MUST implement `read/`, `model/read`, and
`capabilities/read` under its topic base. A Registry serving a Federation
view MUST also support the read mappings needed for that view under
[Federation reads][federation-mqtt].

These reads do not require Federation. Supporting a mapping does not
grant access or guarantee success for every view, model, target, or
reply limit. Other Registry API operations and features retain Core's
optionality and applicable requirements.

The Registry MUST match the configured base plus `/` exactly. If the
first level after the base is `document` or a service name, the next
level is the action. Otherwise the first level is the action. The
Registry MUST match these levels case-sensitively. For example,
`read/discovery/main` addresses an entity in the `discovery` collection.
On an entity, collection, or document route, the target begins with `/`
immediately after the action. On a service route, the action is the
final level.

The client MUST append the target as written, without percent-encoding
or normalizing it at the MQTT layer. The Registry MUST NOT percent-decode
or normalize the topic. An entity or collection target MUST NOT contain
empty levels other than the root, `.` or `..` levels, a query, fragment,
or HTTP suffix such as `$details`. The Registry MUST resolve names against
the selected model and use Core's [case-sensitive ID lookup][ids]. The
client MUST construct a topic that satisfies the MQTT Topic Name length
and encoding rules. A Registry MUST NOT dispatch
a request to more than one view; deployments sharing a broker MUST avoid
overlapping request routes.

In request and reply payloads, the receiver MUST reject duplicate member
names in binding-defined JSON objects before collapsing object members.
This includes `flags`, `page`, document wrappers, `result`, `error`,
and origin objects. It does not redefine Core processing of entity
metadata or mutation objects, and does not apply to opaque domain bytes.

For a request delivered under its base, the Registry MUST NOT send any
reply unless it has an authorized reply route and valid Correlation Data.
It MUST NOT execute an operation if either check fails. After those
checks, the Registry MUST validate the envelope and payload in this order:

1. The Registry checks structural envelope requirements. It reports `400`
   for a missing or repeated `__protVer`, a forbidden request `__stat`
   or `xregtxid`, or another structural violation. A nonempty payload
   needs both content properties. An empty payload permits neither.
2. The Registry reports `505` if the single `__protVer` value is
   unsupported. Otherwise it checks the supplied content property
   values and reports `415` if it does not support them. It reports
   `400` if it cannot decode the admitted payload as UTF-8 JSON.
3. The Registry treats an admitted zero-length payload as `{}`. It
   checks the nonempty action level, verifies that the decoded payload
   is a JSON object without `operation` or `target`, and rejects
   duplicate top-level or binding-defined members. It reports
   `bad_request` for a request that fails any of these checks.
4. The Registry MUST reject an unrecognized action with
   `unsupported_operation`.
5. The Registry MUST apply [Section A.1](#a1-native-requests-and-targets)
   for a known action.

The Registry MUST send the envelope status for a failure in step 1 or 2
if it can send a reply. For failures in steps 3 through 5, it MUST send
a conforming `200` [error reply](#reply-payload) when one fits. A
request outside the configured base is not addressed to this Registry.

For a request with no arguments, the client MAY send an empty payload or
`{}`. The Registry MUST treat both forms as equivalent when they meet the
[request property rules](#mqtt-publish-properties).

<a id="read-replies"></a>

## Reply Payload

To treat a `200` reply as an xRegistry outcome, the client MUST validate
its payload against these rules and the applicable result shape rules
in [Annex A](#annex-a-correspondence-to-the-xregistry-http-binding-normative).

The client MUST check member presence, absence, and constraints when
it can determine which rules apply from the request, the reply, and
other facts available to it. For example, a `200` result
without `page` for an explicitly paginated collection read, or
without `order` for a paginated or explicitly sorted collection
read, does not establish an xRegistry outcome. Duplicate-member checks
apply even to allowed member names.

The client MUST reject a reply if an object defined by this binding
contains a member that the binding does not permit in that object.
This check applies to `result`, origin and `catalog` objects, `options`
results, document wrappers, `page`, and its link objects. The `error`
object also permits the extensions described below. This rule does
not restrict Core-defined objects or metadata extensions, member IDs
used as map keys, catalog advertisement fields governed by the Registry
catalog, or opaque document bytes. An object in a map still follows
its own shape rules.

A `200` reply MUST contain one UTF-8 JSON object with exactly one member,
`result` or `error`, whose value is an object. `error` MUST contain `code`.
Its value is the string name of an applicable [Federation error][errors]
or [Core error][core-errors], not an HTTP status code. The Registry MUST
use Federation's `unsupported_operation` for an unsupported operation
and Core's `mismatched_epoch` for a failed epoch check.
The `error` object MAY contain `message`, a diagnostic string
that does not disclose credentials. It MAY also include the Core error
fields `type`, `title`, `detail`, `subject`, `args`, `txid`, and
`source`, and extension fields permitted by
[Core error processing][core-errors].

A conforming `200` reply with an `error` reports failure for the
execution that produced it. If the operation runs twice, a conditional
write can commit on the first execution and return
`mismatched_epoch` on the next. If the success reply was lost, that error
alone does not establish whether the write took effect.

A non-`200` reply, invalid envelope, invalid `200` payload, or absent
reply does not establish an xRegistry outcome, such as a Federation
`not_found`.

## Result Provenance

This section applies to
[Registry API results](#annex-a-correspondence-to-the-xregistry-http-binding-normative).
The Registry MAY include `origin` in a result and MAY include
`memberorigins` in a collection result with or without `origin`, subject
to the requirements below. If the Registry includes `memberorigins`, it
MUST use exactly the keys in the returned collection `value`. For a page
or collection mutation, these are the keys of the returned subset.
The Registry MUST omit `memberorigins` from non-collection results.

A producer-resolved Federation view MUST provide `origin` for each
successful read result and `memberorigins` for each collection read
result, including every returned page. For a collection mutation, the
Registry MAY include `memberorigins` for exactly the returned member keys.
The collection's origin identifies the exposed collection view; it does not
replace the origin of each member.

An origin object contains `source`, `selectedxid`, `revision`, and
OPTIONAL `registryuri`.
`source` is a nonempty opaque label for the selected Registry access
context, scoped to the serving Registry's origin reporting. It is not
a retrieval URI, a transferable or persistent identifier, or a trust
assertion. `origin.selectedxid` is the selected entity XID or typed
collection path in that context. For `model`, `modelsource`,
`capabilities`, `capabilitiesoffered`, `export` and `discovery` service
reads, the value is `/` in the supplying Registry context. For a
domain-document result, it identifies the exact Version that supplied
the bytes or locator. The same field rules apply within `memberorigins`.
`revision` is a string identifying the
[pinned immutable snapshot][snapshots] of the source Registry, or `null`
when the source has no such pin. Before comparing revision identifiers,
the client MUST independently establish that both identifiers refer to the
same source Registry and binding. A revision identifier is not a Core
Version ID, a catalog-description Version ID, or a global equality test.
Equal `registryuri` values alone do not establish that the revisions
use the same binding context or revision scheme.

The serving Registry MUST include the source's
[`registryuri`](../federation/spec.md#registry-identity) unchanged when
the source reported it and policy permits disclosure. Otherwise the
serving Registry MUST omit it. This assertion can be compared across
serving Registries but does not establish trust. A client MUST reject
a malformed `registryuri`. If the caller supplies an expected identity
for a result's origin or a member origin, the client MUST reject the
reply when it omits the applicable origin's `registryuri` or reports a
different value under Federation's exact comparison rule.

The serving Registry MUST include `catalog` in an origin or member origin
if it used a catalog to select that origin's source. Otherwise the
Registry MUST omit it.
In that object, `source` MUST be a nonempty opaque string identifying
the catalog access context. It has the same serving-Registry reporting
scope and constraints as the outer `source`: it is not a retrieval URI,
a transferable or persistent identifier, or a trust assertion.
`origin.catalog.selectedxid` is the XID of the catalog entry's description
Version. `origin.catalog.advertisement` is the selected catalog candidate:
an [implicit HTTP advertisement][selection] or an explicit
[advertisement array member][advertisements]. These names also
apply to `catalog` inside each member origin. A client that selected
the serving Registry through its own catalog retains that selection
separately. Origin data is not part of a Core entity's metadata. MQTT
correlation and expiry do not establish an immutable snapshot.

The client MUST validate the origin fields it can check and reject a
reply if known facts about the serving Registry's catalog selection
contradict the presence, absence, or contents of `catalog`. The client
does not have to prove catalog use it cannot observe. Opaque `source`
labels do not establish identity or trust.

## Document Bytes

In a `document` object, `base64` carries the exact bytes in standard
Base64. [RFC 4648 §§3.1–3.3][base64-general] govern line feeds, padding
and non-alphabet characters. [Section 4][base64-standard] defines the
encoding. `""` denotes zero bytes, not a missing document.

The client MUST encode `body.document.contenttype` as a JSON string if it
includes that member. The serving Registry MUST do the same for
`result.value.document.contenttype`. [Core's `contenttype` clause][media-type]
supplies the media-type recommendation. The Registry MUST report
`bad_request` for a non-string request value, including `null`. The
client MUST reject a reply with a non-string wrapper value as an
xRegistry outcome.

<a id="example"></a>

## Read Examples

In these JSON examples, `correlationdata` is hexadecimal and
`userproperties` is an ordered list of pairs. An object under `payload`
represents UTF-8 JSON on the wire. The notation `""` represents zero
bytes, not a JSON string.

This request reads the advertised Registry root with no arguments. It
omits both content properties. Sending `{}` with both properties produces
the same result if the Registry state and access conditions are unchanged.

```json
{
  "topic": "registries/supplier/read/",
  "responsetopic": "example/replies/client-7",
  "correlationdata": "2f1e0d9c8b7a4968a5b4c3d2e1f0a987",
  "messageexpiryinterval": 10,
  "userproperties": [["__protVer", "1.0"]],
  "payload": ""
}
```

The following exchange reads an exact Version's document from the same
Registry. Assume the client has an authoritative configured model and the
deployment guarantees that it applies to the selected view and this
reply. The example does not assume an immutable revision. The empty
request payload omits both content properties. The reply omits other
Core metadata attributes for brevity. The client can follow the
[`self` URI](#navigation-uris) to read that Version's metadata.

```json
{
  "request": {
    "topic": "registries/supplier/document/read/documents/main/assets/item/versions/v2",
    "responsetopic": "example/replies/client-7",
    "correlationdata": "d6a64e76047a4395bc88184f8061bd59",
    "messageexpiryinterval": 10,
    "userproperties": [["__protVer", "1.0"]],
    "payload": ""
  },
  "reply": {
    "topic": "example/replies/client-7",
    "correlationdata": "d6a64e76047a4395bc88184f8061bd59",
    "messageexpiryinterval": 8,
    "contenttype": "application/json",
    "payloadformatindicator": 1,
    "userproperties": [["__protVer", "1.0"], ["__stat", "200"]],
    "payload": {
      "result": {
        "value": {
          "document": {"base64": "djIK", "contenttype": "text/plain"},
          "metadata": {
            "assetid": "item",
            "versionid": "v2",
            "xid": "/documents/main/assets/item/versions/v2",
            "self": "mqtts://broker.example.com/registries/supplier/read/documents/main/assets/item/versions/v2",
            "epoch": 3,
            "createdat": "2026-01-01T00:00:00Z",
            "modifiedat": "2026-01-01T00:00:00Z",
            "ancestorid": "v1",
            "isdefault": true
          }
        },
        "origin": {
          "source": "supplier",
          "selectedxid": "/documents/main/assets/item/versions/v2",
          "revision": null
        }
      }
    }
  }
}
```

If the same request instead addresses a missing explicit Version, the
reply uses the same property rules, including `__stat=200`, with this
payload:

```json
{"error": {"code": "not_found"}}
```

If an unpaginated collection read exceeds the reply limits, the Registry
does not return a truncated collection and reports:

```json
{"error": {"code": "limit_exceeded"}}
```

## Security and Reply Limits

Before contacting the broker, the client MUST check that caller policy
permits the broker endpoint. The client MUST use TLS and verify the
broker's identity before using the connection for MQTT. The client MUST
check that caller policy permits the request and response topics before
using them.

The serving Registry MUST check that its policy authorizes the
requested reply route before executing any xRegistry operation. If
the route is not authorized, the Registry MUST discard the request without
executing the operation, changing Registry state, or sending a reply.
The same authorization check applies before any reply to an invalid
envelope. Correlation Data and User Properties do not establish
permission. Broker authentication, topic authorization, and connection
credentials are configured outside catalog metadata.

If a known processing or output bound prevents the Registry from
completing an operation or fitting its success result in a conforming
reply, the serving Registry MUST fail the operation. The Registry MUST
report `limit_exceeded` if it can send a conforming `200` error reply.
If no conforming error fits, it MUST use `503` when it can send a reply.
It uses `408` only for an execution timeout for which it has no more
specific result to send.

Before committing a mutation or making its changes visible, the
serving Registry MUST establish that the final conforming success
reply fits within the applicable processing and reply bounds. If the
Registry cannot verify that the reply fits, it MUST reject the mutation
without changing Registry state. In that case, the Registry MUST report
`limit_exceeded` if it can send a conforming `200` error reply.
[Core Error Processing][core-errors] requires undoing the
request if response construction fails. This binding does not
prescribe a storage or transaction mechanism.

The size check does not guarantee delivery after commit. If the Registry
discovers after commit that it cannot construct a conforming reply, it
has violated the pre-commit requirement.
The Registry MUST NOT return an xRegistry error for an execution whose
mutation remains committed. An MQTT RPC timeout or transport error does not
establish that a mutation failed. Without a valid xRegistry outcome,
the client cannot determine from the exchange whether it took effect.

After any unsuccessful read, the resolver MUST NOT try another
advertisement for the same catalog entry in that read. Under
[Federation Discovery and Binding Selection][binding-selection], a
genuine Resource miss can advance to the next source entry, not to
another advertisement for the same entry.

## Registry Events

A Registry MAY publish [xRegistry change events][events] on MQTT 5.0
using the structured or binary mode of the
[CloudEvents MQTT binding][cloudevents-mqtt]. Publishers and subscribers
use configured event topics and access policy. Event topics MUST be
separate from RPC request and response topics. Events do not use the RPC
envelope, and the catalog advertisement does not advertise event topics.

If the event's Registry root uses this binding, `data.registry` and
CloudEvents `source` use the MQTT root read URI. The event's
`data.xid` and CloudEvents `subject` contain the same Registry-relative
path. For an entity the Registry API can read, replacing the root `/`
at the end of `source` with that entity's XID, escaped according to
[Navigation URIs](#navigation-uris), yields its read URI.
For the service event paths `/model`, `/modelsource`, and `/capabilities`,
the client uses the corresponding existing `<service>/read` topic
instead. For example, `/modelsource` maps to
`<topicbase>/modelsource/read`, not `<topicbase>/read/modelsource`.
The client applies the same [navigation and authorization rules](#navigation-uris).
These values locate the Registry through MQTT. They are distinct from
the [Registry identity](../federation/spec.md#registry-identity) and can
differ from the locators other bindings use for the same Registry.

A Registry SHOULD include the xRegistry transaction ID in each `200`
reply, whether it contains a `result` or an `error` and whether or not
the interaction generates events. If present, the ID MUST appear in
exactly one `xregtxid` User Property and follow the
[Core transaction ID constraints][core-txid]. Any transaction IDs
present in the reply and the events for
the same interaction MUST match, including `error.txid`, event
`data.txid`, and the CloudEvents `xregtxid` extension attribute.

The Registry MUST omit the User Property from non-`200` replies.
The client MUST omit it from requests. The Registry rejects a request
that carries it under the `400` envelope rule. It MUST NOT echo the
property or disclose its value in an error reply. The client MUST
reject a reply as an xRegistry outcome if the property is repeated,
empty, present on a non-`200` reply, or observably inconsistent with
another transaction ID for the same interaction.

If the Registry plans to send `xregtxid` in a mutation's success reply,
it MUST include the property when
[checking whether the final success reply fits](#security-and-reply-limits).
MQTT Correlation Data matches the request to its reply; it does not
identify the Registry interaction in an event.

## Downstream Deployment

The OPTIONAL `xreg-deploy/1` profile maps [Federation downstream
deployment](../federation/spec.md#downstream-deployment) to MQTT. The
[shared operation data](../federation/spec.md#deployment-operation-data)
apply.
This profile uses the properties below, not the Registry API's
User Properties such as `__protVer` and `__stat`.

The sender and receiver MUST verify the broker's identity and use
separate broker credentials. Each grant generation has its own pair of
nonempty, distinct request and reply Topic Names. Only the authorized
sender can publish requests and receive replies for the grant. Only
the receiver can receive those requests and publish replies. The
receiver uses the configured request topic to identify the grant and
replies only on the configured reply topic. A payload, client ID, or
MQTT property supplied by the sender does not establish a principal or
grant. Revocation MUST disable the mapping. A topic pair MUST NOT be
reused for a new grant generation.

| Property | Request | Reply |
| --- | --- | --- |
| Response Topic | REQUIRED: the configured reply topic for the grant. | MUST be absent. The receiver publishes to the configured reply topic. |
| Correlation Data | REQUIRED: 16 fresh, unpredictable octets. | REQUIRED: the request's 16 octets, unchanged. |
| Message Expiry Interval | REQUIRED: positive. | REQUIRED: positive. The receiver sets it no greater than the interval on the request it received. |
| Content Type | REQUIRED: `application/json`. | REQUIRED: `application/json`. |
| Payload Format Indicator | REQUIRED: `1`. | REQUIRED: `1`. |

If a request arrives on the wrong topic or its properties do not match
the table, the receiver MUST discard it without processing the payload
or sending a reply. The sender MUST verify the reply topic, properties,
and profile before using the result.

The UTF-8 JSON request contains exactly `profile` with value
`"xreg-deploy/1"`, `operation`, and `arguments`. The reply contains the
same `profile` and exactly one of `result` or `error`. `result` is the
success record and `error` is the
[shared error data](../federation/spec.md#deployment-errors), with its
error code returned directly. For malformed control data in an admitted
request, the receiver MUST report `invalid_request` if it can send a
conforming reply.

Under [MQTT 5.0 Message Expiry Interval][mqtt-expiry], the broker
reduces the interval while a message waits for delivery. The sender
MUST check that the expiry on its delivered reply is positive and no
greater than the interval it sent with the request. It cannot compare
against the interval the receiver observed.

An `append` carries `data` as [standard Base64][base64-standard].
The decoder MUST reject noncanonical encodings under
[RFC 4648 §3.5][base64-canonical].

The receiver MUST enforce `maxControlBytes` on the complete UTF-8 JSON
payload of every request and reply. The limit covers `limits`, error
replies and the Base64 text in an `append` request, but excludes MQTT
headers and properties. The receiver MUST reject an oversized request
without executing the operation. It MUST report the shared `limit_exceeded`
error if it can send a conforming reply. It MUST NOT send an oversized
reply. The sender can
request `limits` before learning the bound; the receiver still enforces
the bound on that exchange. `maxChunkBytes` separately bounds the
decoded document bytes in one `append`.

The [deployment request schema](../federation/schemas/deployment-request.json)
validates JSON shape. The binding and model govern size, byte decoding,
XID, authorization, and commit behavior.

The following example appends two bytes at offset zero. The payloads omit
PUBLISH properties for brevity.

```json
{
  "profile": "xreg-deploy/1",
  "operation": "append",
  "arguments": {"stage": "upload-2", "offset": "0", "data": "YWI="}
}
```

```json
{
  "profile": "xreg-deploy/1",
  "result": {"nextOffset": "2"}
}
```

A repeated `append` can return `offset_mismatch` without changing the
stage. A repeated `commit` can return `stage_unavailable` even when
the first execution committed. That reply does not supersede a usable
success for the same exchange. If no usable success is available, the
sender follows [Recovery and
Synchronization](../federation/spec.md#recovery-and-synchronization).

## Annex A: Correspondence to the xRegistry HTTP Binding (normative)

This annex defines the Registry API over MQTT. The client addresses
the Registry selected by the broker and topic base, whether or not that
Registry uses Federation. For every operation it implements, including
the [minimum reads](#request-topics-and-validation), the serving
Registry MUST apply the [Core processing rules][core] and preserve the
xRegistry semantics of the corresponding [HTTP API][http-api] operation.

No HTTP endpoint, proxy, or tunnel is needed. Beyond the minimum mappings,
Core's optionality and applicable obligations apply. The server
MUST report an unsupported operation or feature rather than substitute
a different one. Native operations use
the common [reply payload](#reply-payload).

<a id="a1-native-requests-and-targets"></a>

### A.1. Requests and Targets

The request topic supplies the action and target under
[Request Topics and Validation](#request-topics-and-validation). After
applying that section's empty-payload rule, the request object permits only
`flags`, `body`, and `page`, as defined below.

- `flags` is an object containing the [Core request flags][flags] in
  Section A.3. A flag does not change the legal target or operation. The
  `doc` flag requests Core document-view serialization of metadata.
- `body` carries the operation input in Section A.2. The client MAY
  omit `body` or set it to `{}` or `null` for `read` and `options`.
  The client MUST omit `body` for other operations that do not accept it.
- `page` applies only to collection reads. See
  [Section A.4](#a4-native-collection-pagination) for its shape and
  applicability errors.

In the table, HTTP paths are relative to the HTTP Registry root. `G` is
`/<GROUPS>/<GID>`, `R` is `G/<RESOURCES>/<RID>`, and `V` is
`R/versions/<VID>`. The MQTT suffix follows `<topicbase>/`; `read<R>`
for `/documents/main/assets/item`, for example, is
`read/documents/main/assets/item`.

The serving Registry MUST validate a request for a known operation in
this order:

1. The Registry MUST check permitted members, types, and shapes and
   reject violations with `bad_request`. The Registry MUST
   treat `body: {}`, `body: null`, and an omitted `body` as equivalent
   for `read` and `options`. The Registry MUST reject any other `body`
   value for either action with `bad_request` before checking target
   syntax.
   For example, the Registry rejects a malformed document wrapper or
   `page` object with `bad_request` even if a well-formed flag does not
   apply to the operation. The Registry MUST check for unknown flag
   names at this step, as described in
   [Section A.3](#a3-request-flags).
2. The Registry MUST check address syntax and kind, action
   applicability, and applicability under Core. The Registry MUST
   reject a missing target, malformed XID, or malformed typed collection
   path on an entity or document route with `malformed_xid`. On a service
   route, the Registry MUST reject any suffix after the action with
   `bad_request`, including a trailing `/`. The Registry
   MUST reject an invalid combination of action and address with
   `bad_request` unless a specific Core error applies. The Registry MUST
   check target-dependent `body` rules after determining the target kind,
   including model-dependent document field placement under
   [Section A.2](#a2-inputs-and-results). For example, the client MUST
   omit `body` on a single-entity `delete`. The Registry MUST report
   `bad_flag` where Core defines it for an inapplicable flag. See
   Section A.4 for `page` applicability.
3. The Registry MUST check support for the requested operation and
   features. The Registry MUST reject an otherwise valid request for
   an unsupported mapping or feature with `unsupported_operation`.
   A Registry that omits a minimum mapping is not conforming.
   The Registry MUST process supported operations under Core rules.

The serving Registry MAY report any applicable error when independent
checks fail in the same validation stage. The Registry MUST NOT report
a later-stage error in place of an earlier-stage error.

| HTTP API | MQTT topic suffix |
| --- | --- |
| `GET /` | `read/` |
| `PUT /`, `PATCH /`, `POST /` | `replace/`, `update/`, `upsert/`, respectively |
| `GET /export` or its Core export flags on `GET /` | `export/read`, or `read/` with the export flags |
| `GET /capabilities`, `PUT /capabilities`, `PATCH /capabilities` | `capabilities/read`, `capabilities/replace`, `capabilities/update`, respectively |
| `GET /capabilitiesoffered` | `capabilitiesoffered/read` |
| `GET /model` | `model/read` |
| `GET /modelsource`, `PUT /modelsource` | `modelsource/read`, `modelsource/replace`, respectively |
| `GET`, `PATCH`, `POST`, `DELETE` on `/<GROUPS>`, `G/<RESOURCES>`, or `R/versions` | `read`, `update`, `upsert`, `delete`, respectively, followed by the typed collection path |
| `GET G`, `PUT G`, `PATCH G`, `POST G`, `DELETE G` | `read<G>`, `replace<G>`, `update<G>`, `upsert<G>`, `delete<G>`, respectively. `upsert<G>` addresses child Resource collections. |
| `GET`, `PUT`, `PATCH` on `R$details` or `V$details` (also bare `PUT` or `PATCH` for a metadata-only type) | `read`, `replace`, `update`, respectively, followed by `R` or `V` |
| `GET` or `PUT` on bare `R` or `V` for a document-bearing type | `document/read` or `document/replace`, respectively, followed by `R` or `V` |
| `GET` on bare `R` or `V` for a metadata-only type | `read` or `document/read` followed by `R` or `V`; both return metadata |
| `POST R$details` (or bare `POST R` for a metadata-only type) | `upsert<R>`; creates or updates one Version |
| Bare `POST R` for a document-bearing type | `document/upsert<R>`; creates or updates one Version |
| `DELETE R` or `DELETE V` | `delete<R>` or `delete<V>`; deletes the entity |
| `GET`, `PUT`, or `PATCH` on `R/meta` | `read<R>/meta`, `replace<R>/meta`, or `update<R>/meta`, respectively |
| `OPTIONS` on a supported API target | `options<target>`, `<service>/options`, or `document/options<target>` at the corresponding address |
| `GET /.xregistry` | `discovery/read` |

For a metadata-only Resource or Version, the client MUST use the
metadata address for `options` and mutations. On such a Resource,
`upsert<R>` takes the Version metadata body described in Section A.2.

By default, `export/read` has the semantics of a Registry read
with `flags: {"doc": true, "inline": ["*", "capabilities", "modelsource"]}`.
A `read/` request using those flags can request the same result.
The Registry MUST use a supported, explicit `inline`
in place of the default, as for [HTTP export][http-export]. The Registry
MUST apply `doc` implicitly and reject `doc: false` during
[shape validation](#a1-native-requests-and-targets). The Registry MUST
apply [Section A.3](#a3-request-flags) to explicit flags, including
`inline`, and honor other valid, supported flags. For `discovery`, the
Registry MUST return the Core Registry discovery document with its
`registries` array. This operation does not select a Federation catalog.

`options` is OPTIONAL and does not modify data. `options` applies only
if the Registry implements another operation at the same address.
An operation at a Resource's metadata address does not count toward
support at its document address, or vice versa.
The Registry MUST reject a valid `options` request at any other address
with `unsupported_operation`.

The serving Registry MUST NOT make a lookup for entity presence a
condition of `options` support. Normal validation and access policy apply,
and each listed operation has its own rules for looking up or creating an
entity.

The Registry MUST return a successful `options` result as an object in
`result.value` with an `operations` array. The Registry MUST list each
supported operation name at the queried address exactly once,
including `options`. It MUST omit operations supported only at other
addresses and omit HTTP method and cross-origin policy headers.

### A.2. Inputs and Results

For metadata and service mutations, `body` MUST have the shape of the
corresponding Core input. For example, collection `upsert` and `update`
take a map keyed by member ID; `upsert` at `/` or `G` takes only the
named nested collections. The `upsert` operation at `R` takes the
input for one Version. The presence or absence of `versionid` follows the
[HTTP Resource `POST` rules][http-resource-post].
Omitted mutable fields, explicit `null`, and nested values have their
[Core HTTP replace or update semantics][http-mutations]. A collection `delete` accepts the
same OPTIONAL map of member IDs to objects with an OPTIONAL `epoch`;
omission requests deletion of the entire collection under Core's rules.
A single-entity `delete` carries its precondition in `flags.epoch`,
not in a body.

The client MUST put any epoch precondition for `replace`, `update`, or
`upsert` in the Core mutation body, including the applicable per-member
body, or in `body.metadata` for a domain-document write. The Registry
MUST reject `flags.epoch` with `bad_flag` except on a single-entity
`delete`. The Registry does not choose between it and a body epoch.

For a domain-document `replace` or `upsert`, `body` MUST be an object
with `document` and at most one other member, the OPTIONAL `metadata`
object. The `document` object MUST contain exactly one of `base64`
(exact bytes) or `url` (a Core external document reference). It MAY
also contain `contenttype`, but no other member. The Registry MUST
reject a malformed wrapper with `bad_request` during shape validation,
including one with an unknown member of `body` or `document`.
Core governs extension attributes in `metadata`. Document content follows
the shared [byte and media-type rules](#document-bytes). An empty Base64
string supplies a zero-byte document, not a URL or missing input. The
xRegistry attributes in `metadata`, including any supplied IDs and epoch,
use Core JSON types. Only `document` supplies the bytes, media type, or
external document locator.

At applicability validation, the Registry MUST reject `body.metadata`
with `bad_request` if it supplies any of those inputs under the selected
model. The Registry MUST NOT reject an attribute by spelling alone. An
attribute with a different meaning under that model follows Core rules. A
partial update of domain bytes is not supported.

For example, the following replaces the bytes of an exact Version, provided
its epoch is still `3`. The request topic is
`registries/supplier/document/replace/documents/main/assets/item/versions/v2`:

```json
{
  "body": {
    "metadata": {"epoch": 3},
    "document": {"base64": "djIK", "contenttype": "text/plain"}
  }
}
```

The Registry MUST include `value` in every successful `200` reply's `result`.
Reads of metadata use Core API view unless the `doc` flag requests
document view. If metadata is returned directly in `value`, then
`value` is the root for any document-local JSON Pointers.
The `model`, `modelsource`, `capabilities`, and
`capabilitiesoffered` services return the corresponding objects, not a
combined result.

For a domain-document success, `result.value` MUST be
an object with exactly two members: `document`, with the same shape
as document input, and `metadata`, the Core metadata object that
accompanies the document. If `result.value` or `result.value.document`
contains an unknown member, the client MUST reject the reply without
treating it as an xRegistry outcome. The wrapper rules do not restrict
Core extension attributes in `result.value.metadata`.

In these read or write results, `metadata` uses Core API view unless
`flags.doc` requests document view. The flag affects only `metadata`,
which is the root for any document-local JSON Pointers. The `metadata`
object MUST NOT also inline the document returned in `document`.
Other applicable Core serialization rules apply.

If a Base64 result supplies both `result.value.document.contenttype`
and `result.value.metadata.contenttype`, they MUST identify the same
media type under [RFC 9110 §8.3.1][http-media-type]. The client MUST
reject a contradicting reply as an xRegistry outcome.
For external content, the reply carries the URL HTTP would use
as its redirect destination. The wrapper's `contenttype`, if present,
describes the declared type and does not establish what bytes the
external server returns. The locator does not authorize retrieval.

For a successful `document/read`, the serving Registry MUST return the
document wrapper for a document-bearing type or direct Core metadata for
a metadata-only type. If the Registry cannot obtain the document for a
document-bearing type, it reports the document-read failure rather than
return metadata instead. If the client has no model
known to apply to the reply, either otherwise conforming form is
acceptable. If a model known to apply rules out the returned form, the
client MUST reject the reply. The client MUST NOT infer the model from the
reply members. For Federation, the resolver MUST also meet the
[applicable model rules][federation-mqtt].

This `200` reply payload for the Version document operation above
omits other Core metadata attributes:

```json
{
  "result": {
    "value": {
      "document": {"base64": "djIK", "contenttype": "text/plain"},
      "metadata": {
        "versionid": "v2",
        "xid": "/documents/main/assets/item/versions/v2"
      }
    }
  }
}
```

The Registry MUST return the corresponding result after a successful
mutation. For a collection `update` or `upsert`, the Registry MUST
return only the processed members. For a successful `delete`, the
Registry MUST return `value: null`.

- The Registry MUST include `location` when a `replace` or `update`
  corresponding to a single-entity `PUT` or `PATCH` creates that entity.
  The Registry MUST include `contentlocation` when such an operation
  addresses a single Resource or Version and creates a Version.
- The Registry MUST include both `location` and `contentlocation` when a
  Resource `upsert` creates a Version. Both identify the new Version.
  The Registry MUST omit both when a Resource `upsert` updates an
  existing Version.

The Registry MUST omit the corresponding member in other cases. The
value of `location` is the new entity's API-view `self` URI; the value of
`contentlocation` is the exact new Version's API-view `self` URI. The
Registry uses those API-view URIs even when `result.value` uses
document view. A client MUST
reject a reply whose inclusion or omission of either member violates
these rules when the violation can be established from the operation
or known outcome. The client does not have to infer whether a mutation
created an entity or Version when that fact is not observable.

Before committing a mutation, the serving Registry MUST ensure it can
produce any creation and Version navigation URIs the result requires.
If it cannot, it MUST reject the mutation with `unsupported_operation`
rather than commit and then report failure to construct the result.
These members describe Core results; they do not set `__stat` or
carry HTTP headers. The Registry MUST use `error` instead of `result` when
the operation fails. For example, if the Version's epoch does not match the
one in the `replace` request above, the `200` reply can carry this payload:

```json
{"error": {"code": "mismatched_epoch"}}
```

`origin` and `memberorigins` follow [Result Provenance](#result-provenance).

#### Navigation URIs

An MQTT-only Registry MUST use retrievable MQTT URIs for Core
API-view navigation. A Registry that supports another binding MAY use
that binding's URI scheme if lookup is defined and the URI is retrievable.
The client MUST apply caller policy before following a URI for either
binding. A Core [`self` URI][self] locates retrievable metadata.
Core's [`documenturl` clause][core-documenturl] governs the API-view
document locator and its omission from document view. For a locally
stored document served through MQTT, the locator can use the authorized
`document/read<target>` route. It is distinct from metadata `self`.

If no supported binding can represent a Core-required navigation URI
in a retrievable form for a Registry API read, the serving Registry MUST
fail the read with `unsupported_operation` rather than supply a
placeholder URI. This rule does not override applicable access-policy,
transient-failure, size-limit, or more specific errors.

The MQTT read URI format is `mqtts://host[:port]/<encoded-topic>`.
`<encoded-topic>` is the entire request topic for a `read` action,
including its topic base, encoded by the rules that follow.
The URI MUST NOT contain a query or fragment.
The broker authority follows the [advertisement rules](#advertisement).

The URI path starts with one `/` before the topic. The encoded topic
preserves `/` separators, case, and any trailing `/`. All other UTF-8
octets except [URI unreserved characters][rfc3986] are percent-encoded.
The client MUST parse the raw path before normalizing it and decode
each segment once. It MUST reject malformed UTF-8, a decoded `/` within
a segment, and literal or decoded `.` and `..` segments. It MUST
re-encode the path and reject a noncanonical encoding, except for the case
of hexadecimal digits in percent escapes. It MUST validate the decoded
MQTT Topic Name.

Before publishing, the client MUST verify that the URI's broker and
decoded topic match exactly one authorized Registry. The client MUST use
that Registry's broker and topic base from catalog selection or
configuration, and check for a valid `read<target>`, `<service>/read`,
or `document/read<target>` address at the defined position after that
base. The client MUST NOT publish a navigation request for any other
action. The client sends an empty payload or `{}` under the
[request property rules](#mqtt-publish-properties).

For example, `mqtts://broker.example.com/registries/supplier/read/`
locates the Registry. The URI
`mqtts://broker.example.com/registries/supplier/read/documents/main/assets/item`
locates Resource metadata and can serve as its `self` URI. The URI
`mqtts://broker.example.com/registries/supplier/document/read/documents/main/assets/item`
locates the document at the same Resource XID. The URI
`mqtts://broker.example.com/registries/supplier/model/read`
locates the Registry model. Core's document-view pointers retain their
usual meaning.

### A.3. Request Flags

The client MUST use only the flag names defined in this section in the
request's `flags` object. The Registry MUST reject unknown names with
`bad_request` during shape validation. `limit` in enabled capabilities
advertises pagination support. The client MUST use `page.limit`, not
`flags.limit`, to request a page size.

The Registry MUST apply Core's semantics and applicability rules for
each supported flag. The client MUST set a presence-only flag (`binary`,
`collections`, or `doc`) to JSON `true` to request it, and omit it
otherwise. The Registry MUST reject `false` for these flags with
`bad_request`.
The [Core `binary` flag][binary] selects the `<RESOURCE>base64` attribute
instead of `<RESOURCE>` for an inlined domain document; it does not
cause an inline or change the JSON reply payload format. When inlining
the four document bytes `null`, the Registry MUST use
`<RESOURCE>base64` even if `binary` was not requested. An explicit JSON
`null` in `<RESOURCE>` in a metadata write requests an empty document,
not the four bytes. The client sends `epoch` as a Core unsigned integer
and `specversion` as a string, not as HTTP query parameters.
For `epoch` placement, see
[Section A.2](#a2-inputs-and-results).

| Flag | JSON form in `flags` |
| --- | --- |
| `filter` | Nonempty array of nonempty arrays of Core filter expressions as strings. Each inner array is an AND; the outer array is an OR. |
| `ignore` | Nonempty array of Core ignore values as strings; `["*"]` requests all supported values. |
| `inline` | Nonempty array of Core inline paths as strings; `"*"` is a path value. |
| `setdefaultversionid` | A Version ID string, `"request"`, or `null` as defined by Core. |
| `sort` | One string in Core's sort attribute and direction notation, such as `"labels.stage=desc"`. |

Array entries are individual values, not HTTP comma-separated query
strings. The Registry MUST report the applicable Core error for a
recognized but inapplicable flag, such as `bad_flag` for `collections`
on a Resource. The Registry MUST report `unsupported_operation` for a
valid and applicable flag it does not support. See
[Section A.1](#a1-native-requests-and-targets) for validation order.
The `filter` flag does not require a unique match on a collection read.

The Registry MUST include `order` in a paginated or sorted
collection result, whether it sorts by default or by the `sort` flag.
The Registry MAY include `order` in an unsorted, unpaginated
collection result and MUST omit it from other results.

When present, `order` is an array of member IDs in returned order, with
exactly one entry for each key in `value`. The array preserves ordering
for clients that do not retain JSON object member order. It does not
guarantee the same order across reads. The
[Core Sort Flag][sort] defines default sorting; this rule does not
require default sorting of unpaginated results.

<a id="a4-native-collection-pagination"></a>

### A.4. Collection Pagination

If it supports [Pagination][pagination] over MQTT, the Registry MUST
advertise `pagination: true` and `limit` in its enabled `flags`. The client
MUST send exactly one member in `page`: `limit` for an initial
collection read or `cursor` for a continuation. For example, use
`page: {"limit": 100}`.

The request's `page.limit` and the reply links' `count`, `offset`, and
`limit` MUST use unsigned decimal JSON number tokens: `0` or a token
matching `[1-9][0-9]*` in its entirety. Signs, fractions, exponents, and
JSON strings are not valid. The values MUST be represented exactly,
without rounding. The request's `page.limit` ranges from 1 through
18446744073709551615.

The client MUST request another page by sending the same read with
`page: {"cursor": "<token>"}` in place of the initial `page` object.
After request validation, the Registry MUST verify that the request topic
matches the original read exactly and that the effective flags match,
including `filter` and `sort`. The Registry MUST compare applicable flags
even if they have no effect on the data in this read. For this comparison,
omitted `flags` and `flags: {}` are equivalent.

The Registry MUST compare effective flag values structurally after
validating them and applying existing defaults. The Registry MUST
ignore object member order, JSON whitespace outside strings, and
differences in JSON string escaping. The Registry MUST compare array
elements in order and decoded strings exactly. The Registry MUST NOT
rewrite filter expressions to test logical equivalence.
For example, reversing two distinct conjuncts in a `filter` group
makes the continuation out of scope even if they select the same
members.

The cursor is an opaque nonempty string provided by the server. It
is scoped to those read parameters, the initial `limit`, and the
authorized caller and Registry context. Serving Registry policy
determines the caller context. The continuation uses the original
limit without sending it again.

The Registry MUST validate the `page` object during request shape
validation and reject a malformed object with `bad_request`. The
Registry MUST check a well-formed `page` object's applicability before
checking support. The Registry MUST first reject `page` on a collection
mutation, including a collection `delete`, with `bad_request`. The
Registry MUST report Core [`pagination_noncollection`][pagination-error] for other
operations with non-collection results.

The Registry MUST report `unsupported_operation` for an otherwise valid
request for pagination that it does not support. The Registry MUST
reject an invalid, expired, or out-of-scope continuation cursor with
`bad_request` and MUST NOT silently start a new sequence.

For a Federation continuation, `bad_request` alone does not establish
inconsistency in the page chain. The resolver MUST preserve the specific
failure from the Registry API and any safe diagnostic. The resolver MUST
report `inconsistent_snapshot` only when evidence establishes a conflict in
the chain. The resolver MUST NOT treat a failed continuation as evidence
of absence or silently restart the read.

The serving Registry MUST paginate only when the client requests it.
The Registry MUST include `page` in `result` for a successful
collection read with `page.limit` or `page.cursor`, even for an empty
or one-page sequence. The Registry MUST omit `result.page` from all
other results. For a collection read without `page`, the Registry MUST
return the complete collection or fail as specified by this binding's
reply limits.

The Registry MUST include the page's members in `value` and MUST NOT
return more than the original `limit` on any page.

`page` contains `links`, an array of objects with a
string `rel` and `cursor`. MQTT uses the opaque `cursor` in place of
Pagination's URI-Reference [`link`][page-target]. The Registry MUST include a `next` link if
another page exists and MUST omit it on the last page. The Registry
MUST follow the [Pagination link relations and attributes][page-links],
including the [`rel`][page-relation] semantics.

Link objects MAY also contain `count`, `offset`, `limit`, and
`expires`. When present, `count`, `offset`, and `limit` use the decimal
token syntax above and MUST be in the unsigned 64-bit range, subject to
the [Pagination server attribute constraints][page-links] for those fields.
Pagination [`expires`][page-expiry], if present, is a
JSON string in the [Core timestamp][core-types] format.

The server does not send an HTTP `Link` header, and a cursor does not
imply an immutable snapshot. Each page is one logical reply and follows the
[same transfer limits](#security-and-reply-limits) as an unpaginated
collection, document, or export reply.
HTTP byte ranges and HTTP conditional headers have no MQTT counterpart
here; Core epoch preconditions apply.

## References

- [xRegistry Federation][reads]
- [xRegistry Core document view][doc] and [Pagination][pagination],
  revision `3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71`
- [MQTT Version 5.0][mqtt5]
- [RFC 2119: Requirement Levels][rfc2119]
- [RFC 4648: Base-N Encodings][base64]
- [RFC 9562: UUIDs][uuid]

[reads]: ../federation/spec.md#read-operations
[federation-mqtt]: ../federation/spec.md#mqtt-native-reads
[binding-selection]: ../federation/spec.md#discovery-and-binding-selection
[snapshots]: ../federation/spec.md#snapshots-and-completeness
[core]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md
[events]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/events.md
[cloudevents-mqtt]: https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/bindings/mqtt-protocol-binding.md
[http-api]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/http.md#registry-http-apis
[http-export]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/http.md#get-export
[http-resource-post]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/http.md#post-groupsgidresourcesrid
[http-mutations]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/http.md#creating-or-updating-entities
[core-errors]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#error-processing
[core-types]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#data-types
[core-txid]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#xregistry-transaction-id
[core-documenturl]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#documenturl-attribute
[self]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#self-attribute
[xid]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#xid-attribute
[ids]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#singularid-id-attribute
[collections]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#registry-collections
[flags]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#request-flags
[binary]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#binary-flag
[sort]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#sort-flag
[pagination]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/pagination/spec.md
[page-links]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/pagination/spec.md#server-attributes
[page-target]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/pagination/spec.md#link
[page-relation]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/pagination/spec.md#rel
[page-expiry]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/pagination/spec.md#expires
[pagination-error]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#pagination_noncollection
[errors]: ../federation/spec.md#errors
[advertisements]: ../models/registry/spec.md#51-common-fields
[selection]: ../models/registry/spec.md#62-advertisement-selection
[catalog-errors]: ../models/registry/spec.md#8-error-handling
[doc]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#doc-flag
[media-type]: https://github.com/xregistry/spec/blob/3cfd1657f0efff4b7c73ff8b1b095ec91ce9cf71/core/spec.md#contenttype-attribute
[http-media-type]: https://www.rfc-editor.org/rfc/rfc9110#section-8.3.1
[mqtt5]: https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html
[mqtt-expiry]: https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html#_Toc3901112
[rfc2119]: https://www.rfc-editor.org/rfc/rfc2119
[rfc3986]: https://www.rfc-editor.org/rfc/rfc3986#section-2.3
[base64]: https://www.rfc-editor.org/rfc/rfc4648
[base64-general]: https://www.rfc-editor.org/rfc/rfc4648#section-3
[base64-canonical]: https://www.rfc-editor.org/rfc/rfc4648#section-3.5
[base64-standard]: https://www.rfc-editor.org/rfc/rfc4648#section-4
[uuid]: https://www.rfc-editor.org/rfc/rfc9562#section-5.4
