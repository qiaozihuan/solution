我赛时没有成功算对最终结果，也没有注意力去注意到结论。

遗憾么，差一点推出来的感觉？留给以后去回味吧。

以我的视角来讲讲怎么做这道题。

看到题目下取整，误以为是整除分块，哦不对不对，即使是这样那也是 $O(T\sqrt{n})$。题目让求和的两部分十分契合，尝试加减乘除（没什么用）。那怎么办呢，尝试对 $\sqrt{nx}$ 分析。

令 $\lfloor \sqrt{nx} \rfloor=d$，则 $(d+1)^2 > nx \geqslant d^2$，于是要 $\frac{(d+1)^2}{n} > x \geqslant \frac{d^2}{n}$，满足 $\lfloor \sqrt{nx} \rfloor=d$ 的 $x$ 的个数是 $\lceil \frac{(d+1)^2}{n} \rceil - \lceil \frac{d^2}{n} \rceil$，这个的正确性手玩即知。

那么对于 $\sqrt{nx}$ 的求和变为了：

$\sum_{d=1}^{n}d(\lceil \frac{(d+1)^2}{n} \rceil - \lceil \frac{d^2}{n} \rceil)$

然后 $d=n$ 时右边界超出了 $n$，需要额外减去两次 $n$ 补回来。

对上式错位相减，有：

$\sum_{d=1}^{n}d(\lceil \frac{(d+1)^2}{n} \rceil - \lceil \frac{d^2}{n} \rceil)$

$=\sum_{d=1}^{n}d\lceil \frac{(d+1)^2}{n} \rceil-\sum_{d=1}^{n}d\lceil \frac{d^2}{n} \rceil$

$=n \lceil \frac{(n+1)^2}{n}\rceil+\sum_{i=2}^{n}(i-1)\lceil \frac{i^2}{n} \rceil-\sum_{i=1}^{n}i\lceil \frac{i^2}{n} \rceil$

$=n \lceil \frac{(n+1)^2}{n}\rceil-\sum_{i=2}^{n} \lceil \frac{i^2}{n} \rceil-1$

再把多算的两次 $n$ 减回来，然后再把左边加上，那么答案式子就是：

$n \lceil \frac{(n+1)^2}{n}\rceil-2n-1-\sum_{i=2}^{n} \lceil \frac{i^2}{n} \rceil + \sum_{i=1}^{n} \lfloor \frac{i^2}{n} \rfloor$

$= n^2+n-1+\sum_{i=2}^{n}(\lfloor \frac{i^2}{n} \rfloor-\lceil \frac{i^2}{n} \rceil)$

然后注意到仅当 $n\mid i^2$ 时候 $\lfloor \frac{i^2}{n} \rfloor-\lceil \frac{i^2}{n} \rceil$ 为 $0$，其他情况都为 $-1$。那么先减去 $n-1$ 再加上满足 $n\mid i^2$ 的 $i$ 的数量就好了，那么答案就是：

$n^2+\sum_{i=2}^{n}[n\mid i^2]$

怎么算呢，只需找到最小的 $x$ 使得 $n\mid x^2$，那么数量就是 $\frac{n}{x}$，这是容易看到的。

怎么再合理的时间复杂度内求出来呢？

我们用欧拉筛处理出小于等于 $2 \times 10^6$ 的质数，总共 $148933$ 个，然后对 $n$ 分解质因数，那分解不完怎么办呢？留下的质因子必然大于 $2\times 10^6$，则最多存在两个了，判断处理完的 $n$ 是否是完全平方数，若是，则乘以 $\sqrt{n}$，反之，乘以 $n$。这样就求出来了。

其中还需要快速幂快速算，不过总体复杂度仍然是 $O(TC)$ 的，其中 $C$ 是常数，为 $148933$，可以通过本题。

[AC 记录](https://www.luogu.com.cn/record/238318533)

[Code](https://www.luogu.com.cn/paste/r7zc50ts)

前路漫漫，惶恐不安，以此为戒，可扬千帆。
