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

**Full Changelog**: https://github.com/tegonal/gt/compare/v1.0.0...v1.1.0

<a name="new-features"></a>
# New Features

<a name="new-features-api"></a> 
## All APIs
- `CharSequence.toContain....matchFor(Regex)` as replacement for `...regex(Regex)`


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
- use kotlin 1.8.21 but api/languageLevel 1.4 #1454 
- update to gradle 8.1.1 #1455 
- rewrite build to build-logic #1465 => big thanks to @vlsi for the idea and most of the work
- [typo fixed in README.md](https://github.com/robstoll/atrium/pull/1472) => thanks to @jufickel-b 

<a name="deprecation"></a>  
# Deprecation
- deprecated Kotlin 1.3 support, i.e. deprecated the package ch.tutteli.atrium.api.fluent.en_GB.kotlin_1_3  => we moved the functions to 
  ch.tutteli.atrium.api.fluent.en_GB (same same for infix), use those instead
- `CharSequence.toContain....regex(Regex)` => use `...matchFor(Regex)`

## Deprecations with 1.2.0
- rename StringBuilder.appendln() to appendLine (to follow kotlin)

## Deprecations with 1.3.0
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
- dropped support for Kotlin 1.2
- support for Kotlin 1.3 is deprecated and will be dropped with Atrium v1.2.0 (we emit languageLevel = 1.4, should still be consumable by Kotlin 1.3 as long as we don't use a feature which was introduced with Kotlin 1.4 -- no guarantee though)
- use the IR compiler backend for JVM
- dropped the support for jdk 14 (i.e. we no longer build against it, most likely it still works without problems) and officially support jdk 17)

*Unplanned*
- was planned to be deprecated but Windows was in the way due to its case-insensitive file system: we renamed the package `ch.tutteli.atrium.api.fluent.en_GB.creating.charsequence.contains` to charsequence.toCtonain` but dropped the old instead of deprecation -- same same for the infix API => this is a binary backward-compatibility break, please re-compile
- renamed parameter name of `CharSequence... the keyValues` from keyValues to entries since `keyValues` is deprecated in favour of `entries`. We don't expect that people are using named parameters with the infix API (as they disallow to use a function as infix call). But in cas you do, then please give feedback.

## Breaking Changes with 1.2.0
- we will switch from LEGACY compiler backend to IR backend for JS
- we will drop support for translating the output - API will persist until 1.3.0 but we might already only use UsingDefaultTranslator
- we might introduce interface groups for ReporterBuilder - binary compatibility break
- we drop the kotlin_1_3 extension which was deprecated with Atrium 1.1.0
- BulletPointProvider might use a BulletPointIdentifier from a different package

<a name="migration"></a>
# Migrating deprecated functionality

Use the ReplaceWith in the corresponding `@Deprecated` annotations.

Please have a look at older release-notes in case you don't migrate from 1.0.0

<a name="sponsors"></a> 
# Sponsors

We would like to thank &nbsp; [![Tegonal Genossenschaft](https://www.tegonal.com/assets/images/tegonal_text_logo_green.svg)](https://tegonal.com) (Tegonal Cooperative, Bern, Switzerland) for sponsoring the time @robstoll is working on Atrium.

*Are you using Atrium at work?* 

Please consider to support the project as well by:
- sponsoring [robstoll](https://github.com/sponsors/robstoll) (Author and main contributor)
- share your expectation functions with others
- report bugs
- provide feedback in case you miss a feature
