# Standards For Writing Safety-Critical Software

**Revision 2, 3 December 2026**

This document was inscribed to define a set of rules individuals can follow when writing software for safety-critical devices. Software may be designed for embedded systems with limited resources or general purpose computers with an OS, however, it shall always follow the design rules listed in this document.

The rules are created under Murphy's Law that “Anything that can fail will fail.” The universe, users, and computers are all weird, un-predictable systems. It is almost never safe to assume “This motor will be at this position, every single time.” While we can never ensure complete success, we can ensure a percentage of success optimal enough for the safe day-to-day operation of electronics.

*Rules are in the format `SR-X`, where `SR` is short for "Software Rule" and `X` is the rule number.*

## SR-01: Set hard-coded limitations and always compare against them.

Objects with defined limitations should always have maximum and/or minimum values to compare from. For example, if function A must always be in the range 0 through 100, global constants for function A’s range must be defined. By "compared against", we mean these limitations should be compared against, say, user input, or a value returned from another function.

Always confirming arbitrary values remain in these constraints allows for safer, more reliable software. Following this rule can establish trust between hardware and software; preventing programmers from the hardware issues induced by incorrect software values.

## SR-02: User input should always be treated as if it were invalid.

On any user-interface (UI) where a user is allowed to set values or change state, these values should always be treated dangerously–even if the UI doesn’t allow invalid input.

A UI introduces a whole set of uncontrollable variables, both user and developer facing. For example, a developer may forget to constrain some form of number input and the user is then allowed to set negative values.

## SR-03: A software failure should always have a safe state to return to.

Software crashes are inevitable, but if the hardware and software can do so, always return to a predefined safe state. 

If this means disabling certain hardware components and displaying the error, this method can assist in the prevention of total system failures. As a general "rule of thumb", it is better for the software to remain in a safe state, rather than crashing completely with disregard for risk.

## SR-04: No magic numbers.

Numbers like `3425` or `109.89` cannot be understood as common ratios. A global constant or named variable with the number defined how it was obtained better explains occurrences of it throughout software.

## SR-05: Any infinite loop or continuously-running task should always state its health to a higher-level watcher.

No indefinitely running loop or task shall be allowed to run infinitely unless it states its health every iteration. 

Many implementations can demonstrate this behavior, but in general, the loop or task can simply return true or false if it is in a healthy condition. It is preferred, however, that the programmer implements some way for the loop or task to state why it may be in an unhealthy condition. Examples include the “Result” in the Rust programming language.

If the loop or task is the main process itself, it is considered acceptable if this loop doesn't report to a higher-level watcher. The main process should always be in a healthy state, determining if the other loops and tasks spawned from it are unhealthy.
