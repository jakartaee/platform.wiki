Overview
	1.	Build the API artifacts
	2.	Build the specifications
	3.	Create a PR for the specifications
	4.	Update the schema contents
	5.	Have platform TCK team stage the TCK
	6.	Specification committee ballots
	7.	Release the API artifacts
	8.	Have the specification committee promote the staged TCK

API Repositories:
https://github.com/jakartaee/jakartaee-api.git

API CI Jobs:
https://ci.eclipse.org/jakartaee-platform/
Job descriptions:
https://github.com/jakartaee/platform/tree/main/jenkins

Build a release that is staged in the Jakarta Nexus repository:
https://ci.eclipse.org/jakartaee-platform/job/StagingRelease/
Release the current staged build to maven central:
https://ci.eclipse.org/jakartaee-platform/job/nexus-release/

Specifications:
https://github.com/jakartaee/platform

Build the specifications and then create a PR against the https://github.com/jakartaee/specifications repo for each of the core profile, web profile, and platform spec contents. 

Schemas:
https://github.com/jakartaee/jakarta.ee/tree/src/static/xml/ns

Platform TCK release is handled by the platform TCK team.