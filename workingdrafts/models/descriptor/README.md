# Descriptor Registry Service - Version 1.0-rc4

<!-- words: describedby descriptorid entityid entitytype -->
<!-- words: OpenUSD opc ua GenericRecord hasdocument standalone -->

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

Generated [JSON Schema](schemas/document-schema.json),
[JSON Structure](schemas/document-schema.struct.json),
[Avro](schemas/document-schema.avsc) and [OpenAPI](schemas/openapi.json)
describe the Registry model. The wildcard attribute permits extension
properties; the projections do not enforce the rules of those extensions.
[Descriptor constraints](schema-constraints.json) supplement the generated
JSON Schema for Resource and Version metadata. Enable URI format validation
to check full URI syntax. The `entitytype` string can contain a URI fragment;
`entityid` cannot. The
[publication checks](spec.md#7-validation-and-failure-handling) also cover
identity across Versions, extension rules and the linked representations
needed for the intended use.

Avro uses GenericRecord encoding for wildcard values and encodes
absent OPTIONAL model attributes as null. OpenAPI describes JSON metadata
operations for this Resource.

[CE]: https://github.com/cloudevents/spec/blob/71ff3feb715c1b4fec8ef2b7e647ae1fa4b13089/cloudevents/extensions/descriptor.md
