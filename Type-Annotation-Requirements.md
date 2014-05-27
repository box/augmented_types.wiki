This page describes how and when type annotations are enforced. Note that Augmented Types enforces rules in two phases. The first, the compilation phase, occurs simply when requiring the PHP file. The second, the runtime phase, is when code in the target file is actually being executed.

NOTE: Augmented types unfortunately only supports enforcement of PHPDoc type annotations on functions, notably _not_ class properties. Due to the internals of the Zend Engine, its very hard to intercept anything other than function calls at runtime to enforce type annotations.

### PHPDoc Must be Syntactically Valid
This step is enforced during the compilation phase of a PHP file. If any syntactic errors are detected in any doc comments in a php file, a fatal error is thrown with a message regarding the nature of the error. We have predicted several common error cases and the parser will emit a friendly error, but as any syntactic error will trigger the exception, you may get a more obscure error message.

See [the PHPDoc docs](http://www.phpdoc.org/docs/latest/index.html) for more information.

### All Declarations Must Specify a Type
Both `@param` and `@return` declarations must have a type definition. It must be the first expression following the @ declaration. Variable names must come after the type expression. 

```php
/**
 * @param int $id
 * @param string|void $username
 * @return int
 */
function lookup($id, $username = "") {
    $results = DB::search($id, $username);
    return count($results);
}
```

### All Functions Except For `__construct` Must Have A `@return` Declaration
It is required for all named functions and methods to specify their return type in PHPDoc, including functions which do not explicitly use the return keyword in their bodies. Functions that have no return statement should declare a void return type. The [type system page](/box/augmented_types/wiki/The-Type-System) describes the distinction between `NULL` and `void` in more detail. This check is enforced during the compilation phase.
The `__construct` method is exempt from this requirement for convenience reasons, although it is valid to mark a constructor as `@return void`. (prior to AT v0.3.0, constructors required return types).

### All Parameters To a Function Must Match Some `@param` Declaration
At runtime, when invoking a function, every parameter passed must correspond to the `@param` list somehow. For functions with arbitrarily long lists of parameters, use [variadic parameter syntax](https://wiki.php.net/rfc/variadics).

### All `@param` Declarations On A Function Must Be Satisfied
At runtime, when invoking a function, every `@param` declaration must be satisfied by one or more arguments to the function. This means you must declare all arguments you may not pass as being voidable.

### Optional Parameters Do Not Expect The Type Of The Default
If a function has a default parameter, you should not specify the type of the default value. For instance:

```php
/**
 * @param string|void $param
 * @return void
 */
function foo($param = 1) {  // Note default value of type int
    // ...
}
```

### The `@return` Declaration Must Be Satisfied
At runtime, the return value from the function must match the `@return` declaration. If no return statement appears in the function, the `@return` declaration must be defined as `@return void`. Due to a quirk in how PHP code is optimized by Zend, return types are only enforced if the result of a function is assigned to a variable or directly manipulated. Enforcement of return types is skipped if the result is never used or never assigned to a variable, even if that result is non-void. 

### `NULL` is Considered Its Own Type
In PHP, there are no notions of pointers. Objects are not "a Foo pointer to a block of memory containing a Foo", you only have "a reference to a Foo". For this reason, you cannot have a Foo pointer that points to `NULL`. In fact, PHP actually distinguishes between `NULL` and other primitive types in its own representation of variables. This makes it easy (and desirable) to enforce that all functions that expect to take `NULL` or return a NULL value should declare it as a separate type. This rule is enforced during the runtime phase.

```php
/**
 * @return Foo
 */
function get_me_a_foo_maybe() {
    return null; // Fatal error expected a Foo but got a null.
}
```

### `@return` Declarations May Not Mix void With Other Values
During the compilation phase, AT will prevent any `@return` declarations from mixing the `void` return type with other types. Unlike parameters to a function, it does not make sense to only sometimes return a value.

```php
/**
 * @return int|void
 */
function go() {} // Fatal error when requiring this file
```