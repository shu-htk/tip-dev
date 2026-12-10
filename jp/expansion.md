## マクロ変数の展開

> v1.2で追加された機能

マクロ変数を鍵括弧`[]`で囲んで文字列に展開する際、以下の指定ができるようになった

## (1) フォーマット指定


以下のように変数名の前にコロンで区切ってフォーマットを指定する
```
[%fmt:var]
```

v1.2より前では、例えば

```
tip> @ x=exp(10)

tip> fmt %10.2e
tip> prn [x]
  2.20e+04
```

のように`fmt`コマンドで指定していたが、v.1.2以後は、

```
tip> fmt reset
tip> prn default format: [x], specified format: [%10.2e:x]
default format: 22026.465795, specified format:   2.20e+04
```

のように、1行で複数のフォーマットを併用できるようになった


## (2) 数式を評価して展開

```
[expr(var)]
```

鍵括弧`[]`の中にマクロ変数を含んだ数式を記述し計算結果を文字列に展開できるようになった


例：

```
tip> @ pi=acos(-1)

tip> prn [2*pi]
6.2831853072
```

ちなみに、`2*[pi]`は、`pi`が文字列に展開された後に計算されるが、
`[2*pi]`は、先に計算した後に結果を文字列に展開する

例：
```
tip> calc 2*[pi]
[2*3.1415926536] -> [6.2831853072]

tip> calc [2*pi]
[6.2831853072] -> [6.2831853072]
```


数式評価はフォーマット指定と同時に使用できる

例：
```
tip> prn [%.2f:2*pi]
6.28
```

フォーマットの区切り、及び、数式にはスペースを入れてもよい

例：
```
tip> prn [%.2f : 2 * pi]
6.28
```

##  (3) マクロ変数の再帰的な展開

マクロ変数は１レベルだけ再帰的に展開できる

例：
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

## (4) 再帰的な展開を用いた疑似配列

例：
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

## (5) 再帰的な展開を用いた辞書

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

