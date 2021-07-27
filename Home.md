Welcome to the brain-fuck wiki!
## Brainfuck
```brainfuck
+ Increments 1
- Decrements 1
> move right
< move left
, set user input
. outputs ASCII depends on ASCII table
[ loop indefinitely for input not = 0
] end loop for input = 0
```

## Examples
resets value


```brainfuck
[-]
```

Saying ``` Hello world! ```
```brainfuck
++++++++[>++++[>++>+++>+++>+<<<<-]>+>+>->>+[<]<-]>>.>---.+++++++..+++.>>.<-.<.+++.------.--------.>>+.>++.
```

Add ``` 5 ``` And ``` 6 ```

```brainfuck
+++++>++++++<
[->+<]
```
So ``` 5 + 6 = 11 ```

## brainfuck++

```brainfuck
+ Increments 1
- Decrements 1
> move right
< move left
, set user input
. outputs ASCII depends on ASCII table
[ loop indefinitely for input not = 0
] end loop for input = 0
# put stack
$ take stack
; outputs ASCII depends on ASCII table then set user input
: outputs numbers instead of ASCII
! saves the moment
```

## Mistakes

Making a ``` infinite ``` loop
```brainfuck
|
|
V
0 0 0 0 0
+ +[+-]
[
+
-
]
```

Execute ``` $ ``` when the ``` array ``` is empty

```brainfuck
|
|
|
V
ERROR 0 0 0 0

+$
```

Right bracket ``` ] ``` But no left one

```brainfuck
+]
```

The pointer is ``` negative ```

```brainfuck
|
|
|
V
 0 0 0 0 0

<
```
