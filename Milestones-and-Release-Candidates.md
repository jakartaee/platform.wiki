The platform group supports the use of milestone and release candidate public builds in line with the [Eclipse Foundation Project Handbook](https://www.eclipse.org/projects/handbook/#release-milestones) which states:

_Milestone builds and release candidates are not themselves official releases. Per the Eclipse Foundation Development Process, milestone and release candidate builds are intended to be consumed by a limited audience to solicit, gather, and incorporate feedback from leading edge consumers. A predictable schedule for the delivery of milestone builds is especially valuable when the period of time between formal releases spans multiple months._

_Project teams should include at least one milestone build during every release cycle. The timing of milestone and release candidate builds should be included in release plans._

Such builds should be released to Maven Central to avoid loss of the release due to time based purges of releases from the [Jakarta Staging Repository](https://jakarta.oss.sonatype.org/content/repositories/staging). Such builds should also only depend on other milestone or release candidate builds to avoid users having to incorporate both the public Maven repository as well as the Jakarta staging repository in their build configuration.
