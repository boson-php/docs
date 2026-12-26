# CPU Info

The CPU info component provides information about the underlying CPU, 
including architecture, number of cores, and other information.

> This component already included in the `boson-php/runtime`, 
> so no separate installation is required when using the runtime.
{.note}


## Installation

Via [Composer](https://getcomposer.org/doc/01-basic-usage.md#installing-dependencies):

```bash
composer require boson-php/cpu-info
```

**Requirements:**

* `PHP ^8.4`
* `ext-ffi`

## Basic Information

```php
use Boson\Component\CpuInfo\CentralProcessor;

// Get current CPU information
$cpu = CentralProcessor::createFromGlobals();

// Access basic information
echo 'Architecture: ' . $cpu->arch . "\n";
echo 'Name: ' . $cpu->name . "\n";
echo 'Vendor: ' . $cpu->vendor . "\n";
echo 'Physical Cores: ' . $cpu->cores . "\n";
echo 'Logical Cores: ' . $cpu->threads . "\n";
echo 'Instruction Sets: ' . implode(', ', $cpu->instructionSets);
```

This code will output something like the following information:

**Windows / x86_64**

```
Architecture: amd64
Name: Intel(R) Core(TM) i7-10700KF CPU @ 3.80GHz
Vendor: GenuineIntel
Physical Cores: 8
Logical Cores: 16
Instruction Sets: mmx, sse, sse2, sse3, ssse3, sse4.1, sse4.2, fma3, avx, avx2, aes, em64t, popcnt, f16c
```

**Linux / x86_64**

```
Architecture: amd64
Name: Intel(R) Core(TM) i7-10700KF CPU @ 3.80GHz
Vendor: GenuineIntel
Physical Cores: 2
Logical Cores: 4
Instruction Sets: mmx, sse, sse2, sse3, ssse3, sse4.1, sse4.2
```

> This is an example output from VirtualBox, so the number of cores is 
> different. Also, VirtualBox does not support AVX instruction set, so 
> these instructions are not in the list.
{.note}

## CPU Architecture

You can get the CPU architecture information from the CPU information 
object (`$cpu->arch`). However, if you do not need all the CPU information, 
it is enough to get the architecture separately using the 
`Architecture::createFromGlobals()` method.

```php
use Boson\Component\CpuInfo\Architecture;

// Get current CPU architecture
$arch = Architecture::createFromGlobals();

// Check for specific architecture
if ($arch === Architecture::Amd64) {
    // Only amd64 (x86_64) specific code
}

// Check for compatible architectures
if ($arch->is(Architecture::x86)) {
    // x86 and x86-like, for example:
    //  - x86
    //  - amd64 (x86_64)
}
```

The component supports the following architectures:
- `Architecture::x86`
- `Architecture::Amd64`
- `Architecture::Arm`
- `Architecture::Arm64`
- `Architecture::Itanium`
- `Architecture::RiscV32` 
- `Architecture::RiscV64`
- `Architecture::Mips`
- `Architecture::Mips64`
- `Architecture::PowerPc`
- `Architecture::PowerPc64`
- `Architecture::Sparc`
- `Architecture::Sparc64`

### Architecture By Name

The same architecture may have several names, for example `amd64`, `AMD64` and
`x86_64`. Use the `Architecture::of()` method to get an architecture by any of
them.

```php
use Boson\Component\CpuInfo\Architecture;

echo Architecture::of('x86_64');
// amd64

echo Architecture::of('arm64');
// aarch64
```

An unknown name is not an error, the result is an architecture with this name.
Use the `Architecture::isBuiltin()` method to check that the name belongs to
one of the architectures listed above.

```php
echo Architecture::of('s390x');
// s390x

var_dump(Architecture::isBuiltin('x86_64'));
// bool(true)

var_dump(Architecture::isBuiltin('s390x'));
// bool(false)
```

The `from()`, `tryFrom()` and `cases()` methods are also available and behave
like the methods of
[PHP enums](https://www.php.net/manual/en/language.types.enumerations.php).

```php
echo Architecture::from('amd64');
// amd64

echo Architecture::from('x86_64');
// Uncaught ValueError: "x86_64" is not a valid backing value for
// enum-like Boson\Component\CpuInfo\Architecture

var_dump(Architecture::tryFrom('x86_64'));
// NULL
```

> Please note that the `from()` and `tryFrom()` methods are **case-sensitive**
> and accept only the main name of the architecture (the `name` property). To
> get an architecture by the result of the `php_uname('m')`, use the `of()`
> method.
{.note}

## Instruction Sets

The component provides information about supported CPU instruction sets. 
You can check if a specific instruction set is supported:

```php
use Boson\Component\CpuInfo\CentralProcessor;
use Boson\Component\CpuInfo\InstructionSet;

$cpu = CentralProcessor::createFromGlobals();

// Check if specific instruction set is supported
if ($cpu->isSupports(InstructionSet::AVX2)) {
    // AVX2 specific code
}
```

**x86 / AMD64 (x86_64)**

- `InstructionSet::MMX` – MultiMedia eXtensions
- `InstructionSet::SSE` – Streaming SIMD Extensions
- `InstructionSet::SSE2` – Streaming SIMD Extensions 2
- `InstructionSet::SSE3` – Streaming SIMD Extensions 3
- `InstructionSet::SSSE3` – Supplemental Streaming SIMD Extensions 3
- `InstructionSet::SSE4_1` – Streaming SIMD Extensions 4.1
- `InstructionSet::SSE4_2` – Streaming SIMD Extensions 4.2
- `InstructionSet::FMA3` – Fused Multiply-Add 3
- `InstructionSet::AVX` – Advanced Vector Extensions
- `InstructionSet::AVX2` – Advanced Vector Extensions 2
- `InstructionSet::AVX512F` – Advanced Vector Extensions 512
- `InstructionSet::AES` – Advanced Encryption Standard
- `InstructionSet::EM64T` – Intel® Extended Memory 64 Technology
- `InstructionSet::POPCNT` – Population Count
- `InstructionSet::F16C` – 16-bit Floating-Point Conversion

**ARM / ARM64 (aarch64)**

- `InstructionSet::NEON` – Advanced SIMD
- `InstructionSet::SVE` – Scalable Vector Extension
- `InstructionSet::SVE2` – Scalable Vector Extension 2
- `InstructionSet::AES` – Advanced Encryption Standard
- `InstructionSet::CRC32` – CRC32 Checksum

> [macOS] Please note that the instruction set information in macOS may not be
> accurate due to virtualization and testing issues.
{.warning}

### Instruction Set By Name

The `of()`, `isBuiltin()`, `from()`, `tryFrom()` and `cases()` methods work in
the same way as the [methods of the architecture](../07.components/cpu-info.md#architecture-by-name).

```php
use Boson\Component\CpuInfo\InstructionSet;

echo InstructionSet::of('SSE4_1');
// sse4.1

echo InstructionSet::from('sse4.1');
// sse4.1

var_dump(InstructionSet::tryFrom('sse4_1'));
// NULL
```
