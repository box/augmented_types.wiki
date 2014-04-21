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

## The runtime phase

The runtime phase simply refers to when a PHP function is actually executed. At this point, Augmented Types enforces that all arguments and the return value match their corresponding PHPDoc types. By default, Augmented Types throws a fatal error on a type mismatch. We originally did this for two reasons:
* Developers would be compelled to fix type errors instead of ignoring them.
* To prevent behavior from being introduced that depended on the presence of Augmented Types. Since runtime type mismatches throw fatals (i.e., not exceptions), we can be guaranteed that any codepath that does not fatal will behave exactly the same in an environment without Augmented Types (i.e. Box's production environment).

### Changing the runtime error level

We recognize that throwing fatals on runtime type exceptions isn't ideal for all use cases, so we provide an alternate way of handling errors via a user defined callback. A callback can be registered via the `augmented_types_register_type_error_callback` function:

```php
/**
 * Register a callback to be called on runtime type mismatches. This must be
 * a string pointing to a valid function or static method (i.e. "foo" or "Bar::foo").
 * Note that the callback will replace Augmented Types's default behavior of
 * throwing a fatal error on runtime type mismatches.
 *
 * @param string $cb_name - callback name
 * @return void
 */
function augmented_types_register_type_error_callback($cb_name) {}
```

As described above, registering a callback will supersede Augmented Type's default behavior of throwing fatal errors on runtime type mismatches. 

The callback must adhere to the following signature:
```php
/**
 * Accepts a runtime type error from Augmented Types
 *
 * @param mixed|null $offending_value - the value that didn't match the type signature
 * @param bool $is_void - set to true if $offending_value is actually 'void', i.e. a lack of a value
 * @param string $expected_type - the expected type of $offending_value contained in PHPDoc
 * @param string $function_name - name of the function where the type mismatch occurred
 * @param string $file_path - location of the function
 * @param int $line_number - line number of the function
 * @param int $arg_num - the 1-indexed argument number of the type mismatch, or -1 on return value mismatch.
 *                       for example, if the second argument didn't match the type in PHPDoc, this value would be 2. 
 * @return void
 */
function error_cb($offending_value, $is_void, $expected_type, $function_name, $file_path, $line_number, $arg_num) {
    // .....
}

// register the callback like so:
augmented_types_register_type_error_callback('error_cb');
```
