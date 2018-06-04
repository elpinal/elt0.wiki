We present informally the rough syntax of ELT0 using Extended Backus-Naur Form (EBNF).

## Lexical structure

```
register r ::= "R0" | ... | "R255"
label    l ::= small_letter { letter | digit }
word     w ::= 32-bit unsigned integer
        w8 ::= 8-bit unsigned integer
       w3↑ ::= 3-bit integer within the range of 1 to 8
```

## Grammar

```
program P ::= { B }
block   B ::= l "Code" E ":" { ι } "halt"
            | l "Code" E ":" { ι } "jmp" p

instruction ι ::= "mov" r o
                | "add" r n n
                | "sub" r n n
                | "and" r n n
                | "or" r n n
                | "not" r n
                | "shl" r n n
                | "shr" r n n
                | "if" r p
                | "salloc" w3↑
                | "sfree" w3↑
                | "sld" r w8
                | "sst" w8 o

operand  o ::= r | w | l
numeric  n ::= r | w
place    p ::= r | l

type          T ::= "Int" | "Code" E
environment   E ::= | R | S | R S
register file R ::= "{" [rows] "}"
rows            ::= r ":" T | r ":" T "," rows
stack         S ::= "[" [slots] "]"
slots           ::= σ | σ "," slots
slot          σ ::= T | "NS"
```