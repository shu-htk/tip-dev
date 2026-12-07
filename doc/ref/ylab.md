# ylab
```
tip> ylab
Usage: ylab "text" [(opt)]
Set the y-axis label.
option:
 py: position of ylab (0=left, 1=right, default is 0.5)
 wy: width from ylab to yaxis (default is 1.0)
 rp: redraw on the existing graph
Equivalent to: opt (yl:"text")
```

> option `py` `wy` `rp` are available after v1.2.9

## set y-label before drawing  box-frame
```
tip> ylab "y-label at Center"
tip> box 0 1 0 1

tip> ylab "y-label at Bottom"
tip> box 0 1 0 1 (py:0)

tip> ylab "y-label at Top"
tip> box 0 1 0 1 (py:1)
```

## draw y-label on exsiting box-frame
```
tip> ylab "" ;# reset y-label null string
tip> box 0 1 0 1
tip> ylab "Center" (rp:1)     ;# draw y-label at center
tip> ylab "Bottom"  (py:0 rp:1) ;# draw y-label at bottom
tip> ylab "Top" (py:1 rp:1) ;# draw y-label at top
```

## set y-label by `yl:` option

```
tip> box 0 1 0 1 (yl:"y-label")

tip> set e=random(10000,exp)
tip> hplot e (yl:"Number of entries" py:1)
```
