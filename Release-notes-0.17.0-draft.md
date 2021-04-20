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
-pe 's/import ch.tutteli.atrium.api.verbs.(assert|assertThat)/import ch.tutteli.atrium.api.verbs.expect/g;' \
-pe 's/(assert|assertThat)\(/expect\(/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.toBe/import ch.tutteli.atrium.api.$1.en_GB.toEqual/g;' \
-pe 's/([. ]toBe([\( ])/$1toEqual$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.notToBe/import ch.tutteli.atrium.api.$1.en_GB.notToEqual/g;' \
-pe 's/([. ])notToBe([\( ])/$1notToEqual$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isSameAs/import ch.tutteli.atrium.api.$1.en_GB.toBeTheInstance/g;' \
-pe 's/([. ])isSameAs([\( ])/$1toBeTheInstance$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isNotSameAs/import ch.tutteli.atrium.api.$1.en_GB.notToBeTheInstance/g;' \
-pe 's/([. ])isNotSameAs([\( ])/$1notToBeTheInstance$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isA/import ch.tutteli.atrium.api.$1.en_GB.toBeAnInstanceOf/g;' \
-pe 's/([. ])isA</$toBeAnInstanceOf</g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isNoneOf/import ch.tutteli.atrium.api.$1.en_GB.notToBeOneOf/g;' \
-pe 's/([. ])isNoneOf[\( ])/$1notToBeOneOf$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.isNotIn/import ch.tutteli.atrium.api.$1.en_GB.notToBeIn/g;' \
-pe 's/([. ])isNotIn[\( ])/$1notToBeIn$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.containsNot/import ch.tutteli.atrium.api.$1.en_GB.notToContain/g;' \
-pe 's/([. ])containsNot[\( ])/$notToContain$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.containsRegex/import ch.tutteli.atrium.api.$1.en_GB.toContainRegex/g;' \
-pe 's/([. ])containsRegex[\( ])/$toContainRegex$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.contains/import ch.tutteli.atrium.api.$1.en_GB.toContain/g;' \
-pe 's/([. ])contains[\( ])/$toContain$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.startsWith/import ch.tutteli.atrium.api.$1.en_GB.toStartWith/g;' \
-pe 's/([. ])startsWith[\( ])/$toStartWith$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.startsNotWith/import ch.tutteli.atrium.api.$1.en_GB.notToStartWith/g;' \
-pe 's/([. ])startsNotWith[\( ])/$notToStartWith$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.endsWith/import ch.tutteli.atrium.api.$1.en_GB.toEndWith/g;' \
-pe 's/([. ])endsWith[\( ])/$toEndWith$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.endsNotWith/import ch.tutteli.atrium.api.$1.en_GB.notToEndWith/g;' \
-pe 's/([. ])endsNotWith[\( ])/$notToEndWith$2/g;' \
-pe 's/import ch.tutteli.atrium.api.fluent.en_GB.isEmpty/import ch.tutteli.atrium.api.fluent.en_GB.toBeEmpty/g;' \
-pe 's/.isEmpty\(/.toBeEmpty\(/g;' \
-pe 's/import ch.tutteli.atrium.api.fluent.en_GB.isNotEmpty/import ch.tutteli.atrium.api.fluent.en_GB.notToBeEmpty/g;' \
-pe 's/.isNotEmpty\(/.notToBeEmpty\(/g;' \
-pe 's/import ch.tutteli.atrium.api.fluent.en_GB.isNotBlank/import ch.tutteli.atrium.api.fluent.en_GB.notToBeBlank/g;' \
-pe 's/.isNotBlank\(/.notToBeBlank\(/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.matches/import ch.tutteli.atrium.api.$1.en_GB.toMatch/g;' \
-pe 's/([. ])matches[\( ])/$toMatch$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.mismatches/import ch.tutteli.atrium.api.$1.en_GB.notToMatch/g;' \
-pe 's/([. ])mismatches[\( ])/$notToMatch$2/g;' \
-pe 's/import ch.tutteli.atrium.api.(fluent|infix).en_GB.hasSize/import ch.tutteli.atrium.api.$1.en_GB.toHaveSize/g;' \
-pe 's/([. ])hasSize[\( ])/$toHaveSize$2/g;' \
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
