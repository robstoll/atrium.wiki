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

**Full Changelog**: https://github.com/robstoll/atrium/compare/v1.0.0...v1.1.0

<a name="new-features"></a>
# New Features

<a name="new-features-api"></a> 
## All APIs
- `CharSequence.toContain....matchFor(Regex)` as replacement for `...regex(Regex)` #1499 
- Add notToBeAnInstanceOf #1400 => thanks to @AncutaIoan
- introduce expectGrouped (ExpectGrouping) and group #1560 => see [data-driven testing](https://github.com/robstoll/atrium/tree/v1.1.0/README.md#data-driven-testing) for examples and explanation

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
- change report for notToEqualNull #330 => thanks to @JordanllHarper
- also discourage the usage of notToEqual in case of nullable BigDecimal #1507 
- typo fixed in README.md #1472 => thanks to @jufickel-b 
- restrict E in Expect<Optional<E>>.toBePresent to : Any #1509 => thanks to @Nikos-Tsiougranas 
- add samples for BigDecimal expectation functions in api-infix #1505 => thanks to @VarunEnishetty 
- samples for CharSequence.toContain.atMost #1517 => thanks to @Nikos-Tsiougranas 
- samples for CharSequence.toContain.atLeast.butAtMost #1515 => thanks to @Nikos-Tsiougranas 
- samples for CharSequence.toContain.atMost #1517 => thanks to @Nikos-Tsiougranas 
- samples for CharSequence.toContain.exactly #1516 => thanks to @Nikos-Tsiougranas 
- samples for CharSequence.toContain...value #1520 => thanks to @Nikos-Tsiougranas 
- samples for CharSequence.toContain...values #1519 => thanks to @Nikos-Tsiougranas 
- samples for CharSequence.toContain...regex/matchFor #1521 => thanks to @Nikos-Tsiougranas 
- samples for CharSequence.toContain...elementsOf #1522 => thanks to @Nikos-Tsiougranas 
- samples for Iterable.toContain.exactly #1544 => thanks to @Nikos-Tsiougranas 
- samples for Map.toContain....entry #1555 => thanks to @danherrera
- samples for Map.toContain....entries #1556 => thanks to @danherrera
- samples for Map.toContain....entriesOf #1557 => thanks to @danherrera
- add Map.toContain... infix samples #1567 => thanks to @danherrera
- add CharSequence.ignoringCaseWithNotChecker sample #1571 
- add JVM kotest sample project #1325 => thanks to @ReccaFlames
- use kotlin 1.8.21 but api/languageLevel 1.4 #1454 (except for the kotlin 1.3 module)
- update to gradle 8.1.1 #1455 
- rewrite build to build-logic #1465 => big thanks to @vlsi for the idea and most of the work
- introduce (build)libs.versions.toml and move yarn.lock into /gradle #1566 
- create sample project to demonstrate how Atrium can be used in combination with TestNG #1562 => thanks to @Zuretto

<a name="deprecation"></a>  
# Deprecation
- deprecated Kotlin 1.3 support, i.e. deprecated the package ch.tutteli.atrium.api.fluent.en_GB.kotlin_1_3  => we moved the functions to 
  ch.tutteli.atrium.api.fluent.en_GB (same same for infix), use those instead
- `CharSequence.toContain....regex(Regex)` => use `...matchFor(Regex)`
- api-infix: keyValues in the context of mapLike => use entries

## Deprecations with 1.2.0
- 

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
- dropped support for Kotlin 1.2 (support for Kotlin 1.3 is deprecated and will be dropped with Atrium v1.2.0 -- we will emit languageLevel = 1.4, which in theory should still be consumable by Kotlin 1.3 as long as we don't use a feature which was introduced with Kotlin 1.4 -- no guarantee though)
- we use the IR compiler backend for JVM
- dropped the support for jdk 14 (i.e. we no longer build against it, most likely it still works without problems) and officially support jdk 17)

*Unplanned*
- was planned to be deprecated but Windows was in the way due to its case-insensitive file system: we renamed the package `ch.tutteli.atrium.api.fluent.en_GB.creating.charsequence.contains` to charsequence.toCtonain` but dropped the old instead of deprecation -- same same for the infix API => this is a binary backward-compatibility break, please re-compile
- renamed parameter name of `Map... the keyValues` from keyValues to entries since `keyValues` is deprecated in favour of `entries`. We don't expect that people are using named parameters with the infix API (as they disallow to use a function as infix call). But in cas you do, then please give feedback.
- fixed typo in mapLikeToCntain => mapLikeToContain, this is a bc break, please re-compile

## Breaking Changes with 1.2.0
- we will switch from LEGACY compiler backend to IR backend for JS
- we will drop support for translating the output - API will persist until 1.3.0 but we might already only use UsingDefaultTranslator
- we might introduce interface groups for ReporterBuilder - binary compatibility break
- we drop the kotlin_1_3 extension which was deprecated with Atrium 1.1.0
- BulletPointProvider might use a BulletPointIdentifier from a different package
- we might drop the experimental expectExtension such as `expect(...).withOptions` provide it in a different form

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
