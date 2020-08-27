# Types

  - [BInt](./BInt):​
    BInt is an arbitrary precision integer value type. It stores a number in base 2^64 notation
    as an array. Each element of the array is called a limb, which is of type UInt64, the whole
    array is called limbs and has the type \[UInt64\]. A boolean sign variable determines if the
    number is positive or negative. If sign == true, then the number is smaller than 0,
    otherwise it is greater or equal to 0. It stores the 64 bit digits in little endian, that
    is, the least significant digit is stored in the array index 0:​
  - [BDouble](./BDouble)

# Global Typealiases

  - [Limbs](./Limbs)
  - [Limb](./Limb)
  - [Digits](./Digits)
  - [Digit](./Digit)

# Global Functions

  - [abs(\_:​)](./abs\(_:​\))
  - [floor(\_:​)](./floor\(_:​\))
  - [ceil(\_:​)](./ceil\(_:​\))
  - [pow(\_:​\_:​)](./pow\(_:​_:​\))
  - [pow(\_:​\_:​)](./pow\(_:​_:​\))
  - [pow(\_:​\_:​)](./pow\(_:​_:​\))
  - [min(\_:​\_:​)](./min\(_:​_:​\))
  - [max(\_:​\_:​)](./max\(_:​_:​\))
