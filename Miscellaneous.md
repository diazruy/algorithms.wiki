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
5 32
8 256
10 1024
16 65536
20 1M
30 1B
32 4GB
40 1T

### String manipulation

_ ASCII printable characters 32 - 127
- `"abbbc".charCodeAt(i) - 32` (or `- charCode('A')` depending on whether symbols/numbers are present)
- `String.fromCharCode(65) // A`