# BInt

BInt is an arbitrary precision integer value type. It stores a number in base 2^64 notation
as an array. Each element of the array is called a limb, which is of type UInt64, the whole
array is called limbs and has the type \[UInt64\]. A boolean sign variable determines if the
number is positive or negative. If sign == true, then the number is smaller than 0,
otherwise it is greater or equal to 0. It stores the 64 bit digits in little endian, that
is, the least significant digit is stored in the array index 0:​

``` swift
public struct BInt:​ SignedNumeric, // Implies Numeric, Equatable, ExpressibleByIntegerLiteral
	BinaryInteger, // Implies Hashable, CustomStringConvertible, Strideable, Comparable
	ExpressibleByFloatLiteral
```

``` 
limbs == [] :​= undefined, should throw an error
limbs == [0], sign == false :​= 0, defined as positive
limbs == [0], sign == true :​= undefined, should throw an error
limbs == [n] :​= n if sign == false, otherwise -n, given 0 <= n < 2^64

limbs == [l0, l1, l2, ..., ln] :​=
(l0 * 2^(0*64)) +
(11 * 2^(1*64)) +
(12 * 2^(2*64)) +
... +
(ln * 2^(n*64))
```

## Inheritance

`// Implies Hashable, CustomStringConvertible, Strideable, Comparable ExpressibleByFloatLiteral`, `// Implies Numeric, Equatable, ExpressibleByIntegerLiteral BinaryInteger`, `SignedNumeric`

## Nested Type Aliases

### `Magnitude`

``` swift
public typealias Magnitude = UInt64
```

### `Words`

``` swift
public typealias Words = [UInt]
```

## Initializers

### `init(_:​)`

Create an instance initialized to an integer value.

``` swift
public init(_ z:​ Int)
```

### `init(_:​)`

Create an instance initialized to an unsigned integer value.

``` swift
public init(_ n:​ UInt)
```

### `init?(_:​)`

Create an instance initialized to a string value.

``` swift
public init?(_ str:​ String)
```

### `init?(_:​radix:​)`

Create an instance initialized to a string with the value of mathematical numerical
system of the specified radix (base). So for example, to get the value of hexadecimal
string radix value must be set to 16.

``` swift
public init?(_ number:​ String, radix:​ Int)
```

### `init?(prefixedNumber:​)`

Create an instance initialized to a string with the value of mathematical numerical
system of the specified radix (base). You have to specify the base as a prefix, so for
example, "0b100101010101110" is a vaild input for a binary number. Currently,
hexadecimal (0x), octal (0o) and binary (0b) are supported.

``` swift
public init?(prefixedNumber number:​ String)
```

### `init(floatLiteral:​)`

``` swift
public init(floatLiteral value:​ Double)
```

### `init(integerLiteral:​)`

``` swift
public init(integerLiteral value:​ Int)
```

### `init?(exactly:​)`

``` swift
public init?<T>(exactly source:​ T) where T:​ BinaryInteger
```

### `init(_:​)`

Creates an integer from the given floating-point value, rounding toward zero.

``` swift
public init<T>(_ source:​ T) where T:​ BinaryFloatingPoint
```

### `init(_:​)`

Creates a new instance from the given integer.

``` swift
public init<T>(_ source:​ T) where T:​ BinaryInteger
```

### `init(clamping:​)`

Creates a new instance with the representable value that’s closest to the given integer.

``` swift
public init<T>(clamping source:​ T) where T:​ BinaryInteger
```

### `init?(exactly:​)`

Creates an integer from the given floating-point value, if it can be represented
exactly.

``` swift
public init?<T>(exactly source:​ T) where T:​ BinaryFloatingPoint
```

### `init(truncatingIfNeeded:​)`

Creates a new instance from the bit pattern of the given instance by sign-extending or
truncating to fit this type.

``` swift
public init<T>(truncatingIfNeeded source:​ T) where T:​ BinaryInteger
```

## Properties

### `magnitude`

``` swift
var magnitude:​ UInt64
```

### `words`

``` swift
var words:​ BInt.Words
```

### `size`

Returns the size of the BInt in bits.

``` swift
var size:​ Int
```

### `sizeDescription`

Returns a formated human readable string that says how much space (in bytes, kilobytes, megabytes, or gigabytes) the BInt occupies.

``` swift
var sizeDescription:​ String
```

### `description`

``` swift
var description:​ String
```

### `isSigned`

``` swift
var isSigned:​ Bool
```

### `bitWidth`

``` swift
var bitWidth:​ Int
```

### `trailingZeroBitCount`

The number of trailing zeros in this value’s binary representation.

