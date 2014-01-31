Augmented Types requires that both parameters and return values are annotated with types. Most of the types are obvious but some require a bit of insight into how PHP treats types to fully grasp.

## **Basic types**
You can annotate a method as accepting or returning all the standard PHP types and classes available to you. This is as straightforward as saying @param array or @return FooClass. Here is a full list of basic types:

**string / varchar**: These both map to the string type.

**int / integer** : These both map to the integer type

**float / double / real**: These all map to the float type in PHP, as there is no distinction between these three in the language. For the sake of consistency, we prefer the float keyword over the others. 

**bool / boolean**: These map to booleans.

**uint / unsigned_integer**: These are integers that must be >= 0

**numeric**: These are values that can be represented as numbers. Note that this allows for both integers and floats, as well as strings that can be converted to numbers. 

**callable**: Anything that can be invoked as a function, including closures, names of global functions or callable tuples.

**array**: Represents an array of any values, including null values.

**null**: The value null.

**void**: A special type denoting when no value is present. This is discussed further below.

**object**: Denotes any parameter that is an object.

**resource**: A PHP resource.

**ClassNames**: You may use any class name as a type for @param or @return. Note that all classnames that don't begin with a backslash are judged to be relative to the current namespace. NOTE: all classes imported to the current namespace via the **use** keyword must _always_ be referred to by their fully-qualified class name. This is due to an unfortunate detail in how compilation works in the Zend Engine, and we are currently working to find a workaround.

**mixed**: This matches any value that is not null.

## Composite types 
It's often the case that you need to compose several types together to accurately document a method's behavior. For example, a function may accept either a Foo or a Bar. This can be achieved with the | syntax.

```php
    /**
     * @param Foo|Bar $obj
     * @return string an informative message
     */
    public function get_message($obj)
    {
        return get_class($obj) . "_" . $obj->foobar();
    }
```
 
Note: In PHP, null is its own distinct type. As a result, any parameter or return value that can be null must be declared explicitly using the | syntax, ie @return integer|null

## Array types
Although we have the 'array' type, often we'd like to be more specific about what the value is an array of. You can use the [] syntax to achieve this.

    /**
     * @param float[] $values The things we'll sum together
     * @return float The sum of all values.
     */
    public function sum(array $values)
    {
    	return array_sum($values);
    }

## Variadic Functions
Sometimes we'd like a function to accept an arbitrary number of arguments that are handled uniformly by the function. For example, the sprintf() function accepts an arbitrary number of arguments that are swapped in for a string's placeholders:

    <?php
    
    printf("I made %d dollars today", 40);
    sprintf("My cats are named %s, %s and %s", "Superman", "Carrie", "Mr. Sassybaskets");
    
    //In order to represent variadic function parameters, we place an asterisk on the last @param declaration on the function:
    /**
     * @param string $message the template string to format
     * @param *mixed values to swap in the template string
     * @return string the result of the formatting operation
     */
    function sprintf($str) {
    	$args = func_get_args();
    	for($i = 1; $i < count($args); $i++) {
    		// format the string ...
    	}
    }

Note that only the last @param may have a variadic modifier.

## Composing types together

Types are fully composable - you can add together all of the type primitives along with composite types and array-of types to your heart's content. Augmented Types supports grouping types with parentheses. The order of operator associativity is as follows: 
* Parentheses
* The composite operator: `|`
* The array-of operator: `[]`

The variadic operator is somewhat in a class of its own as a purely top-level, non-composable construct. Since it denotes that the following type will be repeated an arbitrary number of times, it is only allowed to be placed at the beginning of a type and takes precedence over everything else.

Take these examples:
* `(int|string[])[]` - an array that contains either integers or arrays of strings
* `int|string[][]` - either an integer or an array of string arrays
* `*string|(Foo|int)[]` - the following argument type is repeated an arbitrary number of times: a string or an array containing either integers or Foo objects

## Examples: PHPDoc on common built-in functions

    <?php
    // These are built-in functions in PHP. We're going to pretend we wrote PHPDoc for them.
    
    /**
     * reset — Set the internal pointer of an array to its first element
     * @param array $array The input array
     * @return mixed The first element of the array or FALSE if the array is empty
     */
    function reset(&$array) {}
    
    
    // Here are some examples of functions with default values. In this case, we use '|void' to say "it's okay not to pass this argument"
    
    /**
     * nl2br — Inserts HTML line breaks before all newlines in a string
     * @param string $string The input string.
     * @param boolean|void $is_xhtml Whether to use XHTML compatible line breaks or not.
     * @return string The altered string
     */
    function nl2br($string, $is_xhtml = true) {}
    
    /**
     * @param string $haystack The string to search
     * @param string|int $needle If needle is not a string, it is converted to an integer and applied as the ordinal value of a character.
     * @param int|void $offset If specified, search will start this number of characters counted from the beginning of the string.
     * @return int|boolean Returns the position of where the needle exists relative to the beginning of the haystack string (independent of offset). Also note that string positions start at 0, and not 1. Returns FALSE if the needle was not found.
     */
    function strpos($haystack, $needle, $offset=0) {}
    
    
    // Here's a function that doesn't return anything. Note this isn't the same as returning null. It also has varargs at the end.
    
    /**
     * register_shutdown_function — Register a function for execution on shutdown
     * @param callable $callback The shutdown callback to register.
     * @param *mixed $parameter Zero or more parameters to pass to the function.
     * @return void
     */
    function register_shutdown_function($callback) {}

## NULL vs void
NULL and void are two separate concepts that PHP conflates into one. Here we will present some examples of both and how they apply to our PHPDoc.

    /**
     * @return null
     */
    public function this_is_a_function_that_returns_null()
    {
    	return null;
    }
    
    /**
     * @return void
     */
    public function this_is_a_function_that_returns_void()
    {
    	// nothing!
    }

In this example, callers of the first function expect that the value null will be returned from the function. Presumably, callers of this function will use this result in some fashion. However, in the case when a function returns void, there is no expectation of it returning a value at all! It's semantically invalid to say that you should assign a value back from a function without a return statement. Void takes the place of any type when we don't expect that anything will be returned at all. 

Void comes up in the context of parameters as well. In PHP, functions often have non-null default values for parameters. Consider this example:

    /**
     * @param string the string to change case of
     * @param string|void the direction to change case of ('UPPER', 'LOWER')
     * @return string
     */
    public function change_case($string, $direction = 'UPPER')
    {
    	// ...
    }
We had to specify void as a parameter type. Why? Consider what would happen if we changed the second param to @param string|null. You're telling callers that it's acceptable to pass null, when it's not. You only want callers to pass a string ('UPPER' or 'LOWER') or not pass anything at all so we can take on the default value. We use void to say that you can elect to pass a string or skip the parameter entirely.
