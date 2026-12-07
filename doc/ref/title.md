# title
```
tip> title
Usage: title "text" [(opt)]
Set the graph title.
option:
 pt: position of title (0=left, 1=right, default is 0.5)
 wt: width from title to top-axis (default is 1.0)
 rp: redraw on the existing graph
Equivalent to: opt (tl:"text")
```

> option `pt` `wt` `rp` are available after v1.2.9

## set title before drawing  box-frame
```
tip> title "Title at Center Position"
tip> box 0 1 0 1

tip> title "Title at Left Position"
tip> box 0 1 0 1 (pt:0)

tip> title "Title at Rigth Position"
tip> box 0 1 0 1 (pt:1)
```

## draw title on exsiting box-frame
```
tip> title "" ;# reset title null string
tip> box 0 1 0 1
tip> title "Center" (rp:1)     ;# draw title at center
tip> title "Left"  (pt:0 rp:1) ;# draw title at left
tip> title "Right" (pt:1 rp:1) ;# draw title at right
```

## set title by `tl:` option

```
tip> box 0 1 0 1 (tl:"Test")

tip> set x={1,2,3}
tip> set y=2*x
tip> plot x y (tl:"y=2*x")

tip> set g=random(10000,gaus)
tip> hplot g (tl:"Normal Distribution" pt:1.04 wt:0.8 lg:Statistics%stat)
tip> legend show
```
