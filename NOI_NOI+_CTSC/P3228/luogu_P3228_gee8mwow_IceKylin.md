### P3228 [HNOI2013] 数列 题解

组合意义天地灭，代数推导保平安。

由于除第一天外每天的股价都比前一天高，所以不妨设 $d_i$ 表示第 $(i+1)$ 天股价与第 $i$ 天股价的差值，所以得到差分序列 $\{d_{k-1}\}$，显然有 $1\le d_i\le m$。

由题意知 $\displaystyle\sum_{i=1}^{k-1}d_i\le m(k-1)<n$，所以对于每一种差分序列，第一天的股价都存在 $\displaystyle \left(n-\sum_{i=1}^{k-1}d_i\right)$ 种取值。

所以得到答案：

$$\displaystyle\text{ans}=\sum_{d_1=1}^m\sum_{d_2=1}^m\sum_{d_3=1}^m\cdots\sum_{d_{k-1}=1}^m\left(n-\sum_{i=1}^{k-1}d_i\right)$$

化简一下式子：

$$\displaystyle\text{ans}=m^{k-1}n-\sum_{d_1=1}^m\sum_{d_2=1}^m\sum_{d_3=1}^m\cdots\sum_{d_{k-1}=1}^m\sum_{i=1}^{k-1}d_i$$

很多题解到了这里就开始"感性理解"，但其实可以用代数方法继续推：

$$\displaystyle\text{ans}=m^{k-1}n-\sum_{d_1=1}^m\sum_{d_2=1}^m\sum_{d_3=1}^m\cdots\sum_{d_{k-1}=1}^m(d_1+d_2+d_3+\cdots+d_{k-1})$$

由于 $d_i$ 之间互不相关，所以可以把后面那一坨拆开：

$$\displaystyle\text{ans}=m^{k-1}n-m^{k-2}\sum_{d_1=1}^md_1-m^{k-2}\sum_{d_2=1}^md_2-m^{k-2}\sum_{d_3=1}^md_3-\cdots-m^{k-2}\sum_{d_{k-1}=1}^md_{k-1}$$

从而得到：

$$\displaystyle\text{ans}=m^{k-1}n-m^{k-2}(k-1)\cdot\frac{m(m+1)}{2}=m^{k-1}n-\frac{m^{k-1}(m+1)(k-1)}{2}$$

然后就无脑算了。

细节：

1. 特判 $k=1$ 的情况。

2. 由于 $n$ 可能大于 $p$，所以要注意取模。
