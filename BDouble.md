# BDouble

``` swift
public struct BDouble:​ ExpressibleByIntegerLiteral, ExpressibleByFloatLiteral, CustomStringConvertible, SignedNumeric, Comparable, Hashable
```

## Inheritance

`Comparable`, `CustomStringConvertible`, `ExpressibleByFloatLiteral`, `ExpressibleByIntegerLiteral`, `Hashable`, `SignedNumeric`

## Nested Type Aliases

### `Magnitude`

``` swift
public typealias Magnitude = Double
```

## Initializers

### `init?(exactly:​)`

``` swift
public init?<T>(exactly source:​ T) where T:​ BinaryInteger
```

### `init(_:​)`

``` swift
public init(_ src:​ BInt)
```

### `init(sign:​numerator:​denominator:​)`

Inits a BDouble with two Limbs as numerator and denominator

``` swift
public init(sign:​ Bool, numerator:​ Limbs, denominator:​ Limbs)
```

Returns:​ A new BDouble

#### Parameters

  - numerator:​ The upper part of the fraction as Limbs
  - denominator:​ The lower part of the fraction as Limbs

### `init(_:​over:​)`

``` swift
public init(_ numerator:​ BInt, over denominator:​ BInt)
```

### `init(_:​over:​)`

``` swift
public init(_ numerator:​ Int, over denominator:​ Int)
```

### `init?(_:​over:​)`

``` swift
public init?(_ numerator:​ String, over denominator:​ String)
```

### `init?(_:​)`

``` swift
public init?(_ nStr:​ String)
```

### `init?(_:​radix:​)`

Create an instance initialized to a string with the value of mathematical numerical system of the specified radix (base).
So for example, to get the value of hexadecimal string radix value must be set to 16.

``` swift
public init?(_ nStr:​ String, radix:​ Int)
```

### `init(_:​)`

``` swift
public init(_ z:​ Int)
```

### `init(_:​)`

``` swift
public init(_ d:​ Double)
```

### `init(integerLiteral:​)`

``` swift
public init(integerLiteral value:​ Int)
```

### `init(floatLiteral:​)`

``` swift
public init(floatLiteral value:​ Double)
```

## Properties

### `magnitude`

``` swift
var magnitude:​ Double = 0.0
```

### `description`

``` swift
var description:​ String
```

  - returns the current value in a fraction format

### `fractionDescription`

``` swift
var fractionDescription:​ String
```

  - returns the current value in a fraction format

### `precision`

``` swift
var precision:​ Int
```

  - the global percision for all newly created values

### `precision`

``` swift
var precision:​ Int
```

  - the precision for the current value

### `decimalDescription`

``` swift
var decimalDescription:​ String
```

  - returns the current value in decimal format with the current precision

### `size`

``` swift
var size:​ Int
```

  - Returns the size of the BDouble in bits.

### `sizeDescription`

``` swift
var sizeDescription:​ String
```

  - Returns a formated human readable string that says how much space

  - (in bytes, kilobytes, megabytes, or gigabytes) the BDouble occupies

## Methods

### `decimalExpansion(precisionAfterDecimalPoint:​rounded:​)`

Returns the current value in decimal format (always with a decimal point).

``` swift
public func decimalExpansion(precisionAfterDecimalPoint precision:​ Int, rounded:​ Bool = true) -> String
```

