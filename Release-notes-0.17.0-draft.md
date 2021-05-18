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
- #878 notToBeGreaterThan and notToBeLessThan
- #  toBeEmptyOrAll, toBeEmptyOrNone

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


TODO check if we really did this
- basically all expectation functions in api-fluent as we move to a consistent `to + infinitive` naming schema in api-fluent. 
  - deprecated correspondingly all translation enum entries which did not follow this convention
 
## Deprecations with 0.18.0
We will make a major refactoring on core and logic level where we will:
- replace `Assertion` with `Proof` and along with it rename many types incorporating Assertion in its name or in its package's name => we will remove Assertion and co. with 0.20.0 at the latest)
- re-write reporting entirely, a lot of types in `ch.tutteli.atrium.reporting` will be affected (could be we move this to 0.19.0)

Those changes should not affect most Atrium users. It will affect you if you:
- created own assertion function based on `assertionBuilder` or other types which are defined in core or logic. 
- use an own expectation verb

Migration steps/pointers will be provided in the release notes as usual.


<a name="breaking-changes"></a>  
# Breaking Changes
*Planned* (previously deprecated or announced)
- removed deprecated modules: atrium-core-robstoll, atrium-core-robstoll-lib, atrium-domain-builders (including ExpectBuilder) -- see https://github.com/robstoll/atrium/pull/856
- removed deprecated functions/types which were scheduled to be removed with 0.17.0, i.a. ReporterFactory, RawString, collectForDifferentSubject -- see https://github.com/robstoll/atrium/pull/858 and https://github.com/robstoll/atrium/pull/859
- not really a breaking change but just as info, we renamed core-api to core (as we no longer split core into api and implementation)

*Unplanned*
- none this time 

## Breaking Changes with 0.18.0
First of all, see deprecation above which will be removed with 0.18.0, some of them are breaking as well

- we will move expectation functions already following the `to + infinitive` convention from ...Assertions.kt to the corresponding ...Expectations.kt file


- BulletPointProvider will most likely use a BulletPointIdentifier from a different package
- might be that we need to change package names which is a binary and source backward compatibility break in case we switch to the new Kotlin MPP plugin with 0.18.0
- we will no longer generate jdk 1.6 code but switch to jdk 1.8 and thus also use Kotlin's stlib-jdk8 library

TODO: Check below we should have removed them already in 0.17.0




Moreover:
- 


TODO check if we really carried out the following
- we will remove all deprecated ...Assertions as well as other deprecating stuff on the logic level.


TODO check which points have not been carried out with 0.16.0


- we will rename files on the API level which is a binary break


