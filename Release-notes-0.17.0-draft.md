# Table of Content
- [New Features](#new-features)
  - [API](#new-features-api)
  - [Domain/Core aka write own assertion functions](#new-features-domain-core)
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
- basically all assertion functions in api-fluent as we move to a consistent `to + infinitive` naming schema in api-fluent. 
  - deprecated correspondingly all translation enum entries which did not follow this convention
 
## Deprecations with 0.18.0
We will make a major refactoring on core and logic level where we will:
- replace `Assertion` with `Proof` and along with it rename many types incorporating Assertion in its name or in its package's name. 
- re-write reporting entirely, a lot of types in `ch.tutteli.atrium.reporting` will be affected

Those changes should not affect most Atrium users. It will affect you if you:
- created own assertion function based on `assertionBuilder` or other types which are defined in core or logic. 
- use an own assertion verb

Migration steps/pointers will be provided in the release notes as usual.


<a name="breaking-changes"></a>  
# Breaking Changes
*Planned* (previously deprecated or announced)
- none this time

*Unplanned*
- none this time 

## Breaking Changes with 0.18.0
First of all, see deprecation above which will be removed with 0.18.0, some of them are breaking as well

- BulletPointProvider will most likely use a BulletPointIdentifier from a different package

TODO: Check below we should have removed them already in 0.17.0

- we will remove RawString => switch to Text
- we will remove StringBasedRawString => switch to Text
- we will remove Untranslatable.constructor which expect CharSequence and a lambda => use the primary constructor which expects a string
- we will remove Feature.description and FeatureWithCreator.description in api-infix => use descriptionProvider instead
- we will remove domain-builders => switch to atrium-logic
- we will remove domain-robstoll and domain-robstoll-lib => switch to atrium-logic
- we will remove core-robstoll => create components via ComponentFactoryContainer (still experimental currently)
- we will remove core-robstoll-lib => implementation is now part of core
- not really a breaking change but just as info, we will most likely rename core-api to core (as we no longer splitc ore into api and implementation)
- might be that we need to change package names which is a binary and source backward compatibility break in case we switch to the new Kotlin MPP plugin with 0.17.0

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
-pe 's/import ch.tutteli.atrium.api.fluetn.en_GB.toBe/import ch.tutteli.atrium.api.fluent.en_GB.toEqual/g;' \ 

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
