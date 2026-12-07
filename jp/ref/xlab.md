# xlab
```
tip> xlab
Usage: xlab "text" [(opt)]
Set the x-axis label.
option:
 px: position of xlab (0=left, 1=right, default is 0.5)
 wx: width from xlab to xaxis (default is 1.0)
 rp: redraw on the existing graph
Equivalent to: opt (xl:"text")
```

> option `px` `wx` `rp` are available after v1.2.9

## set x-label before drawing  box-frame
```
tip> xlab "x-label at Center"
tip> box 0 1 0 1

tip> xlab "x-label at Left"
tip> box 0 1 0 1 (px:0)

tip> xlab "x-label at Right"
tip> box 0 1 0 1 (px:1)
```

## draw x-label on exsiting box-frame
```
tip> xlab "" ;# reset x-label null string
tip> box 0 1 0 1
tip> xlab "Center" (rp:1)     ;# draw x-label at center
tip> xlab "Left"  (px:0 rp:1) ;# draw x-label at left
tip> xlab "Right" (px:1 rp:1) ;# draw x-label at right
```

## set x-label by `xl:` option

```
tip> box 0 1 0 1 (xl:"x-label")

tip> set x={1,2,3}
tip> set y=2*x
tip> plot x y (xl:"x (mm)" px:1)
```
