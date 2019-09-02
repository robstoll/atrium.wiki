This page shall show which requirements Atrium wants to fulfil, why and for whom.

# Personas
We see roughly three Personas using Atrium:
1. **Newcomer**, a developer which uses only built-in functionality provided by Atrium's API => new assertion functions are only created by composing other assertion functions. This user would come up with something like:
    ```kotlin
    fun <T: Date> Expect<T>.isBetween(lowerBoundInclusive: T, upperBoundExclusive: T) =
        isGreaterOrEquals(lowerBoundInclusive).and.isLessThan(upperBoundExclusive)
    ```

2. **Long-term User**, a developer which uses Atrium but also invents new simple assertion functions. A user which uses Atrium already for a longer time. This user would come up with something like:
    ```kotlin
    fun Expect<Int>.isEven() = 
        createAndAddAssertion("is", RawString.create("an even number")) { it % 2 == 0 }
    ```
3. **Library author**, a developer which uses Atrium but also invents more complex assertion functions for own types. Could be a library author or someone which actually wants to understand Atrium fully to get most out of it. This user would come up with something like:
    ```kotlin
    fun <A, B> Expect<Either<A, B>>.isLeft(): Expect<A> = changeToLeft().getExpectOfFeature()
    fun <A, B> Expect<Either<A, B>>.isLeft(assertionCreator: Expect<A>.() -> Unit) =
        changeToLeft().addToInitial(assertionCreator)

    private fun <A, B> Expect<Either<A, B>>.changeToLeft(): ChangedSubjectPostStep<Either<A, B>, A> {
        return ExpectImpl.changeSubject.reportBuilder(this)
            .withDescriptionAndRepresentation("is a", RawString.create("Left"))
            .withCheck { it.isLeft() }
            .withTransformation { (it as Left).a }
            .build()
    }
    ```

# Requirements

### R1: Separation of infix and fluent API 
*Must/shall*: must   
*For whom*: all   
Reasons: 
- Mixing different styles lead to different code in the same codebase which we want to prevent in the first place (a user can depend on two APIs if desired). 
- the learning curve is higher as there are multiple ways of achieving the same
- especially newcomers are left in uncertainty which version they should use (fluent or infix) and if there are differences between the two versions
