This page and children are for a revamped version of the EtherCIS project that will enable more developers to collaborate, simplify and improve build products, and take the pressure off its inventor, Christian Chevalley. Why 'Mk II'? Well as Deep Purple proved in the 70s, MkII is in fact the best version of anything...

## Goals

1. production quality deliverables
1. achieve code quality through unit and integration tests [vitagroup]
1. ensure build stability for current deployers
1. reduce workload for Christian
1. reduce 'dependency hell' for deployers
1. better separation of developer changes from build, with better control over merging
1. build products to suit different user types, e.g. Maven, Docker
1. common Git repo workflow that everyone uses
1. ADL2/AOM2/OPT2 implementation
1. support for openEHR demographics
1. usage of standard frameworks (e.g. Spring Boot) [vitagroup]

## Assumptions & Constraints

This project will largely be executed by a number of remote groups, initially located in UK, Germany, Thailand, Brazil, but of course this will change over time. This presents certain challenges for working together, especially in an agile way. The timezones of UK/Germany/Brazil can just about considered as one (Brazil is 2h behind UK in European winter months); Thailand is more difficult, but Christian is used to the situation.

## Resources

### Team & Roles

We will have developers from:
* Adoc - Christian Chevalley
* Ripple (UK) - xx
* HighMed (Germany) - xx
* Commercial partners - xx
* Core Consulting (Brazil) - xx
* others

Over time, the team members will change and move around, so it is essential that that it is clear how everyone should operate on a 'role' basis.

In order to achieve coherence in the architecture and also in project management, we will need to have some roles, such as the following:
* chief architect - ensure architecture remains coherent, and that proposed changes make sense.
* merge/build manager - ensure that the downstream builds remain coherent, and correct. Heavily aided by continuous build/test environment.
* test engineer - primary author and maintainer of the test environment.

### Team Communication

Since the team is spread across multiple countries, we will need to rely heavily on electronic communications, as follows:

* an asynch chat tool - currently this is Gitter
* reliable issue tracking for bugs, fine-grained fixes etc - currently Github issues
* project management view, for planning work - e.g. Jira
* teleconf facility for team meetings
** some teams love weekly standups. Having experienced them, I am not a great fan of forced meetings at more than 2-week or month intervals. One suggestion would be routine monthly dev meeting, with ad hoc telecons to discuss issues as needed.

### Project Management

As the team grows, and the number of build product users / customers grows as well, it will be essential to have a defined roadmap at all times, with estimates (regularly updated), and worker time tracking, in order to determine progress. We will also need the usual plan of release milestones, and the ability to put any change request (CR) onto any release. We also need to maintain an issue tracker for customers.

An initial proposal to achieve this is:
* do the project planning, release management, time tracking on Jira or a similar tool, in agile mode.
* provide a Jira help-desk project to capture customer problem reports, issues, etc. These issues will generally lead to new CRs in the main Jira project.
* do the fine-grained management of bug resolution, implementation decisions with the Github repo issue trackers.

## Architecture

### Services

The authentication should use the OpenID Connect/ OAuth 2.0 standard instead of a custom implementation as it is right now.  Furthermore, the current service layer implementation should be replaced by one who uses the Spring Boot application framework, this would not only make using OAuth 2.0 trivial, since there is already an implementation for Spring Boot, but also reduce the code complexity [vitagroup].

It should be a priority to make the REST Endpoints compatible with the OpenEHR REST EHR API as soon as it is final.[vitagroup].

### openEHR Demographics

### Semantic - ADL2/AOM2/OPT2
We propose to make EtherCIS the first openEHR implementation to migrate to ADL2, and to enable openEHR to determine the steps more clearly for other implementers to do the same.

### Deployment Architecture

## Documentation

## Build Management
(vitagroup) For continuous integration CircleCI has a free Plan for open source Projects, as has sonarcloud for code analysis.  In generality, part of the build process should be automatic and comprehensive Unit and Integration tests.  We should priories code quality and error freedom before features. (/vitagroup)
## Test Environment

## GitHub Repo Management

Firstly we need to standardise the Git workflow everyone is using. It MUST be exactly the same. The workflow should probably either be [git-flow](https://nvie.com/posts/a-successful-git-branching-model/), or the [hackernoon variant](https://hackernoon.com/a-branching-and-releasing-strategy-that-fits-github-flow-be1b6c48eca2).

Either of these workflows can be used to separate developer changes from the build master, and ensure quality is maintained in the build products.