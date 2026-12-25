来一个（目前）最短解，加法仅用 $10$ 次操作，乘法仅用 $12$ 次操作，欢迎大家来挑战我的记录。

先来说 $a\times b$，这个简单一点：

首先，令 $\alpha=\arcsin a,\beta=\arcsin b$。

且有 $\arccos a=\frac\pi2-\alpha,\arccos b=\frac\pi2-\beta$ 成立。

先计算 $\sin(\frac\pi2-\alpha+\beta)=\cos(\alpha-\beta)$ 和 $\cos((\frac\pi2-\alpha)+(\frac\pi2-\beta))=\cos(\pi-\alpha-\beta)=-\cos(\alpha+\beta)$。

相加得到 $\cos(\alpha-\beta)-\cos(\alpha+\beta)=2\sin\alpha\cos\beta=2ab$。

接下来的目标是除以二。

一般的做法使用是的是：$\cot(\arctan x)=\frac1x$，所以可以先给 $2ab$ 取倒数，再自加一次，相当于乘二，最后再取一次倒数得到 $ab$，这需要 $5$ 次操作。

这里我们使用一个神奇的半角公式：$\cot x+\csc x=\cot\frac x2$，可以用它来实现 $4$ 次操作除以二。

证明：

$\cot\frac x2=\frac{\cos(x/2)}{\sin(x/2)}=\frac{1+\cos x}{\sin x}=\frac{\cos x}{\sin x}+\frac1{\sin x}=\cot x+\csc x$。

于是我们仅用 $12$ 次操作就得到了 $ab$。

```
3 1 acos
3 2 asin
1 3 4
3 5 sin
3 2 acos
1 3 7
3 8 cos
1 6 9
3 10 cot
3 10 csc
1 11 12
3 13 acot
```

再来说 $a+b$，需要注意的是，这个做法并不是严格相等的，但是误差很小。

先来说一下做法吧：

记 $c=0.095$，即 $a,b$ 范围的中点，再取一个足够大的整数 $N$。

再设 $p=\dfrac{\pi/2}{2\pi N-c},q=\dfrac1{p(\frac\pi2-pc)}$，这两个都是常数。

计算 $\arccos(\cos(q\arccos(pa)\arccos(pb)))$ 即可得到 $a+b$ 的近似值。

至于为什么呢？我们来详细讲讲：

核心思路来自泰勒展开中自然地含有加减法。

首先，我们要知道 $\arccos x$ 的泰勒展开，它等于 $\frac\pi2-x-\frac{x^3}6+O(x^5)$。

因为 $p$ 特别小，$a,b$ 也不大，所以 $\arccos(pa)\approx\frac\pi2-pa,\arccos(pb)\approx\frac\pi2-pb$，我们先假设它相等，等一下再分析误差。

设 $k=\frac\pi2-pc$，有 $q=\frac1{kp}$。

$q(\frac\pi2-pa)(\frac\pi2-pb)=q(k-p(a-c))(k-p(b-c))=\frac kp-(a-c)-(b-c)+\frac pk(a-c)(b-c)$。

因为 $\dfrac{\pi/2}p=2\pi N-c$，所以 $\dfrac kp=\dfrac{\pi/2-pc}p=2\pi N-2c$。

代入得 $q(\frac\pi2-pa)(\frac\pi2-pb)=2\pi N-(a+b)+\frac pk(a-c)(b-c)$。

最终计算 $\cos$ 的角 $\theta$ 就十分接近 $2\pi N-(a+b)$，且 $a+b\in[0.18,0.2]$。

所以有 $2\pi N-\pi<\theta<2\pi N$，此时 $\arccos(\cos\theta)=2\pi N-\theta$。

结果变为 $a+b-\frac pk(a-c)(b-c)$。

接下来分析误差：

$|a-c|,|b-c|\le0.005$，故 $|(a-c)(b-c)|\le2.5\times10^{-5}$。

而 $\dfrac pk=\dfrac1{2\pi N-2c}\approx\dfrac1{2\pi N}$。

若取 $N=10^5$，则 $\frac pk\approx1.59\times10^{-6}$，总误差约为 $4\times10^{-11}$ 量级，若把之前忽略掉的 $\arccos x$ 的三次项考虑在内，也有 $\frac{(pa)^3}6<2.7\times10^{-21}$，完全可以通过。

这样，我们就只用了 $10$ 次操作就得到了 $a+b$，这里给出的是 $N$ 取 $10^5$ 的情况（注意：虽然理论上 $N$ 越大越精确，但是如果 $N$ 过大可能导致浮点数精度误差急剧增加，得不偿失）。

```
0 0.00000250000037799305
2 1 3
3 4 acos
2 2 3
3 6 acos
2 5 7
0 254647.908947038
2 8 9
3 10 cos
3 11 acos
```

这里还要补充一点，有一个计算 $ab$ 的做法只需要 $11$ 次操作，但是误差最大是 $4\times10^{-9}$，差一点不能通过，但是我认为这仍然非常值得说，希望大家能够帮我改进一下。

做法是这样的：

设 $\alpha=\arctan a,\beta=\arctan b$，有 $\operatorname{arccot}a=\frac\pi2-\arctan a=\frac\pi2-\alpha$。

计算 $x=\sin(\operatorname{arccot}a+\arctan b)=\cos(\alpha-\beta),y=\cos(\operatorname{arccot}a+\operatorname{arccot}b)=-\cos(\alpha+\beta)$。

最后计算 $\tan(\arctan x+\arctan y)=\frac{x+y}{1-xy}$ 就得到了近似答案。

这看起来十分不可思议，我们来推导一下：

令 $A=\sqrt{1+a^2},B=\sqrt{1+b^2}$，有 $\sin\alpha=\frac aA,\cos\alpha=\frac1A,\sin\beta=\frac bB,\cos\beta=\frac1B$。

所以 $x=\frac{1+ab}{AB},y=-\frac{1-ab}{ab},x+y=\frac{2ab}{AB},1-xy=\frac{2+a^2+b^2}{A^2B^2}$。

最终 $\frac{x+y}{1-xy}=ab\times\frac{2AB}{A^2+B^2}$。

根据基本不等式，在 $A$ 和 $B$ 十分接近的情况下 $2AB$ 和 $A^2+B^2$ 也十分接近。

误差最大的地方出现在 $a$ 和 $b$ 差距最大的地方，假设 $a=0.09,b=0.1$，此时计算出的结果约为 $0.00899999601127$，误差约为 $3.988\times10^{-9}$，仅差一点就能通过，还请大家帮帮忙。

实现：

```
3 1 acot
3 2 atan
1 3 4
3 5 sin
3 2 acot
1 3 7
3 8 cos
3 6 atan
3 9 atan
1 10 11
3 12 tan
```

能直接跑的 Python 代码：

```python
def f(x1,x2):
    import math
    acot=lambda x:math.atan2(1,x)
    x3=acot(x1)
    x4=math.atan(x2)
    x5=x3+x4
    x6=math.sin(x5)
    x7=acot(x2)
    x8=x3+x7
    x9=math.cos(x8)
    x10=math.atan(x6)
    x11=math.atan(x9)
    x12=x10+x11
    return math.tan(x12)
```
