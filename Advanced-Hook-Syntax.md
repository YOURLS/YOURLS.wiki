This guide is for coders who have already gone through the basics of the [[Plugins]] API. It lists all the possible ways to hook your custom functions into actions and events.

**Note**: although only filters are covered here, everything applies for actions as well.

**Note**: for brevity and clarity, generic and stupid names are given to functions and variables (eg `'my_function()'`). **Don't do this** and make sure you read the [[Coding Standards]].

## `yourls_add_filter( 'some_filter', 'funcname' );`

This is the default way, using two strings. Example:
```php
function say_hello( $name ) {
    return yourls_apply_filter( 'hello', "hello $name" );
}

// Unfiltered result
var_dump( say_hello( "ozh" ) );
// string 'hello ozh' (length=9)

// Custom filter function
function add_exclamations( $input ) {
    return $input . '!!!';
}

// Now filtered result
var_dump( say_hello( "ozh" ) );
// string 'hello ozh!!!' (length=12)
```

## `yourls_add_filter( 'some_filter', create_function( ... ) );`

You don't necessarily have to define your custom function, and can use an anonymous function inline with PHP function [`create_function()`](https://php.net/create_function)

The following example will return `false` to any hooked filters:
```php
yourls_add_filter( 'some_filter', create_function( '', 'return false;' ) );
```

While very possible and a completely valid PHP syntax, we don't encourage this: this is not very readable, hard to debug when the anonymous function is not trivial, inefficient performance and memory wise.

## `yourls_add_filter( 'some_filter', function() { } );`

A more elegant and readable way to use anonymous functions if you're on PHP 5.3+ is to use [closures](https://php.net/manual/en/functions.anonymous.php).

Full example:
```php
function say_hello( $name ) {
    return yourls_apply_filter( 'hello', "hello $name" );
}

// Unfiltered result
var_dump( say_hello( "ozh" ) );
// string 'hello ozh' (length=9)

yourls_add_filter( 'hello', function( $in ) { return "well $in and have a good day"; } );

// Now filtered result
var_dump( say_hello( "ozh" ) );
// string 'well hello ozh and have a good day' (length=34)
```

## `yourls_add_filter( 'some_filter', array('my_class', 'some_function) );`

## `yourls_add_filter( 'some_filter', 'my_class::some_function' );`

## `yourls_add_filter( 'some_filter', array($this, 'some_function) );`

