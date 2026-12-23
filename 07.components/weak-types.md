# Weak Types

The Weak Types component provides a set of classes for working with weak 
references in PHP. It allows you to store objects without preventing them 
from being garbage collected, and react to their destruction.

> This component already included in the `boson-php/runtime`,
> so no separate installation is required when using the runtime.
{.note}


## Installation

Via [Composer](https://getcomposer.org/doc/01-basic-usage.md#installing-dependencies):

```bash
composer require boson-php/weak-types
```

**Requirements:**

* `PHP ^8.4`


## ObservableWeakSet

`ObservableWeakSet` allows you to store a set of objects and track their 
destruction. It's useful when you need to maintain a collection of objects 
and react when they are garbage collected.

```php
use Boson\Component\WeakType\ObservableWeakSet;

// Create a new observable weak set
$set = new ObservableWeakSet();

// Watch an object
$set->watch($object, function (object $ref): void {
    echo "Object has been destroyed, cleaning up resources...\n";
});

// Iterate over all entries
foreach ($set as $object) {
    // Process each object
}

// Get the number of entries
$count = count($set);
```

An object can be watched several times, all its callbacks are called on
destruction. The object can also be released manually, without waiting for
the garbage collector.

```php
// Check whether the object is watched
$isWatched = $set->has($object);

// Stop watching the object (its callbacks are called)
$set->detach($object);

// Stop watching all objects (their callbacks are called)
$set->clear();
```

## ObservableWeakMap

`ObservableWeakMap` allows you to store a set of objects with referenced
values and track their destruction. It's useful when you need to maintain a
mapping between objects and react when they are garbage collected.

```php
use Boson\Component\WeakType\ObservableWeakMap;

// Create a new observable weak map
$map = new ObservableWeakMap();

// Watch an object and its associated value
$map->watch($keyObject, $refObject, function (object $ref): void {
    echo "Object has been destroyed, cleaning up resources...\n";
});

// Find a value by key
$value = $map->find($keyObject);

// Iterate over all entries
foreach ($map as $keyObject => $refObject) {
    // Process each entry
}

// Get the number of entries
$count = count($map);
```

Watching the same key with another value releases the previous value. The
key can also be released manually, without waiting for the garbage collector.

```php
// Check whether the key is watched
$isWatched = $map->has($keyObject);

// Stop watching the key (the callbacks of its value are called)
$map->detach($keyObject);

// Stop watching all keys (the callbacks of their values are called)
$map->clear();
```

## WeakSet

`WeakSet` allows you to store a set of objects without preventing them from
being garbage collected. An object leaves the set when it is destroyed.

```php
use Boson\Component\WeakType\WeakSet;

// Create a new weak set
$set = new WeakSet();

// Add an object
$set->attach($object);

// Check whether the object is in the set
$isAttached = $set->has($object);

// Remove the object
$set->detach($object);

// Remove all objects
$set->clear();

// Iterate over all entries
foreach ($set as $object) {
    // Process each object
}

// Get the number of entries
$count = count($set);
```

## WeakClosure

A closure created from a method (or an anonymous function that uses `$this`)
keeps its object alive. `WeakClosure` creates a closure that refers to
the object weakly, so the object can be garbage collected.

```php
use Boson\Component\WeakType\WeakClosure;

$close = WeakClosure::create($window->close(...));

// Calls $window->close()
$close();

unset($window);

// Throws an ObjectReleasedException, since
// the window has already been destroyed
$close();
```

> Only the bound object (`$this`) is referenced weakly, the variables
> captured by the `use` statement are kept alive.
{.note}

> A closure with parameters or a result passed by reference
> cannot be converted to a weak one.
{.warning}