# Publication Examples

<!-- words: cas jsonld py pytest readme workingdrafts -->
<!-- words: deepcopy hashlib hexdigest pathlib publicationerror viewversion walkthrough -->
<!-- words: opcua ua versiondocuments documenturl -->

These examples check the domain-independent
[publication contract](../spec.md) without network I/O. The generated
[Registry capture](registry.json) and authored [document](intro.txt) are synthetic.
The generated manifest binds their exact bytes. `channel.json` selects that
manifest, and `open.json` records the selected manifest and captured Registry
descriptors. The `opcua-` examples select native UA access instead of HTTP. All
endpoints use reserved example domains.

In a deployed publication, the publisher stores captured Registry JSON and
document bytes as xRegistry Version documents, constructs and stores the
manifest as the snapshot's `manifest` Version, then conditionally updates
the channel. Every descriptor selects an exact Version through a Registry
binding. The specification's
[storage boundary](../spec.md#storage-boundary) and
[publishing sequence](../spec.md#publishing-a-snapshot) explain those
responsibilities and the Registry's implementation-specific backing
storage.

Here, the checked-in files supply the captured content, and the sample
builder generates the manifest and selection records locally. It does not
upload them or start a Registry server. `VersionDocuments` associates exact
Version references with local bytes; its `read` method stands in for the
binding's document operation. HTTP and UA references select separate example
access contexts. The same bytes do not establish that real endpoints expose
equivalent Registries.

The builder uses Core's [source model](../../../core/sample-model.json)
and its [expanded model](../../../core/sample-model-full.json). It names
the collections `sets` and `documents`, retaining the singular `file`
to avoid a collision between the external locator and Core `documenturl`.
The captured document view includes the read-only capabilities, model,
model source, entities and document-local navigation. The original
document bytes are stored separately from the captured metadata.
In the manifest, `viewVersion` identifies the Version in the captured view.
The `content.reference` identifies the exact stored Version through which
the reader obtains the bytes. A Registry JSON Version document is not a
request to export changing live metadata.

After changing an authored input, run the builder from the repository root.
It regenerates `registry.json`, the HTTP and UA manifest, channel and
open-record files, updates `publication-package.json`, and replaces the
corresponding HTTP JSON examples and byte counts in the specification:

```console
python workingdrafts/publication/tools/build_samples.py
```

The following checks run from the repository root:

```console
python -B -m pytest workingdrafts/publication/tools -q
```

The suite checks:

- Raw size and digest
- Schema shape and agreement between the open record and the checked
  manifest's scope, completeness, and Registry descriptor
- Document associations
- Case-insensitive Resource collisions
- Missing defaults, absent declarations and unsupported mandatory extensions
- Provenance checks for every source snapshot and separate atomic admission
- Exact Version dispatch, preservation of the UA Registry-root selector,
  and rejection of unsupported bindings
- Rejection of URL-only descriptors and mutable Git/OCI selectors
- Stale head writes and forks
- Rollback epochs and non-reuse of channel Resource XIDs in one Registry

Negative graph cases alter the graph and recompute its digests to check
that invalid graphs are rejected even when byte integrity checks pass.

The helper accepts only this example's self-contained interpreted model and
explicitly rejects aliases. It is not a full Core graph or domain-closure
validator. `VersionDocuments` can use a caller-supplied model lookup for
each selected Registry. The provenance tests supply an example evidence
verifier, not a standard evidence format or a trust service. The channel
helper serializes operations in memory for one owning Registry, so its results
do not establish atomicity, retention or non-reuse across process restarts.
The document map permits mutation to exercise integrity failures; it is not
an immutable storage implementation.
Before claiming conformance, obtain adapter integration evidence for native
binding mapping, HTTP context links and durable server writes.

The composition cases check the manifest's reconstruction record, its source
pins, policy and model, and any source list repeated in the open record.
They verify those inputs without replaying the composition policy.

For local replay, `publication-package.json` contains `reference`/`path`
entries for the HTTP and UA examples. The offline reader checks resolved
containment, duplicate equivalent references and byte/object limits. It
rejects unsafe paths and never contacts a network endpoint. This exercises
byte-bundle replay, not a network binding, Git or OCI native projection.

## Promotion, Rollback and an Already-Open Reader

The following walkthrough runs from the repository root with Python
3.10 or later and the `jsonschema` dependency in
[the repository requirements](../../../tools/requirements.txt).
It creates a second manifest with
preparation history while reusing the first manifest's document Version and
bytes. The in-memory helper starts epochs at one and increments by one. The
[publication contract](../spec.md#publishing-and-opening-a-channel)
requires increasing epochs, not that particular increment. The `reader`
variable below retains a copy of the selected head descriptor, not a full
open record.

```python
from copy import deepcopy
import hashlib
import json
from pathlib import Path
from workingdrafts.publication.tools.publication_examples import (
    Channels, PublicationError, VersionDocuments, check_snapshot, open_package,
)

p = Path("workingdrafts/publication/samples")
context = json.loads((p / "open.json").read_text())
package = json.loads((p / "publication-package.json").read_text())
objects = VersionDocuments()
for entry in package["objects"]:
    objects.put(entry["reference"], (p / entry["path"]).read_bytes())
first = context["snapshot"]
next_manifest = json.loads(objects.read(first["reference"]))
next_manifest["parent"] = first
raw = (json.dumps(next_manifest, indent=2) + "\n").encode()
digest = hashlib.sha256(raw).hexdigest()
second = deepcopy(first)
second_reference = second["reference"]
second_reference["version"] = (
    f"/publications/team/snapshots/{digest}/versions/manifest"
)
second.update(digest="sha256:" + digest, size=len(raw))
objects.put(second["reference"], raw)
channels = Channels()
observation = context["channel"]
reference = observation["reference"]
channel = reference["resource"]
channels.create(channel, context["scope"], first, objects.read)
channels.move(channel, 1, second, objects.read)
record = channels.records[channel]
reader = deepcopy(record["head"])
try:
    channels.move(channel, 1, first, objects.read)
except PublicationError as error:
    print("stale update:", error.code)
channels.move(channel, 2, first, objects.read)
record = channels.records[channel]
print("rollback epoch:", record["epoch"])
print("reader still on second:", reader == second)
manifest = check_snapshot(reader, objects.read)
document, = manifest["documents"]
print("selected Version:", document["viewVersion"])
print("offline package:", open_package(p)["completeness"])
missing = deepcopy(objects)
content = document["content"]
missing.remove(content["reference"])
try:
    check_snapshot(reader, missing.read)
except PublicationError as error:
    print("missing bytes:", error.code)
```

The output is:

```text
stale update: mismatched_epoch
rollback epoch: 3
reader still on second: True
selected Version: /sets/manual/documents/intro/versions/7
offline package: offline-complete
missing bytes: unavailable
```

The walkthrough checks the retained second manifest after the channel
returns to the first. Neither promotion nor rollback creates a document
revision. `offline package` is a separate check of the original checked-in
bundle; the second manifest exists only in memory. The final check removes
content from a copy of the in-memory store and shows that reading the
second snapshot fails explicitly, without substituting other bytes.

The [bundle map](publication-package.json) maps Version references to local
files. Under the
[packaging rules](../spec.md#export-federation-and-binding-equivalence), the
reader applies the same check to bytes stored in those files.
