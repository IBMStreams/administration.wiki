#  Toolkit Versions

Proposal is being discussed in [issue #5](https://github.com/IBMStreams/toolkits/issues/5)

It is the toolkit's committers team's decision on how to version and maintain their toolkits. It is highly recommended that a toolkit project follow the [semantic versioning guidelines](http://semver.org/). Following this guideline is a requirement for a project to graduate from incubation.

In IBMStreams Toolkit Version Guideline:
* 2 releases with different code should not have the same version number.
* A toolkit version contains 3 digits. Changes to each of the digits represent what are changed in the toolkit. The assumption we make here is that user will specify dependencies like this in their applications: [1.0.0, 2.0.0) - i.e. from 1.0.0 to 2.0.0 (exclusive)
  1. If the toolkit only contains minor fixes, bump the 3rd digit.
  2. If the toolkit contains significant new functions, but it will continue to be compatible with previous version, bumb the 2nd digit
  3. If the toolkit contains incompatible changes, bump the first digit.
* Each toolkit repository should document their versioning strategy or simply refer to the wiki if they decide to follow this guideline.

Note: This follows the IBM Streams guidelines for toolkit versioning.
* http://www.ibm.com/support/knowledgecenter/SSCRJU_4.0.0/com.ibm.streams.dev.doc/doc/versioningguidelines.html?lang=en