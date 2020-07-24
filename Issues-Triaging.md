# Issues Triaging and Resolving

General issue triaging process for all repos.

## Triaging Process

Issues should be labeled as soon as possible, displaying issue category and whether more information is needed. Issues verified and prioritized by product manager will be included in [one of the projects](https://github.com/orgs/thematters/projects). 

### Categorizing Issues

The following labels categorize basic types of issues.

|Type|Description|
|---|---|
| `question` | general questions, can be closed if answered or documentation added|
| `bug` | the implementation of a feature is not correct|
| `feature request` | request for a new feature|
| `enhancement` | improving existing functionalities or performances|
| `community` | issues related to our community rules or collaboration processes|

The following labels are also used to provide additional classification.
 
|Type|Description|
|---|---|
| `needs more info` | not possible to assign a type label due to missing information|
| `design` | design needed or design related issue|
| `under discussion` | not decided whether the issue is a bug or feature|
| `documentation` | documentation needed|
| `help wanted` | worth implementing but not picked up by core team due to bandwidth etc.|
| `good first issues` | issues easy to pickup for a first time contributor|

## Resolving Process

Issues that are picked up should be added to the [corresponding projects](https://github.com/orgs/thematters/projects), and tracked according to project setup.

### Feature Request

Feature requests needs to be reviewed by product manager. 
* If the feature is already under design and development, product manager should share the related documents, and add the issue to a project for tracking
* If the feature is against general design principal or product direction, product manager should explain the rationale and close the issue
* If the feature is not against principals but not yet discussed, the issue author should discuss the feature on [Matters](https://matters.news/) first. If there are contributors willing to take on design and development, or general support for this feature, product manager should prioritize accordingly. `help wanted` and `design` labels can be added if needed.

### Bug

Bugs need to have descriptions on how to reproduce, otherwise should be labeled as `needs more info`. If a bug can be verified:
* If it is a serious bug, it should be added to the [project](https://github.com/orgs/thematters/projects) for bug tracking
* If it is not a serious bug and exceeds the current bandwidth of Matters team, it should be labeled as `help wanted`
* If it requires a simple fix, it should also be labeled `good first issues` for first time contributors

### Enhancement

