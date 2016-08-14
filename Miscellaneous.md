## Bit Vectors

- int >> 5 - find the word (>> 5 is division by 32, 2<sup>5</sup>=32)
- int & 32 - find the bit within a word (int mod 32, `int & 011111b` or `int & 0x1F`)
- Setting a bit
  - `x | 1 << pos`
  - `array[i >> 32] |= 1 << (i & 0x1F)`
- clearing a bit: 
  - `x & ~(1 << pos)`
  - `array[i>>32] &= ~(1 << (i & 0x1F))`
- flipping a bit:
  - `x ^ (1 << pos)`
  - `array[1 >> 32] ^= 1 << (i & 0x1F)`
- Testing a bit: 
  - `x & (1 << pos)`
  - `array[i >> 32] & 1 << (i & 0x1F)`
- power of 2?
  - `(x & (x - 1)) == 0`

## Powers of 2
|exp|value|approx|X Bytes|
|---|---|---|---|
|5|32|||
|8|256|||
|10|1024|1 thousand|1K|
|16|65536||64K|
|20|1M|1 million|1M|
|30|1B|1 billion|1B|
|32|4GB||4G|
|40|1T|1 trillion|1T|

## String manipulation

- ASCII printable characters 32 - 127
- `"abbbc".charCodeAt(i) - 32` (or `- 'A'.charCode(0)` depending on whether symbols/numbers are present)
- `String.fromCharCode(65) // A`


## Sum of all numbers

- n(n-1)/2

## Combination (Binomial coefficient, n-choose-k)

- <sub>n</sub>C<sub>k</sub> = n! / k!(n-k)!

## Quadratic formula

![](http://mathurl.com/zy84z5l.png)

### Factoring a quadratic

- Given ax<sup>2</sup> + bx + c
- 2x<sup>2</sup> + x – 6
  - Find factors of a*c (-12) that added equal b (1) => (-3, +4)
  - Place them in opposite corners
  - Factor out each row and column
    - Keep sign of top/left cell

    ![](http://www.purplemath.com/modules/quads/quad06.gif)
  - (2x - 3)(x + )
  
## Probability

- P(A and B) = P(B given A)*P(A)
  - Corollary: P(A and B) = P(B) * P(A) for independent events
- P(A or B) = P(A) + P(B) - P(A and B)
  - Corollary: P(A or B) = P(A) + P(B) for mutually exclusive events