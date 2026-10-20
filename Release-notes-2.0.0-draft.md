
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
- [feature extractor for Iterator.next](https://github.com/robstoll/atrium/issues/1765) - [#1816](https://github.com/robstoll/atrium/pull/1816) => thanks to @hubtanaka
- [Expect.toBeInRange](https://github.com/robstoll/atrium/issues/2051) - [#2055](https://github.com/robstoll/atrium/pull/2055) => thanks to @matcha4smiley
- [Expect<CharSequence>.length](https://github.com/robstoll/atrium/issues/2102) - [#2106](https://github.com/robstoll/atrium/pull/2106) => thanks to @joonseolee

## api-fluent only
- toBeIn, notToBeIn, deprecate notToEqualOneOf/In - [#2201](https://github.com/robstoll/atrium/pull/2201)
- add expectation functions for OffsetDateTime - [#2202](https://github.com/robstoll/atrium/pull/2202)
- [Add feature extractors for SQLException](https://github.com/robstoll/atrium/issues/1421) - [#1821](https://github.com/robstoll/atrium/pull/1821)

## api-infx only
- none this time

> [!CAUTION]
We will discontinue the api-infix, this was the last release, create a feature request in case you should use it

<a name="new-features-logic-core"></a> 
<a name="new-features-core"></a> 
## Core 
- AtriumError now extends AssertionFailedError from opentest4j on the jvm. IntelliJ thus offers the `click to see difference` link which offers a diff view.
- [testFactory as preparation to get rid of spek](https://github.com/robstoll/atrium/pull/1822)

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
- [samples for Iterable.toContain....value](https://github.com/robstoll/atrium/issues/1550) - [#1808](https://github.com/robstoll/atrium/pull/1808) => thanks to @hubtanaka
- [samples for Iterable.toContain....values](https://github.com/robstoll/atrium/issues/1551) - [#1810](https://github.com/robstoll/atrium/pull/1810) => thanks to @hubtanaka
- [samples for Iterable.toContain....entries](https://github.com/robstoll/atrium/issues/1553) - [#1815](https://github.com/robstoll/atrium/pull/1815) => thanks to @hubtanaka
- [add FeatureExtractorSamples to api-infix](https://github.com/robstoll/atrium/issues/1568) - [#1901](https://github.com/robstoll/atrium/pull/1901) => thanks to @ragul-engg
- [rewrite :readme-examples from spek to junit5](https://github.com/robstoll/atrium/issues/1681) - [#1834](https://github.com/robstoll/atrium/pull/1834)
- [migrate js-stubs from kotlin-js to mpp with target js](https://github.com/robstoll/atrium/issues/1887) - [#1921](https://github.com/robstoll/atrium/pull/1921), [#1972](https://github.com/robstoll/atrium/pull/1972) => thanks to @ragul-engg
- [add IterableLikeToContainCheckerSamples to api-infix](https://github.com/robstoll/atrium/issues/1909) - [#1916](https://github.com/robstoll/atrium/pull/1916) => thanks to @ragul-engg
- [add IterableLikeToContainInAnyOrderCreatorSamples to api-infix](https://github.com/robstoll/atrium/issues/1910) - [#1917](https://github.com/robstoll/atrium/pull/1917) => thanks to @ragul-engg
- [add IterableLikeToContainInAnyOrderOnlyCreatorSamples to api-infix](https://github.com/robstoll/atrium/issues/1911) - [#1941](https://github.com/robstoll/atrium/pull/1941) => thanks to @Onaizit3
- [add IterableLikeToContainInOrderOnlyCreatorSamples to api-infix](https://github.com/robstoll/atrium/issues/1912) - [#1971](https://github.com/robstoll/atrium/pull/1971) => thanks to @ragul-engg
- [add IterableLikeToContainInOrderOnlyGroupedCreatorSamples to api-infix](https://github.com/robstoll/atrium/issues/1913) - [#1977](https://github.com/robstoll/atrium/pull/1977), [#1998](https://github.com/robstoll/atrium/pull/1998) => thanks to @AlexChulo
- [remove validate-gradle-wrapper.yml, ensure each workflow uses setup-gradle](https://github.com/robstoll/atrium/issues/1924) - [#1945](https://github.com/robstoll/atrium/pull/1945) => thanks to @kavyanshkhandelwal
- [fix update to junit 5.12.1 in maven sample project](https://github.com/robstoll/atrium/issues/1934) - [#1936](https://github.com/robstoll/atrium/pull/1936) => thanks to @henriquedefreitas
- [fix update to Kotlin 2.1.20 in the multiplatform and js sample projects](https://github.com/robstoll/atrium/issues/1935) - [#1948](https://github.com/robstoll/atrium/pull/1948) => thanks to @amasotti
- [migrate CharSequenceExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/1954) - [#1993](https://github.com/robstoll/atrium/pull/1993) => thanks to @anson-ryea
- [migrate CharSequenceNotToContainExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/1955) - [#1994](https://github.com/robstoll/atrium/pull/1994) => thanks to @hubtanaka
- [migrate CharSequenceNotToContainOrAtMostExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/1956) - [#1999](https://github.com/robstoll/atrium/pull/1999) => thanks to @anson-ryea
- [migrate CharSequenceToContainAtLeastExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/1957) - [#2001](https://github.com/robstoll/atrium/pull/2001) => thanks to @anson-ryea
- [migrate CharSequenceToContainAtMostExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/1958) - [#2005](https://github.com/robstoll/atrium/pull/2005) => thanks to @anson-ryea
- [migrate CharSequenceToContainExactlyExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/1959) - [#1995](https://github.com/robstoll/atrium/pull/1995) => thanks to @markrizkalla
- [migrate CharSequenceToContainNotToContainExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/1960) - [#2031](https://github.com/robstoll/atrium/pull/2031) => thanks to @anson-ryea
- [migrate CollectionExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2009) - [#2082](https://github.com/robstoll/atrium/pull/2082) => thanks to @TomerPacific
- [migrate Fun0ExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2010) - [#2101](https://github.com/robstoll/atrium/pull/2101)
- [migrate IterableExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2012) - [#2113](https://github.com/robstoll/atrium/pull/2113) => Thanks to @FelixSchwer for part of the work
- [migrate IterableNotToContainValuesExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2014) - [#2086](https://github.com/robstoll/atrium/pull/2086) => thanks to @TomerPacific
- [migrate IterableNotToHaveElementsOrAllExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2015) - [#2091](https://github.com/robstoll/atrium/pull/2091) => thanks to @TomerPacific
- [migrate IterableNotToHaveElementsOrAnyExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2016) - [#2100](https://github.com/robstoll/atrium/pull/2100) => thanks to @TomerPacific
- [migrate IterableNotToHaveElementsOrNoneExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2017) - [#2104](https://github.com/robstoll/atrium/pull/2104) => thanks to @TomerPacific
- [migrate IterableToContainInAnyOrderAtLeast1EntriesExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2018) - [#2107](https://github.com/robstoll/atrium/pull/2107) => thanks to @TomerPacific
- [migrate IterableToContainInAnyOrderAtLeast1ValuesExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2019) - [#2114](https://github.com/robstoll/atrium/pull/2114) => thanks to @TomerPacific
- [migrate IterableToContainInAnyOrderNotOrAtMostValuesExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2023) - [#2127](https://github.com/robstoll/atrium/pull/2127) => thanks to @HusseinYasser
- [migrate IterableToContainInAnyOrderOnlyValuesExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2025) - [#2080](https://github.com/robstoll/atrium/pull/2080), [#2090](https://github.com/robstoll/atrium/pull/2090) => thanks to @TomerPacific
- [migrate IterableToContainInAnyOrderOnlyEntriesExpectationsSpec to kotlin-test](https://github.com/robstoll/atrium/issues/2024) - [#2188](https://github.com/robstoll/atrium/pull/2188) => thanks to @ShahriyarSheikh
- Correct a broken link to a source file - [#2160](https://github.com/robstoll/atrium/pull/2160) => thanks to @liblit
- correct capitalization in a usage hint - [#2164](https://github.com/robstoll/atrium/pull/2164) => thanks to @liblit

<a name="deprecation"></a>  
# Deprecation
- notToEqualOneOf/notToEqualOneIn was deprecated => use toBeIn/notToBeIn
- We had to postpone the rewrite from Assertion to Proof initially planned for 1.3.0. This will now follow in 2.0.0 (or 2.1.0), see the next section

## Deprecations with v2.0.0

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
- removed translations_de_CH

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
