# Descriptor Registry Service - Version 1.0-rc4

<!-- words: describedby descriptorid entityid entitytype -->
<!-- words: OpenUSD opc ua hasdocument standalone uriabsolute -->

See the [specification](spec.md), [model](model.json) and
[design rationale](design/design.md). This working draft maps the portable
Descriptor properties to native xRegistry Version metadata. The `descriptor`
Resource type sets `hasdocument: false`. An ordinary Resource `GET` returns
the default Version's properties alongside the Resource's Core metadata.
An ordinary Version `GET` returns the selected Version's metadata.

The [CloudEvents Descriptor Reference extension][CE] defines `describedby`,
the portable document and its `documentation`, `endpoint` and `message`
properties. For events, `documentation`, if present, serves both the Version
and the events it describes. The
[property mapping](spec.md#43-descriptor-properties) also covers the
proposed WoT, OPC UA and OpenUSD extensions. Core attribute
rules apply to this Registry mapping, not to the standalone CloudEvents
format.

The [sample](samples/descriptor.json) contains Core write inputs for an
asset, an actor and a telemetry stream. The stream uses the same Thing
Description and writer properties as the
[Version response example](spec.md#6-examples).

The working-draft generator discovers [model.json](model.json) and writes
[JSON Schema](schemas/document-schema.json),
[JSON Structure](schemas/document-schema.struct.json),
[Avro](schemas/document-schema.avsc) and [OpenAPI](schemas/openapi.json)
to `schemas`. These generated files describe selected Registry metadata.
The model and specification govern where the generated files differ:

- JSON Schema and OpenAPI use `uriabsolute` from the model to constrain
  `entityid`. Enable URI format validation to check the full syntax.
  Check the [identity rules](spec.md#44-entityid-and-entitytype-attributes)
  separately: `entitytype` is a URI string that can include a fragment and
  requires `entityid` on the same Version.
- The Avro Version record does not represent the absence of the OPTIONAL
  `entityid` and `entitytype` attributes.
- OpenAPI includes a redundant `$details` path and omits some metadata
  writes. See [Retrieval and Publication](spec.md#5-retrieval-and-publication)
  for the metadata-only operations.

The [publication checks](spec.md#7-validation-and-failure-handling) also
cover identity across Versions, extension rules and linked representations.

[CE]: https://github.com/cloudevents/spec/blob/71ff3feb715c1b4fec8ef2b7e647ae1fa4b13089/cloudevents/extensions/descriptor.md
