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
- all enums in atrium-translations-de_CH were deprecated, switch to atrium-translations-en_GB (we will drop it with Atrium v1.3.0)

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
- we dropped the support for atrium-translations-de_CH
- we removed Translator- and related -Specs. Will only bother you in case you implemented an own Translator etc. As announced, Atrium drops support for translation. 

*Unplanned*
- none this time

*breaking internal changes* (no guarantees given, stated here in case you still used some of it):
- FeatureExpectImpl renamed parameter `assertions` to `proofs` => you might need to rename your named arguments
- 


## Breaking Changes with 1.4.0
- we will remove deprecated functionality in `impl` packages (sometimes without replacement). As always there are no backward compatibility guarantees for classes in `impl` packages, use at your own risk


- we will drop support for translating the output - API might persist until 2.0.0 but we might already only use UsingDefaultTranslator
- we might introduce interface groups for ReporterBuilder - binary compatibility break
- BulletPointProvider might use a BulletPointIdentifier from a different package
- we might drop the experimental expectExtension such as `expect(...).withOptions` provide it in a different form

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
