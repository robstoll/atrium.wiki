
# Table of Content
- [New Features](#new-features)
  - [API](#new-features-api)
  - [Core aka write own expectation functions](#new-features-core)
- [Fixes](#fixes)
- [Improvements](#improvements)
- [Deprecation](#deprecation)
- [Breaking Changes](#breaking-changes)
- [Migrating deprecated functionality](#migration)
- [Sponsors](#sponsors)

**Full Changelog**: https://github.com/robstoll/atrium/compare/v1.2.0...v1.3.0

<a name="new-features"></a>
# New Features

<a name="new-features-api"></a> 
- none this time


<a name="new-features-logic-core"></a> 
<a name="new-features-core"></a> 
## Core 
- none this time

<a name="fixes"></a>
# Fixes
- another hack/workaround for the double exception msg printing problem - [#1751](https://github.com/robstoll/atrium/issues/1751) and [#1802](https://github.com/robstoll/atrium/pull/1802)
- [double error message in intellij now also for JS, find workaround](https://github.com/robstoll/atrium/issues/1803) - [#1804](https://github.com/robstoll/atrium/pull/1804)
- [toContain.exactly.matchFor doesn't work if BnMS Node is used in Pattern](https://github.com/robstoll/atrium/issues/1884) - [#1886](https://github.com/robstoll/atrium/pull/1886)
- [typo in Expect<Map>.notToContainKey](https://github.com/robstoll/atrium/issues/1883) - [#1885](https://github.com/robstoll/atrium/pull/1885)

<a name="improvements"></a>  
# Improvements
- [migrate check-dexer.gradle from groovy to kotlin i.e. to check-dexer.gradle.kts](https://github.com/robstoll/atrium/issues/1456) - [#1949](https://github.com/robstoll/atrium/pull/1949) => thanks to @amasotti
- [Use random github matrix generation](https://github.com/robstoll/atrium/issues/1460) - [#1776](https://github.com/robstoll/atrium/pull/1776) => thanks to @BereKanters
- [samples for CharSequence.toContain... in api-infix](https://github.com/robstoll/atrium/issues/1543) - [#1774](https://github.com/robstoll/atrium/pull/1774) => thanks to @BereKanters


<a name="deprecation"></a>  
# Deprecation
- none this time

## Deprecations with v2.1.0

We will make a major refactoring on core and logic level. Those changes should not affect most Atrium users. It might affect you if you:
- created own expectation function based on `assertionBuilder` or other types which are defined in core or logic. 
- use an own expectation verb
- everything related to Assertions
- everything related to Translatable (Untranslatable, TranslatableWithArgs) => use Text
  - all Description...Expectation -> switch to Description...Proof => you can use the provided ReplaceWith (see also [Migration](#migration) for hints)
- everything in atrium-logic, we move the functionality to core and will drop this module in the future (with 3.0.0 at the latest)
- we will drop the support for internationalization with 3.0.0, all functions involving Translatable will be deprecated in v2.0.0

Migration steps/pointers will be provided in the release notes as usual.

The following changes are planned:
- replace `Assertion` with `Proof` and along with it rename many types incorporating Assertion in its name or in its package's name => we will remove Assertion and co. with 1.5.0 at the latest)
- re-write reporting entirely, a lot of types in `ch.tutteli.atrium.reporting` will be affected (could be we move this to 2.1.0)

<a name="breaking-changes"></a>  
# Breaking Changes
*Planned* (previously deprecated or announced)
- removed Translatable.name/id
- removed Translator, TranslationSupplier, LocaleOrderDecider and implementations

*Unplanned*
- we updated kbox from 1.x to 3.x, should you use kbox as well, then you need to update to a 3.x version as well due to the removal of mapWithIndex (see https://github.com/robstoll/kbox/releases/tag/v2.0.0)
- AtriumError now extends AssertionFailedError from opentest4j in JVM. Should most likely not be a concern but could require a re-compile.

## Breaking Changes with 2.0.0
- we will drop the support for Kotlin 1.4 (most likely require Kotlin 2.0)
- we will require jdk 17 and drop support for jdk 11
- we will remove deprecated functionality in `impl` packages (sometimes without replacement). As always there are no backward compatibility guarantees for classes in `impl` packages, use at your own risk.
- we will switch the CharSequence toContain searches from a non-disjoint search to a disjoint search. Please contact us if you really on a non-disjoint search, we might introduce an option in this case.
- might be we drop `en_GB` from package names
- might be we move BulletPointProvider to another package

## Breaking Changes with 3.0.0
- we will remove everything deprecated in 2.0.0 i.e. everything related to Assertions, Translations etc.


<a name="migration"></a>
# Migrating deprecated functionality

Use the ReplaceWith in the corresponding `@Deprecated` annotations.

Please have a look at older release-notes in case you don't migrate from 1.2.0

<a name="sponsors"></a> 
# Sponsors

We would like to thank &nbsp; [![Tegonal Genossenschaft](https://docs.atriumlib.org/sponsors/tegonal_text_logo_green.svg)](https://tegonal.com) (Tegonal Cooperative, Bern, Switzerland) for sponsoring the time @robstoll is working on Atrium.

*Are you using Atrium at work?* 

Please consider to support the project as well by:
- sponsoring [robstoll](https://github.com/sponsors/robstoll) (Author and main contributor)
- share your expectation functions with others
- report bugs
- provide feedback in case you miss a feature
# 2.0.0

# Table of Content
- [New Features](#new-features)
  - [API](#new-features-api)
  - [Core aka write own expectation functions](#new-features-core)
- [Fixes](#fixes)
- [Improvements](#improvements)
- [Deprecation](#deprecation)
- [Breaking Changes](#breaking-changes)
- [Migrating deprecated functionality](#migration)
- [Sponsors](#sponsors)

**Full Changelog**: https://github.com/robstoll/atrium/compare/v1.2.0...v1.3.0

<a name="new-features"></a>
# New Features

<a name="new-features-api"></a> 
## All APIs
- none this time

## api-fluent
- none this time

## api-infx
- none this time

<a name="new-features-logic-core"></a> 
<a name="new-features-core"></a> 
## Core 
- simpler creation of Proofs (compared to Assertions) by incorporating the ProofContainer into the builder.
- use a tree-like builder for creating Proofs (thanks to @vlsi for the idea)

<a name="fixes"></a>
# Fixes
- none this time

<a name="improvements"></a>  
# Improvements
- better error Reporting

<a name="deprecation"></a>  
# Deprecation
- everything related with Assertion (Assertion, AssertionGroup, AssertionFormatter, assertionBuilder etc. etc.) was deprecated and will be removed with 2.0.0 at the latest -> switch to Proof, see [Migration](#migration) for hints

- everything related to Translatable (Untranslatable, TranslatableWithArgs) => use Text or another InlineElement
  - all Description...Expectation -> switch to Description...Proof => you can use the provided ReplaceWith (see also [Migration](#migration) for hints)
- everything in atrium-logic, we moved the functionality to core and will drop this module in the future (with 2.0.0 at the latest)

## Deprecations with 1.4.0
We will make a major refactoring on core and logic level. Those changes should not affect most Atrium users. It might affect you if you:
- created own expectation function based on `assertionBuilder` or other types which are defined in core or logic. 
- use an own expectation verb
- we will drop the support for internationalization with 1.4.0, all functions involving Translatable will be deprecated in v1.3.0
- might be we drop `en_GB` from package names
- might be we move BulletPointProvider to another package

Migration steps/pointers will be provided in the release notes as usual.

The following changes are planned:
- replace `Assertion` with `Proof` and along with it rename many types incorporating Assertion in its name or in its package's name => we will remove Assertion and co. with 1.5.0 at the latest)
- re-write reporting entirely, a lot of types in `ch.tutteli.atrium.reporting` will be affected (could be we move this to 1.3.0)


<a name="breaking-changes"></a>  
# Breaking Changes
*Planned* (previously deprecated or announced)

=> TODO check what we did
- we will drop support for translating the output - API might persist until 2.0.0 but we might already only use UsingDefaultTranslator
- we might introduce interface groups for ReporterBuilder - binary compatibility break
- BulletPointProvider might use a BulletPointIdentifier from a different package
- we might drop the experimental expectExtension such as `expect(...).withOptions` provide it in a different form

*Unplanned*
- we updated kbox from 1.x to 3.x, should you use kbox as well, then you need to update to a 3.x version as well due to the removal of mapWithIndex (see https://github.com/robstoll/kbox/releases/tag/v2.0.0)
- We switched from Translatable to InlineElement in few places which is source but not binary backward compatible => please re-compile
- we changed the toString representation of Text, never rely on toString of any class in Atrium, the outcome is never considered part of the public API
- AtriumError.create now expects the causingProof, this should most likely not affect you but in case you create AtriumErrors on your own, add the Proof from which the error results.

*breaking internal changes* (no guarantees given, stated here in case you still used some of it):
- FeatureExpectImpl renamed parameter `assertions` to `proofs` => you might need to rename your named arguments

## Breaking Changes with 1.4.0
- we will remove deprecated functionality in `impl` packages (sometimes without replacement). As always there are no backward compatibility guarantees for classes in `impl` packages, use at your own risk.

## Breaking Changes with 2.0.0
- we will switch the CharSequence toContain searches from a non-disjoint search to a disjoint search. Please contact us if you really on a non-disjoint search, we might introduce an option in this case.
- we will require jdk 17 and drop support for jdk 11


<a name="migration"></a>
# Migrating deprecated functionality

Use the ReplaceWith in the corresponding `@Deprecated` annotations.

Please have a look at older release-notes in case you don't migrate from 1.0.0

<a name="sponsors"></a> 
# Sponsors

We would like to thank &nbsp; [![Tegonal Genossenschaft](https://docs.atriumlib.org/sponsors/tegonal_text_logo_green.svg)](https://tegonal.com) (Tegonal Cooperative, Bern, Switzerland) for sponsoring the time @robstoll is working on Atrium.

*Are you using Atrium at work?* 

Please consider to support the project as well by:
- sponsoring [robstoll](https://github.com/sponsors/robstoll) (Author and main contributor)
- share your expectation functions with others
- report bugs
- provide feedback in case you miss a feature