``` swift
var trailingZeroBitCount:​ Int
```

## Methods

### `asString(radix:​)`

Returns the BInt's value in the given base (radix) as a string.

``` swift
public func asString(radix:​ Int) -> String
```

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```

### `signum()`

Returns -1 if this value is negative and 1 if it’s positive; otherwise, 0.

``` swift
public func signum() -> BInt
```

### `<<(lhs:​rhs:​)`

``` swift
public static func <<<T:​ BinaryInteger>(lhs:​ BInt, rhs:​ T) -> BInt
```

### `<<=(lhs:​rhs:​)`

``` swift
public static func <<=<T:​ BinaryInteger>(lhs:​ inout BInt, rhs:​ T)
```

### `>>(lhs:​rhs:​)`

``` swift
public static func >><T:​ BinaryInteger>(lhs:​ BInt, rhs:​ T) -> BInt
```

### `>>=(lhs:​rhs:​)`

``` swift
public static func >>=<T:​ BinaryInteger>(lhs:​ inout BInt, rhs:​ T)
```

### `&(lhs:​rhs:​)`

Returns the result of performing a bitwise AND operation on the two given values.

``` swift
public static func &(lhs:​ BInt, rhs:​ BInt) -> BInt
```

### `&=(lhs:​rhs:​)`

Stores the result of performing a bitwise AND operation on the two given values in the
left-hand-side variable.

``` swift
public static func &=(lhs:​ inout BInt, rhs:​ BInt)
```

### `|(lhs:​rhs:​)`

``` swift
public static func |(lhs:​ BInt, rhs:​ BInt) -> BInt
```

### `|=(lhs:​rhs:​)`

``` swift
public static func |=(lhs:​ inout BInt, rhs:​ BInt)
```

### `^(lhs:​rhs:​)`

``` swift
public static func ^(lhs:​ BInt, rhs:​ BInt) -> BInt
```

### `^=(lhs:​rhs:​)`

``` swift
public static func ^=(lhs:​ inout BInt, rhs:​ BInt)
```

### `~(x:​)`

``` swift
public prefix static func ~(x:​ BInt) -> BInt
```

### `+(x:​)`

``` swift
public prefix static func +(x:​ BInt) -> BInt
```

### `+=(lhs:​rhs:​)`

``` swift
public static func +=(lhs:​ inout BInt, rhs:​ BInt)
```

### `+(lhs:​rhs:​)`

``` swift
public static func +(lhs:​ BInt, rhs:​ BInt) -> BInt
```

### `negate()`

``` swift
public mutating func negate()
```

### `-(n:​)`

``` swift
public static prefix func -(n:​ BInt) -> BInt
```

### `-(lhs:​rhs:​)`

``` swift
public static func -(lhs:​ BInt, rhs:​ BInt) -> BInt
```

### `-=(lhs:​rhs:​)`

``` swift
public static func -=(lhs:​ inout BInt, rhs:​ BInt)
```

### `*(lhs:​rhs:​)`

``` swift
public static func *(lhs:​ BInt, rhs:​ BInt) -> BInt
```

### `*=(lhs:​rhs:​)`

``` swift
public static func *=(lhs:​ inout BInt, rhs:​ BInt)
```

### `quotientAndRemainder(dividingBy:​)`

Returns the quotient and remainder of this value divided by the given value.

``` swift
public func quotientAndRemainder(dividingBy rhs:​ BInt) -> (quotient:​ BInt, remainder:​ BInt)
```

### `/(lhs:​rhs:​)`

``` swift
public static func /(lhs:​ BInt, rhs:​ BInt) -> BInt
```

### `/=(lhs:​rhs:​)`

``` swift
public static func /=(lhs:​ inout BInt, rhs:​ BInt)
```

### `%(lhs:​rhs:​)`

``` swift
public static func %(lhs:​ BInt, rhs:​ BInt) -> BInt
```

### `%=(lhs:​rhs:​)`

``` swift
public static func %=(lhs:​ inout BInt, rhs:​ BInt)
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ BInt, rhs:​ BInt) -> Bool
```

### `<(lhs:​rhs:​)`

``` swift
public static func <(lhs:​ BInt, rhs:​ BInt) -> Bool
```

### `>(lhs:​rhs:​)`

``` swift
public static func >(lhs:​ BInt, rhs:​ BInt) -> Bool
```

### `<=(lhs:​rhs:​)`

``` swift
public static func <=(lhs:​ BInt, rhs:​ BInt) -> Bool
```

### `>=(lhs:​rhs:​)`

``` swift
public static func >=(lhs:​ BInt, rhs:​ BInt) -> Bool
```
