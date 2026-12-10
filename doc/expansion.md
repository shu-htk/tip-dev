## Macro Variable Expansion

> Feature added in v1.2

When expanding macro variables into a string by enclosing them in square brackets `[]`, the following specifications are now supported.

## (1) Format Specification

You can specify the format by prefixing the variable name with a colon, as shown below:

```
[%fmt:var]

```

Prior to v1.2, this had to be specified using the `fmt` command, for example:

```
tip> @ x=exp(10)

tip> fmt %10.2e
tip> prn [x]
  2.20e+04

```

However, from v1.2 onwards, you can combine multiple formats in a single line like this:

```
tip> fmt reset
tip> prn default format: [x], specified format: [%10.2e:x]
default format: 22026.465795, specified format:   2.20e+04

```

## (2) Evaluating and Expanding Mathematical Expressions

```
[expr(var)]

```

You can now write a mathematical expression containing macro variables inside the square brackets `[]` and expand the calculated result into a string.

Example:

```
tip> @ pi=acos(-1)

tip> prn [2*pi]
6.2831853072

```

As a side note, `2*[pi]` is evaluated after `pi` is expanded into a string, whereas `[2*pi]` performs the calculation first and then expands the result into a string.

Example:

```
tip> calc 2*[pi]
[2*3.1415926536] -> [6.2831853072]

tip> calc [2*pi]
[6.2831853072] -> [6.2831853072]

```

Expression evaluation can be used simultaneously with format specification.

Example:

```
tip> prn [%.2f:2*pi]
6.28

```

You can also include spaces in the format separator and within the mathematical expression.

Example:

```
tip> prn [%.2f : 2 * pi]
6.28

```

## (3) Recursive expansion of macro variables

Macro variables can be expanded recursively to a depth of one level.

Example
```
tip> @ n = 1
tip> @ n1 = 1

tip> prn [n1]    ;# expand [n1] -> 1
1

tip> prn [n[n]]  ;# expand [n[n]] -> [n1] -> 1
1

tip> prn [n[n[n]]] ;# 2nd level depth expansion is not available
[n[n[n]]]
```

## (4) Pseudo-array using recursive expansion

Example
```
tip> do n 1 3
loop> @ x[n] = [n]  ;# make 1-dimension pseudo-array
loop> end

tip> ls x?          ;# actually scalar variable has name with index 
x1 : number [1]
x2 : number [2]
x3 : number [3]

tip> do n 1 3
loop> prn [x[n]]     ;# expand 1-dimension pseudo-array
loop> end
1
2
3

tip> do n 1 3
loop> do m 1 2
loop> @ x[n][m] = 10*[n]+[m]  ;# make 2-dimension pseudo-array
loop> end
loop> end

tip> ls x??          ;# actually scalar variable has name with index 
x11 : number [11]
x12 : number [12]
x21 : number [21]
x22 : number [22]
x31 : number [31]
x32 : number [32]

tip> do n 1 3
loop> do m 1 2
loop> prn [x[n][m]]     ;# expand 2-dimension pseudo-array
loop> end
loop> end
11
12
21
22
31
32
```

## (5) Dictionaly using recursive expansion

```
tip> @ dict = "red:1 blue:2 green:3"

tip> for s ([dict])
loop> split s :
loop> @ x[s1] = [s2]
loop> end

tip> ls x*
xblue : number [2]
xgreen : number [3]
xred : number [1]

tip> for key (red blue green)
loop> prn [x[key]]
loop> end
1
2
3
```