## Breaking Changes with 1.0.0
See [atrium-roadmap -> Milestone 1.0.0](https://github.com/robstoll/atrium-roadmap/issues?utf8=%E2%9C%93&q=is%3Aissue+milestone%3A1.0.0+)

<a name="migration"></a>
# Migrating deprecated functionality

The following command is carrying out some search & replace so that you don't need to rely on the (unfortunately sometimes buggy) behaviour of ReplaceWith.
```
find ./ -path "*/test/*" -name "*.kt" | xargs perl -0777 -i \
-pe 's/import ch.tutteli.atrium.api.verbs.(assert|assertThat)\n/import ch.tutteli.atrium.api.verbs.expect\n/g;' \
-pe 's/(assert|assertThat)\(/expect\(/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.toBe\n/import ch.tutteli.atrium.api.$1.en_GB.toEqual\n/g;' \
-pe 's/([. ]toBe([\( ])/$1toEqual$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.notToBe\n/import ch.tutteli.atrium.api.$1.en_GB.notToEqual\n/g;' \
-pe 's/([. ])notToBe([\( ])/$1notToEqual$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isSameAs\n/import ch.tutteli.atrium.api.$1.en_GB.toBeTheInstance\n/g;' \
-pe 's/([. ])isSameAs([\( ])/$1toBeTheInstance$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isNotSameAs\n/import ch.tutteli.atrium.api.$1.en_GB.notToBeTheInstance\n/g;' \
-pe 's/([. ])isNotSameAs([\( ])/$1notToBeTheInstance$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isA\n/import ch.tutteli.atrium.api.$1.en_GB.toBeAnInstanceOf\n/g;' \
-pe 's/([. ])isA</$toBeAnInstanceOf</g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isNoneOf\n/import ch.tutteli.atrium.api.$1.en_GB.notToBeOneOf\n/g;' \
-pe 's/([. ])isNoneOf[\( ])/$1notToBeOneOf$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isNotIn\n/import ch.tutteli.atrium.api.$1.en_GB.notToBeIn\n/g;' \
-pe 's/([. ])isNotIn[\( ])/$1notToBeIn$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.containsNot\n/import ch.tutteli.atrium.api.$1.en_GB.notToContain\n/g;' \
-pe 's/([. ])containsNot[\( ])/$notToContain$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.containsRegex\n/import ch.tutteli.atrium.api.$1.en_GB.toContainRegex\n/g;' \
-pe 's/([. ])containsRegex[\( ])/$toContainRegex$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.contains\n/import ch.tutteli.atrium.api.$1.en_GB.toContain\n/g;' \
-pe 's/([. ])contains[\( ])/$toContain$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.startsWith\n/import ch.tutteli.atrium.api.$1.en_GB.toStartWith\n/g;' \
-pe 's/([. ])startsWith[\( ])/$toStartWith$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.startsNotWith\n/import ch.tutteli.atrium.api.$1.en_GB.notToStartWith\n/g;' \
-pe 's/([. ])startsNotWith[\( ])/$notToStartWith$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.endsWith\n/import ch.tutteli.atrium.api.$1.en_GB.toEndWith\n/g;' \
-pe 's/([. ])endsWith[\( ])/$toEndWith$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.endsNotWith\n/import ch.tutteli.atrium.api.$1.en_GB.notToEndWith\n/g;' \
-pe 's/([. ])endsNotWith[\( ])/$notToEndWith$2/g;' \
-pe 's/import ch.tutteli.atrium.api.fluent.en_GB.isEmpty\n/import ch.tutteli.atrium.api.fluent.en_GB.toBeEmpty\n/g;' \
-pe 's/.isEmpty\(/.toBeEmpty\(/g;' \
-pe 's/import ch.tutteli.atrium.api.fluent.en_GB.isNotEmpty\n/import ch.tutteli.atrium.api.fluent.en_GB.notToBeEmpty\n/g;' \
-pe 's/.isNotEmpty\(/.notToBeEmpty\(/g;' \
-pe 's/import ch.tutteli.atrium.api.fluent.en_GB.isNotBlank\n/import ch.tutteli.atrium.api.fluent.en_GB.notToBeBlank\n/g;' \
-pe 's/.isNotBlank\(/.notToBeBlank\(/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.matches\n/import ch.tutteli.atrium.api.$1.en_GB.toMatch\n/g;' \
-pe 's/([. ])matches[\( ])/$toMatch$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.mismatches\n/import ch.tutteli.atrium.api.$1.en_GB.notToMatch\n/g;' \
-pe 's/([. ])mismatches[\( ])/$notToMatch$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.hasSize\n/import ch.tutteli.atrium.api.$1.en_GB.toHaveSize\n/g;' \
-pe 's/([. ])hasSize[\( ])/$toHaveSize$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isLessThan\n/import ch.tutteli.atrium.api.$1.en_GB.toBeLessThan\n/g;' \
-pe 's/([. ])isLessThan[\( ])/$toBeLessThan$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isLessThanOrEqual\n/import ch.tutteli.atrium.api.$1.en_GB.toBeLessThanOrEqualTo\n/g;' \
-pe 's/([. ])isLessThanOrEqual[\( ])/$toBeLessThanOrEqualTo$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isGreaterThan\n/import ch.tutteli.atrium.api.$1.en_GB.toBeGreaterThan\n/g;' \
-pe 's/([. ])isGreaterThan[\( ])/$toBeGreaterThan$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isGreaterThanOrEqualTo\n/import ch.tutteli.atrium.api.$1.en_GB.toBeGreaterThanOrEqualTo\n/g;' \
-pe 's/([. ])isGreaterThanOrEqual[\( ])/$toBeGreaterThanOrEqual$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isEqualComparingTo\n/import ch.tutteli.atrium.api.$1.en_GB.toBeEqualComparingTo\n/g;' \
-pe 's/([. ])isEqualComparingTo[\( ])/$toBeEqualComparingTo$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.toBeWithErrorTolerance\n/import ch.tutteli.atrium.api.$1.en_GB.toEqualWithErrorTolerance\n/g;' \
-pe 's/([. ])toBeWithErrorTolerance[\( ])/$toEqualWithErrorTolerance$2/g;' \
```

Please have a look at older release-notes in case you don't migrate from 0.12.0 - 0.15.0

<a name="sponsors"></a> 
# Sponsors

We would like to thank [Tegonal GmbH](https://www.tegonal.com) for sponsoring Support and PR-Review time.

*Are you are using Atrium at work?* 

Please consider to support the project as well by:
- sponsoring [robstoll](https://github.com/sponsors/robstoll) (Author and main contributor)
- share your expectation functions with others
- report bugs
- provide feedback in case you miss a feature
