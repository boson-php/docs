# OS Info

The OS Info component provides a robust and flexible way to detect and work with
operating system information in your applications. It offers a comprehensive 
set of features for identifying operating systems and their families.

> This component already included in the `boson-php/runtime`,
> so no separate installation is required when using the runtime.
{.note}


## Installation

Via [Composer](https://getcomposer.org/doc/01-basic-usage.md#installing-dependencies):

```bash
composer require boson-php/os-info
```

**Requirements:**

* `PHP ^8.4`
* `ext-ffi` (optional, provides more detailed and accurate information about the OS)


## Basic Detection

The `OperatingSystem` contains a number of properties that provide
information about the operating system.

- `$os->name` – Name of the operating system.
- `$os->version` – Version of the operating system. May contain `null` if
  the information is not available.
- `$os->codename` – Codename of the operating system. May contain `null` if 
   the information is not available.
- `$os->edition` – Edition of the operating system. May contain `null` if
  the information is not available.
- `$os->family` – Family this operating system belongs to.
  > More detailed information about the family is [described below](../07.components/os-info.md#os-families).


```php
use Boson\Component\OsInfo\OperatingSystem;

// Get current operating system information
$os = OperatingSystem::createFromGlobals();

// Access basic information
echo 'Family: ' . $os->family . "\n";
echo 'Name: ' . $os->name . "\n";
echo 'Version: ' . ($os->version ?? '~') . "\n";
echo 'Codename: ' . ($os->codename ?? '~') . "\n";
echo 'Edition: ' . ($os->edition ?? '~') . "\n";
```

This code will output something like the following information

**Windows (with FFI)**

```
Family: Windows
Name: Windows 11
Version: 10.0.26100
Codename: 24H2
Edition: Professional
```

**Windows (without FFI)**

```
Family: Windows
Name: Windows 11
Version: 10.0.26100
Codename: ~
Edition: ~
```

**Linux**

```
Family: Linux
Name: Ubuntu
Version: 24.04
Codename: Noble Numbat
Edition: ~
```

**macOS**

```
Family: Darwin
Name: macOS
Version: 15.4
Codename: Sequoia
Edition: ~
```

> Please note that the information in macOS may not be accurate due 
> to virtualization and testing issues.
{.warning}


## OS Families

You can get the OS family information from the OS information 
object (`$os->family`). However, if you do not need all the OS information, 
it is enough to get the family separately using the `Family::createFromGlobals()`
method.

```php
use Boson\Component\OsInfo\Family;

// Get current OS family
$family = Family::createFromGlobals();

// Strict compliance
if ($family === Family::BSD) {
    // Only BSD OS
}
```

Currently, `Family` may contain the following OS families:

- `Family::Windows` – A Windows and Windows-based OS
- `Family::Linux` – Any Linux OS and its derivatives
- `Family::Unix` – Any non-Linux and non-BSD
- `Family::BSD` – Any BSD OS and its derivatives
- `Family::Solaris` – Any Solaris OS and its derivatives
- `Family::Darwin` – Any macOS and its derivatives

Since the `Family` class implements behavior similar to
[PHP enums](https://www.php.net/manual/ru/language.types.enumerations.php),
you also have access to the `from()`, `tryFrom()` and `cases()` methods.

> Due to many technical limitations of the PHP (for example,
> [unable to use properties](https://externals.io/message/126332),
> [unable to define the `__toString()` method](https://externals.io/message/124991),
> unable to override `from()` & `tryFrom()` methods, etc.),
> this class cannot be implemented using the classic PHP enum.
{.warning}


```php
use Boson\Component\OsInfo\Family;

echo Family::from('Windows');
// Windows

echo Family::from('windows');
// Uncaught ValueError: "windows" is not a valid backing value for
// enum-like Boson\Component\OsInfo\Family

var_dump(Family::tryFrom('windows'));
// NULL
```

> Please note that the `from()` and `tryFrom()` methods are **case-sensitive**
> and accept only the exact name of the family (the `name` property). To get a
> family by a name in any case, use the `of()` method.
{.note}

```php
use Boson\Component\OsInfo\Family;

foreach (Family::cases() as $family) {
    echo $family . "\n";
}

//
// Expected Output:
//
//   Windows
//   Unix
//   Linux
//   BSD
//   Solaris
//   Darwin
//
```

An unknown family is an error for the `from()` method. If this is not what you
need, use the `of()` method, which returns a family with the given name. To check
that the name belongs to one of the families listed above, use the
`isBuiltin()` method. Both methods are case-insensitive.

```php
echo Family::of('linux');
// Linux

echo Family::of('Haiku');
// Haiku

var_dump(Family::isBuiltin('Haiku'));
// bool(false)
```

### OS Family Name

You can use the `name` property to get the OS family name.

```php
echo Family::createFromGlobals()
    ->name;
    
//
// Expected Output:
//
//   Linux
//
```

The `Family` object also contains a `__toString()` method, so it can be passed
as any `Stringable` value or can be converted to a `string`.

```php
echo Family::createFromGlobals();

//
// Expected Output:
//
//   Linux
//
```


### OS Family Children

Some OS families are derivatives. For example, macOS (Darwin) is a derivative 
of BSD, which in turn is a derivative of Unix.

```mermaid
flowchart LR
    Windows
    Unix
    Linux --> Unix
    BSD --> Unix
    Solaris --> Unix
    Darwin --> BSD
```

To get the parent, you should call the `parent` property. However, to check 
for inclusion any OS family in another one, you need to use the `is` method.

```php
// Compatibility check
if ($family->is(Family::BSD)) {
    // BSD and BSD-like, for example:
    //  - BSD
    //  - Darwin (macOS)
    //  - etc
}
```
