# Table of Content
- [New Features](#new-features)
  - [API](#new-features-api)
  - [Logic/Core aka write own expectation functions](#new-features-logic-core)
- [Fixes](#fixes)
- [Improvements](#improvements)
- [Deprecation](#deprecation)
- [Breaking Changes](#breaking-changes)
- [Migrating deprecated functionality](#migration)
- [Sponsors](#sponsors)

<a name="new-features"></a>
# New Features

<a name="new-features-api"></a> 
## All APIs
- notToHaveElementsOrAny
- notToHaveElementsOrAll
- notToHaveElementsOrNone
- deprecate ChronoZonedDateTime.toBeLessThan etc. #709 => thanks to @JordanllHarper 

## api-fluent-en_GB
- no fluent only additions this time

## api-infx-en_GB
- no infix only additions this time

<a name="new-features-logic-core"></a> 
## Logic / Core 
- none this time

<a name="fixes"></a>
# Fixes
- none this time

<a name="improvements"></a>  
# Improvements
- Hint not to contain #1156 
- migrate DescriptiveWithBasedOnSubjectSpec from spek to kotest #1194 => thanks to @jakubriegel
- migrate BulletPointProviderSpec from spek to kotest #1195 => thanks to @jakubriegel
- migrate AtriumErrorSpec from spek to kotest #1196 => thanks to @jakubriegel
- migrate AdjustStackSpec from spek to kotest #1201 => thanks to @Dark-Knight11
- migrate TextSpec from spek to kotest #1197 => thanks to @Dark-Knight11
- migrate fluent-en_GB SmokeTest from spek to kotest #1202 => thanks to @Dark-Knight11
- rewrite readme-examples/build.gradle to build.gradle.kts #1159 => thanks to @jakubriegel
- Added SequenceSubjectChangerSamples.kt with samples #1179 => thanks to @JordanllHarper
- rewrite misc/tools/atrium-js-sample-test/build.gradle to build.gradle.kts #1160 => thanks to @femialaka
- rewrite misc/tools/atrium-samples-test/build.gradle to build.gradle.kts #1161 => thanks to @Stexxe
- add ResultExpectationSamples also to api-infix #1157 
 add samples for iterableSubjectChangers to api-fluent and api-infix #1038 => thanks to @simonNozaki 
- add samples for sequenceSubjectChangers also to api-infix #1046 => thanks to @JordanllHarper

<a name="deprecation"></a>  
# Deprecation

TODO check
- we will switch to the new MPP plugin, could be we have to deprecate a few things in this context

## Deprecations with 0.20.0
We will make a major refactoring on core and logic level. Those changes should not affect most Atrium users. It might affect you if you:
- created own expectation function based on `assertionBuilder` or other types which are defined in core or logic. 
- use an own expectation verb

Migration steps/pointers will be provided in the release notes as usual.

The following changes are planned:
- replace `Assertion` with `Proof` and along with it rename many types incorporating Assertion in its name or in its package's name => we will remove Assertion and co. with 0.22.0 at the latest)
- re-write reporting entirely, a lot of types in `ch.tutteli.atrium.reporting` will be affected (could be we move this to 0.21.0)
- rename StringBuilder.appendln() to appendLine (to follow kotlin)

<a name="breaking-changes"></a>  
# Breaking Changes
*Planned* (previously deprecated or announced)
- removed COULD_NOT_EVALUATE_DEFINED_ASSERTIONS => will be removed without replacement
- removed VISIT_COULD_NOT_EVALUATE_ASSERTIONS => will be removed without replacement
- removed ContainsAssertionCreator#getDescriptionContains => use descriptionToContain
- removed InOrderOnlyReportingOptions.showOnlyFailingIfMoreElementsThan => use showOnlyFailingIfMoreElementsThan
- removed InOrderOnlyReportingOptions.numberOfElementsInSummary => use maxNumberOfExpectedElementsForSummary
- removed ErrorMessages enum entries which contained ASSERTION

TODO check

- all Description...Assertion.kt => use use the replacement from Description...Expectation.kt
- DescriptionBasic.IS => use TO_BE instead
- DescriptionBasic.IS_NOT => use NOT_TO_BE instead
- maplike.contains.checkers.* => looks like they were introduced by accident, they will be removed with 0.19.0 without replacement



- removed the pre-defined assertion verbs `assert` and `assertThat` as they do not fit the to + infinitive naming schema => switch to `expect`
- moved expectation functions already following the `to + infinitive` convention from ...Assertions.kt to the corresponding ...Expectations.kt file which is a binary breaking change => please re-compile your sources
- renamed files named charSequence/iterableLike/mapLikeContains... to charSequence/iterableLike/mapLikeToContain which is a binary breaking change => please re-compile your sources
- we will generate jdk 11 byte code (yes, we skip jdk8 as newer android versions support jdk11 byte code) an no longer jdk1.6 (and thus also rely on Kotlin's stlib-jdk8) => might affect you in case you still generate jdk1.6 or jdk1.8 in tests as inlining will not work (jdk11 code cannot be inlined into jdk1.6 or jdk1.8)


*Unplanned*
- added InAnyOrderOnlyReportingOptions to `inAnyOrder.only` => please re-compile
- added InOrderOnlyReportingOptions and InAnyOrderOnlyReportingOptions to `inOrder.only.grouped` => please re-compile
- InOrderOnlyMatcher.addSingleEntryAssertion now expects a DescriptionIterableLikeExpectation instead of a DescriptionIterableAssertion => we guess this should not affect 99.999% of the users :laughing: 
- renamed WithInOrderOnlyReportingOptions.report to WithInOrderOnlyReportingOptions.options


## Breaking Changes with 0.19.0
First of all, see deprecation above which will be removed with 0.19.0, some of them are breaking as well

- might be that we need to change package names which is a binary and source backward compatibility break in case we switch to the new Kotlin MPP plugin with 0.19.0

## Breaking Changes with 0.20.0
- we will drop support for Kotlin 1.2 and fuse the api extensions for kotlin 1.3 into the normal api modules.
- we drop support for jdk 14 (i.e. we no longer build against it, most likely it still works without problems) and officially support jdk 17
- BulletPointProvider will most likely use a BulletPointIdentifier from a different package

## Breaking Changes with 0.21.0
- not pre-seen for now

## Breaking Changes with 0.22.0
- we will remove all deprecated...Assertions.kt files in all APIs
- we will remove all deprecated... files in the translation modules
- we will remove all deprecated stuff on the logic/core level

## Breaking Changes with 1.0.0
See [atrium-roadmap -> Milestone 1.0.0](https://github.com/robstoll/atrium-roadmap/issues?utf8=%E2%9C%93&q=is%3Aissue+milestone%3A1.0.0+)

<a name="migration"></a>
# Migrating deprecated functionality

Use the ReplaceWith in the corresponding `@Deprecated` annotations.

Please have a look at older release-notes in case you don't migrate from 0.17.0

<a name="sponsors"></a> 
# Sponsors

We would like to thank &nbsp; [![Tegonal GmbH](https://www.tegonal.com/assets/images/tegonal_text_logo_green.svg)](https://tegonal.com)   (Tegonal GmbH, Bern, Switzerland) for sponsoring the time @robstoll is working on Atrium.

*Are you are using Atrium at work?* 

Please consider to support the project as well by:
- sponsoring [robstoll](https://github.com/sponsors/robstoll) (Author and main contributor)
- share your expectation functions with others
- report bugs
- provide feedback in case you miss a feature
