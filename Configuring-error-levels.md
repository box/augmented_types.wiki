Augmented Types enforces PHPDoc in 2 phases: the compilation phase and the execution phase. These phases happen at the same time of normal PHP compilation and execution: when a PHP file is pulled in during the course of execution, that file is compiled by PHP and its PHPDoc is compiled by Augmented Types, and when a function is executed, that functions compiled PHPDoc is enforced by Augmented Types.

## The compilation phase

During the compilation phase, the following things are enforced:
* Every function has syntactically valid PHPDoc
* Every PHPDoc annotation has a return annotation (except for constructors)
* Every function has a matching number of arguments and PHPDoc @param annotations (unless you are using a variadic parameter)

See the (type annotation requirements page)[wiki/Type-Annotation-Requirements] for a full listing of the compile-time PHPDoc requirements.

### Changing the compilation error level

By default, Augmented Types throws a fatal error when failing to compile a function's PHPDoc. We support changing the compile time error level via an ini directive `augmented_types.compilation_error_level`. The primary purpose of this is to enable users to quickly lint files for compilation errors. The following alias might come in handy for linting individual PHP files:

```bash
alias atlint='php -l -d augmented_types.enforce_by_default=1 -d augmented_types.compilation_error_level=E_WARNING'
```

Note that it is _strongly_ recommended to keep the default error level when using Augmented Types normally, as an ignored compilation error will make it so that no PHPDoc will be enforced on the corresponding function.

## The execution phase

The execution phase is simply when a PHP function is actually executed. At this point, Augmented Types enforces that all arguments and the return value match their corresponding PHPDoc types. By default, Augmented Types throws a fatal error on a type mismatch. We originally did this for two reasons:
* Developers would be compelled to fix type errors instead of ignoring them.
* To prevent behavior from being introduced that depended on the presence of Augmented Types. Since runtime type mismatches throw fatals (and not exceptions), we can be guaranteed that any codepath that does not fatal will behave exactly the same in an environment without Augmented Types (i.e. Box's production environment).

### Changing the execution error level

<Coming soon>
