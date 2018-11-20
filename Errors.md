# Lexer

## L001 - Unknown character

A character not part of the character set has been reached. Makes sure you didn't mistyped.

> Example:
>
> ```nasm
> begin:
> 	; § will trigger the L001 error
> 	mov §, 1
> ```
>
>

## L002 - Unknown escape sequence

`\a, \b, \f, \n, \r, \t, \v, \0` are the only escape sequences possible in a string. You can also escape the escape character `\\`.

> Example:
>
> ```nasm
> str:
> 	db "String\u" ; \u is not a valid escape sequence, and L002 will be triggered
> ```

## L003 - Invalid number prefix

`0b, 0x, 0o, 0d` are the only valid prefix for numbers literals.

> Example:
>
> ```nasm
> begin:
> 	mov @A, 0h1234 ; 0h is not a valid prefix, L003 will be triggered
> ```

## L004 - Invalid symbol  in number

This error happened when a character is not part of the base's set.

- `0b` must be followed by one or more `0, 1` 
- `0o` must be followed by one or more `0..7` 
- `0x` must be followed by one or more `0..9, A..F` (case insensitive)
- `0d` and numbers without prefix must be followed by one or more `0..9` 

> Example:
>
> ```nasm
> begin:
> 	mov @A, 0o8552 ; 8 is not part of octal's character set, so L004 is triggered
> 	mov @A, 0x22GG ; G is not part of hexadecimal's character set
> ```

## L005 - Invalid register

The identifier following `@` must be a register name : `A..L, SP, BP, PC, FG` (case insensitive).

> Example:
>
> ```nasm
> begin:
> 	mov @r, 1337 ; r is not a register, so L005 is triggered
> ```