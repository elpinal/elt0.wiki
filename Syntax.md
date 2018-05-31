We present informally the rough syntax of ELT0 using Extended Backus-Naur Form (EBNF).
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
                | "salloc" w
                | "sfree" w
                | "sld" r w
                | "sst" w o

register r ::= "R0" | ... | "R255"
word     w ::= 32-bit unsigned integer
label    l ::= small_letter { letter | digit }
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