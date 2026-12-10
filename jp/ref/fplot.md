# fplot
```
tip> fplot
Usage: fplot [t] v [(opt)]
Perform FFT using time t and amplitude v.
Generates v_fx (frequency) and v_fy (power spectrum), then plots them.
If t is omitted, specify dt: in options.
Options:
  dt:x   time step (default 1.0)
  fw:s   window function (default 'rc')
  zp:N   zero padding factor (default 1)
Window functions:
  rc  Rectangle
  hn  Hann
  hm  Hamming
  bk  Blackman
  bh  Blackman‑Harris
```

## option

### option with single argument

- `dt:` time tick of FFT (default is 1.0)
- `fw:` FFT window function
- `gt:` graph type (slope, bin1, bin2) default is slope. see [hplot](hplot.md)
- `lc:` line color
- `lt:` line style
- `lw:` line width, (0=not draw, default is 1)
- `sc:` symbol color
- `st:` symbol style
- `ss:` symbol size, (default is 1)
- `rp:` replot flag
- `xt:` x-tick interval
- `yt:` y-tick interval
- `xn:` x-subtick num
- `yn:` y-subtick num
- `xs:` x-axis scale, (lin, log)
- `ys:` x-axis scale, (lin, log)
- `xm:` x margin factor, (default is 0.02)
- `ym:` y margin factor, (default is 0.1)
- `gd:` set flag to draw grid line, (0=not draw, 1=draw)
- `bo:` set box drawing order, (0=horizontal, 1=vertical)
- `bp:` set box position, (from 1 to max number of divided frame)
- `zp:` zero padding factor of FFT (default is 1)

> in `xm:` x margin means distance between maximum/minimum point of data
to left/right edge of x-axis

> in `ym:` y margin means distance between maximum/minimum point of data
to down/up edge of y-axis

### option with two arguments

> arguments is separated by comma with no spaces.

- `xr:` x-axis range (default 0,0 : range is automatically calculated)
- `yr:` x-axis range (default 0,0 : range is automatically calculated)

### option with quoted argument

- `tl:` title (see [title](title.md))
- `xl:` x-label (see [xlab](xlab.md))
- `yl:` y-label (see [ylab](ylab.md))
- `tf:` x-axis time format (see [tfmt](tfmt.md))
- `cc:` cut condition (see [cut](cut.md))

example
```
tip> @ ndata=1000
tip> @ t0=0
tip> @ t1=10
tip> set t=range([ndata],[t0],[t1])

tip> @ pi=3.14159265
tip> @ freq=12
tip> set v=sin([freq]*2*[pi]*t)

tip> div 1 4
tip> plot t v   ;# time domain
tip> fplot t v  ;# freq domain

tip> @ dt=([t1]-[t0])/[ndata]  ;# calculate time tick
tip> fplot v (dt:[dt])         ;# fplot using time tick

tip> ls *_fx,*_fy
v_fx : data(num) : size=512  ;# created data of frequency
v_fy : data(num) : size=512  ;# created data of power spectrum

tip> plot v_fx v_fy            ;# the same as fplot t v
```
### Factor of zero padding for the data alignment

- factor 1:
 zero is added to data to align N=2^n
```
  data+zero(size N)
+------------------+
         1
```
- factor 2 : data + zero of size 2*N
```
  data+zero(size N)   zero(size N)
+------------------+------------------+
         1                  2
```
- factor M : data + zero of size M*N
```
  data+zero(size N)    zero(size N)     ...    zero(size N)
+------------------+------------------+ ... ------------------+
         1                  2                       M
```

example
```
tip> set x=range(100,0,10)
tip> set y=sin(x)
tip> fplot x y

tip> ls *
x : data(num) : size=100
y : data(num) : size=100

# data size 100 is aligned to 2^7=128 before FFT

y_fx : data(num) : size=64 ;# the first half of 128 is used after FFT
y_fy : data(num) : size=64

tip> fplot x y (zp:2)      ;# zero padding factor 2

tip> ls *
x : data(num) : size=100
y : data(num) : size=100

# data size 100 is aligned to (2^7)*2 = 256 before FFT

y_fx : data(num) : size=128 ;# the first half of 256 is used after FFT
y_fy : data(num) : size=128
```

for example, see [ex08](../../doc/ex/ex08.md), [ex18](../../doc/ex/ex18.md)
, [ex35](../../doc/ex/ex35.md)

