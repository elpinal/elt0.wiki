We present informally the rough syntax of ELT0 using Extended Backus-Naur Form (EBNF).

## Lexical structure

```
register r ::= "R0" | ... | "R255"
ident   id ::= small_letter { letter | digit }
word     w ::= 32-bit unsigned integer
        w8 ::= 8-bit unsigned integer
       w3↑ ::= 3-bit integer within the range of 1 to 8
```

## Grammar

```
program P ::= { B }
block   B ::= l "Code" ps E ":" { ι } "halt"
            | l "Code" ps E ":" { ι } "jmp" A(p)

instruction ι ::= "mov" r A(o)
                | "add" r n n
                | "sub" r n n
                | "and" r n n
                | "or" r n n
                | "not" r n
                | "shl" r n n
                | "shr" r n n
                | "if" r A(p)
                | "salloc" w3↑
                | "sfree" w3↑
                | "sld" r w8
                | "sst" w8 A(o)

label    l ::= id
operand  o ::= r | w | l
numeric  n ::= r | w
place    p ::= r | l

stack type application A(x) = x | x "[" { S } "]"  (where x is some syntactic class)

parameters             ps ::= { id }
stack type variable stvar ::= id

type          T ::= "Int" | "Code" E
environment   E ::= | R | S | R S
register file R ::= "{" [rows] "}"
rows            ::= r ":" T | r ":" T "," rows
stack         S ::= "[" [slots] "]"
slots           ::= σ | σ "," slots
slot          σ ::= T | "NS" | stvar

```