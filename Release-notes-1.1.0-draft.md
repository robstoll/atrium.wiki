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
- none this time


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
- none this time

<a name="deprecation"></a>  
# Deprecation
- none this time

## Deprecations with 1.1.0
- we will drop the support for internationalization with 1.2.0, all functions involving Translatable will be deprecated in v1.1.0
- we will rename the package `ch.tutteli.atrium.api.fluent.en_GB.creating.charsequence.contains` to charsequence.toCtonain` and thus deprecated the existing packages (will be dropped with 1.5.0 latest) -- same same for the infix API
- same same for iterable.toContain (fluent and infix API)
- we will drop support for Kotlin 1.2 and deprecate the package ch.tutteli.atrium.api.fluent.en_GB.kotlin_1_3 as we move the functions to 
  ch.tutteli.atrium.api.fluent.en_GB (same same for infix)
- might be we drop `en_GB` from package names
- might be we move BulletPointProvider to another package

## Deprecations with 1.2.0
We will make a major refactoring on core and logic level. Those changes should not affect most Atrium users. It might affect you if you:
- created own expectation function based on `assertionBuilder` or other types which are defined in core or logic. 
- use an own expectation verb

Migration steps/pointers will be provided in the release notes as usual.

The following changes are planned:
- replace `Assertion` with `Proof` and along with it rename many types incorporating Assertion in its name or in its package's name => we will remove Assertion and co. with 1.5.0 at the latest)
- re-write reporting entirely, a lot of types in `ch.tutteli.atrium.reporting` will be affected (could be we move this to 1.3.0)
- rename StringBuilder.appendln() to appendLine (to follow kotlin)

<a name="breaking-changes"></a>  
# Breaking Changes
*Planned* (previously deprecated or announced)
- Dropped the support for Kotlin 1.2 and Kotlin 1.4 (we emit languageLevel = 1.4, should still be consumable by Kotlin 1.3 as long as we don't use a feature which was introduced with Kotlin 1.4 -- no guarantee).


*Unplanned*
- shouldn't break code but we have restricted the upper-bound of `E` in `Expect<Optional<E>>` to `Any` because `Optional.get` is annotated with `NotNull`. 

## Breaking Changes with 1.1.0
- we will drop support for Kotlin 1.2 (might even drop support for kotlin 1.3)
- we will switch from LEGACY compiler backend to IR backend for JS
- we will use the IR compiler backend for JVM
- we will drop support for jdk 14 (i.e. we no longer build against it, most likely it still works without problems) and officially support jdk 17
- we will drop support for translating the output - API will persist until 1.2.0 but we might already only use UsingDefaultTranslator
- we might introduce interface groups for ReporterBuilder - binary compatibility break

## Breaking Changes with 1.2.0
- we might drop support for kotlin 1.3 (if not already in 1.1.0)
- BulletPointProvider will most likely use a BulletPointIdentifier from a different package

<a name="migration"></a>
# Migrating deprecated functionality

Use the ReplaceWith in the corresponding `@Deprecated` annotations.

Please have a look at older release-notes in case you don't migrate from 0.18.0

<a name="sponsors"></a> 
# Sponsors

We would like to thank &nbsp; [![Tegonal Genossenschaft](https://www.tegonal.com/assets/images/tegonal_text_logo_green.svg)](https://tegonal.com)   (Tegonal Cooperative, Bern, Switzerland) for sponsoring the time @robstoll is working on Atrium.

*Are you using Atrium at work?* 

Please consider to support the project as well by:
- sponsoring [robstoll](https://github.com/sponsors/robstoll) (Author and main contributor)
- share your expectation functions with others
- report bugs
- provide feedback in case you miss a feature