#### Parameters

  - precision:​ the precision after the decimal point
  - rounded:​ whether or not the return value's last digit will be rounded up

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```

### `rawData()`

``` swift
public func rawData() -> (sign:​ Bool, numerator:​ [UInt64], denominator:​ [UInt64])
```

### `isPositive()`

``` swift
public func isPositive() -> Bool
```

#### Returns

`True` if positive, `False` otherwise

### `isNegative()`

``` swift
public func isNegative() -> Bool
```

#### Returns

`True` if negative, `False` otherwise

### `isZero()`

``` swift
public func isZero() -> Bool
```

#### Returns

`True` if 0, `False` otherwise

### `minimize()`

``` swift
public mutating func minimize()
```

### `rounded()`

``` swift
public func rounded() -> BInt
```

  - If the right side of the decimal is greater than 0.5 then it will round up (ceil),

  - otherwise round down (floor) to the nearest BInt

### `nthroot(_:​)`

``` swift
public func nthroot(_ root:​ Int) -> BDouble
```

  - The power of 1/root

  - 
> 

### `squareRoot()`

``` swift
public func squareRoot() -> BDouble
```

  - The square root

  - 
> 

### `+(lhs:​rhs:​)`

``` swift
public static func +(lhs:​ BDouble, rhs:​ BDouble) -> BDouble
```

### `+(lhs:​rhs:​)`

``` swift
public static func +(lhs:​ BDouble, rhs:​ Double) -> BDouble
```

### `+(lhs:​rhs:​)`

``` swift
public static func +(lhs:​ Double, rhs:​ BDouble) -> BDouble
```

### `+(lhs:​rhs:​)`

``` swift
public static func +(lhs:​ BDouble, rhs:​ BInt) -> BDouble
```

### `+(lhs:​rhs:​)`

``` swift
public static func +(lhs:​ BInt, rhs:​ BDouble) -> BDouble
```

### `+=(lhs:​rhs:​)`

``` swift
public static func +=(lhs:​ inout BDouble, rhs:​ BDouble)
```

### `+=(lhs:​rhs:​)`

``` swift
public static func +=(lhs:​ inout BDouble, rhs:​ Double)
```

### `negate()`

``` swift
public mutating func negate()
```

  - makes the current value negative

### `-(n:​)`

``` swift
public static prefix func -(n:​ BDouble) -> BDouble
```

### `-(lhs:​rhs:​)`

``` swift
public static func -(lhs:​ BDouble, rhs:​ BDouble) -> BDouble
```

### `-(lhs:​rhs:​)`

``` swift
public static func -(lhs:​ BDouble, rhs:​ Double) -> BDouble
```

### `-(lhs:​rhs:​)`

``` swift
public static func -(lhs:​ Double, rhs:​ BDouble) -> BDouble
```

### `-(lhs:​rhs:​)`

``` swift
public static func -(lhs:​ BDouble, rhs:​ BInt) -> BDouble
```

### `-=(lhs:​rhs:​)`

``` swift
public static func -=(lhs:​ inout BDouble, rhs:​ BDouble)
```

### `-=(lhs:​rhs:​)`

``` swift
public static func -=(lhs:​ inout BDouble, rhs:​ Double)
```

### `*(lhs:​rhs:​)`

``` swift
public static func *(lhs:​ BDouble, rhs:​ BDouble) -> BDouble
```

### `*(lhs:​rhs:​)`

``` swift
public static func *(lhs:​ BDouble, rhs:​ Double) -> BDouble
```

### `*(lhs:​rhs:​)`

``` swift
public static func *(lhs:​ Double, rhs:​ BDouble) -> BDouble
```

### `*(lhs:​rhs:​)`

``` swift
public static func *(lhs:​ BDouble, rhs:​ BInt) -> BDouble
```

### `*(lhs:​rhs:​)`

``` swift
public static func *(lhs:​ BInt, rhs:​ BDouble) -> BDouble
```

### `*=(lhs:​rhs:​)`

``` swift
public static func *=(lhs:​ inout BDouble, rhs:​ BDouble)
```

### `*=(lhs:​rhs:​)`

``` swift
public static func *=(lhs:​ inout BDouble, rhs:​ Double)
```

### `**(_:​_:​)`

``` swift
public static func **(_ base:​ BDouble, _ exponent:​ Int) -> BDouble
```

### `**(_:​_:​)`

``` swift
public static func **(_ base:​ BDouble, _ exponent:​ BInt) -> BDouble
```

### `**(_:​_:​)`

``` swift
public static func **(_ base:​ BDouble, _ exponent:​ BDouble) -> BDouble
```

  -   - reference:​ http:​//rosettacode.org/wiki/Nth\_root

### `/(lhs:​rhs:​)`

``` swift
public static func /(lhs:​ BDouble, rhs:​ BDouble) -> BDouble
```

### `/(lhs:​rhs:​)`

``` swift
public static func /(lhs:​ BDouble, rhs:​ Double) -> BDouble
```

### `/(lhs:​rhs:​)`

``` swift
public static func /(lhs:​ BDouble, rhs:​ BInt) -> BDouble
```

### `/(lhs:​rhs:​)`

``` swift
public static func /(lhs:​ Double, rhs:​ BDouble) -> BDouble
```

### `nearlyEqual(_:​_:​epsilon:​)`

``` swift
public static func nearlyEqual(_ lhs:​ BDouble, _ rhs:​ BDouble, epsilon:​ Double = 0.00001) -> Bool
```

  - An == comparison with an epsilon (fixed then a calculated "ULPs")

  - Reference:​ http:​//floating-point-gui.de/errors/comparison/

  - Reference:​ https:​//bitbashing.io/comparing-floats.html

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ BDouble, rhs:​ BDouble) -> Bool
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ BDouble, rhs:​ Double) -> Bool
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Double, rhs:​ BDouble) -> Bool
```

### `!=(lhs:​rhs:​)`

``` swift
public static func !=(lhs:​ BDouble, rhs:​ BDouble) -> Bool
```

### `!=(lhs:​rhs:​)`

``` swift
public static func !=(lhs:​ BDouble, rhs:​ Double) -> Bool
```

### `!=(lhs:​rhs:​)`

``` swift
public static func !=(lhs:​ Double, rhs:​ BDouble) -> Bool
```

### `<(lhs:​rhs:​)`

``` swift
public static func <(lhs:​ BDouble, rhs:​ BDouble) -> Bool
```

### `<(lhs:​rhs:​)`

``` swift
public static func <(lhs:​ BDouble, rhs:​ Double) -> Bool
```

### `<(lhs:​rhs:​)`

``` swift
public static func <(lhs:​ Double, rhs:​ BDouble) -> Bool
```

### `>(lhs:​rhs:​)`

``` swift
public static func >(lhs:​ BDouble, rhs:​ BDouble) -> Bool
```

### `>(lhs:​rhs:​)`

``` swift
public static func >(lhs:​ BDouble, rhs:​ Double) -> Bool
```

### `>(lhs:​rhs:​)`

``` swift
public static func >(lhs:​ Double, rhs:​ BDouble) -> Bool
```

### `<=(lhs:​rhs:​)`

``` swift
public static func <=(lhs:​ BDouble, rhs:​ BDouble) -> Bool
```

### `<=(lhs:​rhs:​)`

``` swift
public static func <=(lhs:​ BDouble, rhs:​ Double) -> Bool
```

### `<=(lhs:​rhs:​)`

``` swift
public static func <=(lhs:​ Double, rhs:​ BDouble) -> Bool
```

### `>=(lhs:​rhs:​)`

``` swift
public static func >=(lhs:​ BDouble, rhs:​ BDouble) -> Bool
```

### `>=(lhs:​rhs:​)`

``` swift
public static func >=(lhs:​ BDouble, rhs:​ Double) -> Bool
```

### `>=(lhs:​rhs:​)`

``` swift
public static func >=(lhs:​ Double, rhs:​ BDouble) -> Bool
```
