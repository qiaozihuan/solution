可能更简单的做法？

## $A+B$ 问题

注意到 $\sin \theta=\cos (\frac{\pi}{2}-\theta)$，据此可以用 $\sin$ 和 $\arccos$ 将 $a$ 变成 $\frac{\pi}{2}-a$。

一个直观的想法是将 $a$ 乘上 $-\frac{\pi}{2b}$，这样转换后得到 $\frac{\pi}{2b}(a+b)$，乘回系数即可变为 $a+b$。

然而 $a>b$ 时 $\frac{\pi}{2b}(a+b)$ 会爆 $\arccos$ 的值域，因此我们先将 $b$ 变成 $\frac{\pi}{2}-b$，乘上 $\frac{\frac{\pi}{2}}{\frac{\pi}{2}-b}$ 后转换并提取出 $\frac{\pi}{2}-(a+b)$，再转一次即可变回 $a+b$。

```cpp line-numbers
// 空一行
14
0 1.57079632679489 // pi/2
0 0.636619772367581 // 2/pi
3 2 sin
3 5 acos // pi/2-b
3 6 atan
3 7 cot // 1/(pi/2-b)
2 1 3
2 8 9 // a*(pi/2)/(pi/2-b)
3 10 sin
3 11 acos // (pi/2)/(pi/2-b)*(pi/2-(a+b))
2 12 4
2 13 6 // pi/2-(a+b)
3 14 sin
3 15 acos // a+b
```

## $A \times B$ 问题

注意到 $\cos(\alpha+\beta)+\cos(\alpha-\beta)=2 \cos \alpha \cos \beta$，据此可以将 $a$ 和 $b$ 变为 $2ab$，除以 $2$ 后得到 $ab$。

现在考虑如何实现取反和除以 $2$：

- 对于取反，有 $\cos (\theta + \frac{\pi}{2})=\sin (-\theta)$；
- 对于除以 $2$，有半角公式 $\tan \frac{\theta}{2}=\frac{1-\cos \theta}{\sin \theta}=\csc \theta + \cot (-\theta)$。

将两者代入即可。

```cpp line-numbers
// 空一行
18
0 1.57079632679489 // pi/2
3 1 acos // arccos(a)
3 2 acos // arccos(b)
1 3 5
3 6 cos
3 7 asin // -arccos(b)
1 4 5
1 4 8
3 9 cos // cos(arccos(a)+arccos(b))
3 10 cos // cos(arccos(a)-arccos(b))
1 11 12 // 2ab
1 3 13
3 14 cos
3 15 asin // -2ab
3 13 csc
3 16 cot 
1 17 18 // tan(ab)=csc(2ab)+cot(-2ab)
3 19 atan // ab
```
