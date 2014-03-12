# Toolkit Layout
This is a proposal on how an IBMStreams SPL toolkit project should be structured:
## Proposal
A SPL toolkit project in IBMStreams is expected to have a common layout like this, for the project `streamsx.abc`. Note the toolkit is named `com.ibm.streamsx.abc`:
* `LICENSE.md` - Project license file
* `README.md` - Project README file
* `com.ibm.streamsx.abc` - SPL Toolkit directory
* `.../LICENSE.md` - Project license file (duplicated here so that distributions of the toollkit maintain the license)
* `.../com.ibm.streamsx.abc` - Top-level namespace (optional)
* `.../com.ibm.streamsx.abc.efg` - Sub-namespaces (optional), structure can be as deep as is required.
* `.../standard toolkit layout` - Expected layout for a SPL toolkit.
* `.../doc` - Documentation created by SPL doc (optional, but recommended)
* `samples` or `com.ibm.streamsx.abc.samples` Directory for samples using the toolkit. Samples are self-contained and do not depend on any other toolkits that need to be downloaded. Thus a sample in this directory depends on the toolkit and optionally toolkits shipped with IBM InfoSphere Streams.
* `.../com.ibm.streamsx.abc.samplename` - A SPL toolkit with sample use of a feature of the com.ibm.streamsx.abc` toolkit (optional). Note a project may have multiple samples in a single toolkit or multiple toolkits for the toolkit.
* `tests` or `com.ibm.streamsx.abc.tests` - Directory of tests
* `.../??' - Structure to be defined, may be SPL toolkits with test applications, JUnit tests etc.

Note each toolkit that may be distributed independently of the project, must contain a `LICENSE.md` file.

Sample or demonstration use of the `com.ibm.streamsx.abc` toolkit that require additional toolkits are expected to be a project under IBMStreams/samples.