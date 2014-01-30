### How does Box uses Augmented Types?

Box uses Augmented Types in our development and continuous integration environments. Notably, Augmented Types is absent in our production environment. We view the extension primarily as a tool for developers, and thus we gain nothing from having it in our production environment.

### Why does Augmented Types only throw fatal errors on runtime type mismatches?

We wanted Augmented Types to be as strict as possible for two reasons: 
* Developers would be compelled to fix type errors instead of ignoring them.
* To prevent behavior from being introduced that depended on the presence of Augmented Types. Since runtime type mismatches throw fatals (and not exceptions), we can be guaranteed that any codepath that does _not_ fatal will behave exactly the same in an environment without Augmented Types (i.e. Box's production environment).

This being said, we _do_ support changing the error report level of compilation-time errors via an ini directive `augmented_types.compilation_error_level`. This allows us to quickly lint files for compilation errors. The following alias might come in handy:

    alias atlint='php -l -d augmented_types.enforce_by_default=1 -d augmented_types.compilation_error_level=E_WARNING'


### What platforms is Augmented Types supported on?

Augmented Types is currently supported on all flavors of Linux and modern versions of Mac OS X. We don't have any plans to support Windows, although we would be more than happy to accept any pull requests that add Windows support.

We have verified that Augmented Types works well with PHP 5.4 and 5.5. We have not tested it with any builds of PHP <= 5.3.

### Will Augmented Types slow down my code?

In short, yes. Unfortunately, its hard to pin down a number to the exact performance degradation that Augmented Types causes, because it all depends on the average amount of work performed by each function and the types that are enforced. For example, it is a single memory reference to check whether something is an integer or string, but enforcing that a value is an array of integers (denoted int[]) is non-trivial, because it requires you to iterate through the entire array. Likewise, if every function performs a small amount of computation, then there will be more function calls (and thus more time spent type-checking) relative to execution time. That being said, in various micro-benchmarks we have seen anywhere from a 2% to 50% performance degradation. It is easily possible to make micro-benchmarks with a smaller or larger impact (in which lies the danger of micro-benchmarks!). In our web application, we haven't been able to detect any performance hit, although Augmented Types is only enforced (via [whitelisting and blacklisting](/box/augmented_types/wiki/Whitelisting-and-Blacklisting)) in about 4% of our codebase (as of 1/30/14). If you are concerned about performance, we recommend deploying Augmented Types everywhere except production.