![Logo](https://github.com/TheBlackSwitch/yamp/blob/main/ASSETS/logo_long.png)
YAMP also comes with some handy helper methods which you can use to implement your custom syntax. All of these methods are accessed via ``YAMP.StringHelper``

# ⚒️Available methods

## Is whitespace
```ts
YAMP.StringHelper.is_whitespace(c);
```

Checks if a certain character is a whitespace.

**Arguments**
- <ins>c</ins>: the character to check

**Return**
- **Boolean**: whether the character is a whitespace

## Is valid char
```ts
YAMP.StringHelper.is_valid_char(c);
```

Checks if a certain character is a valid char. This includes ascii, symbols and unicodes, excluding whitespace characters and private use area unicodes.

**Arguments**
- <ins>c</ins>: the character to check

**Return**
- **Boolean**: whether the character is considered valid

## Is text char
```ts
YAMP.StringHelper.is_text_char(c);
```

Checks if a character is a text character. This includes ``a-z``, ``A-Z`` and ``0-9``

**Arguments**
- <ins>c</ins>: the character to check

**Return**
- **Boolean**: whether the character is considered a text character

## Is number
```ts
YAMP.StringHelper.is_number(c);
```

Checks if a character is a number ``0-9``

**Arguments**
- <ins>c</ins>: the character to check

**Return**
- **Boolean**: whether the character is considered a number

## Insert substring
```ts
YAMP.StringHelper.insert_substring(string: string, start_pos: number, length: number, insert: string)
```

Replaces a part of the input string with a new string. The new string can be of any length.

**Arguments**
- <ins>string</ins>: the input string
- <ins>start_pos</ins>: the start position at which we should start replacing
- <ins>length</ins>: the amount of characters to replace. This can be 0
- <ins>insert</ins>: the replacement string to insert

**Return**
- **string**: the modified string

## Turn into ascii
```ts
YAMP.StringHelper.turn_into_ascii(string: string)
```

Turns any text into ascii compatable text by removing any symbols and replacing spaces with ``-``

**Arguments**
- <ins>string</ins>: the input string

**Return**
- **string**: the resulting ascii only string

