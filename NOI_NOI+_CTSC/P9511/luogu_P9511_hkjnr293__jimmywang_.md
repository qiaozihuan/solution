厉害数论题。

做法来自官方题解，我尽量展开一点。

首先暴力直接做是杜教筛不带优化复杂度 $O(km^{\frac{3}{4}})$。

杜教筛的优化是线性预处理了前 $O(m^{\frac{2}{3}})$ 是复杂度降到 $O(km^{\frac{2}{3}})$。

考虑借鉴这个东西，即目标是**在（近）线性的时间内预处理出前 $O(m^{\frac{2}{3}})$ 项的答案。**

对于单次操作，有递推式：

$$b_m=a_m-\sum_{i=2}^mb_{\lfloor\frac{m}{i}\rfloor}$$

补一项 $b_m$ 可得 $b_m=a_m+b_m-\sum_{i=1}^mb_{\lfloor\frac{m}{i}\rfloor}$，即有：

$$a_m=\sum_{i=1}^mb_{\lfloor\frac{m}{i}\rfloor}$$

有[莫比乌斯反演扩展（整除莫比乌斯反演）](https://oi-wiki.org/math/number-theory/mobius/#%E8%8E%AB%E6%AF%94%E4%B9%8C%E6%96%AF%E5%8F%8D%E6%BC%94%E6%89%A9%E5%B1%95)：

$$f(n)=\sum_{i=1}^nh(i)g(\lfloor\dfrac{n}{i}\rfloor)⟺g(n)=\sum_{i=1}^n\mu(i)h(i)f(\lfloor\dfrac{n}{i}\rfloor)$$

取 $h=I,f(n)=a_n,g(n)=b_n$，可得：

$$a_m=\sum_{i=1}^mb_{\lfloor\frac{m}{i}\rfloor}⟺b_m=\sum_{i=1}^m\mu(i)a_{\lfloor\frac{m}{i}\rfloor}$$

此时理论上已经可以整除分块 + 杜教筛前缀和了（直接做的话）。但是 $k$ 比较大的时候我们不能快速得到上一次的 $b$。

回想我们的目标，现在需要快速得到前缀的 $b$。

$b$ 的式子长得很像整除分块，这里有一个小 trick。

考虑 $b$ 的差分，有：

$$b_m-b_{m-1}=\sum_{i=1}^m\mu(i)(a_{\lfloor\frac{m}{i}\rfloor}-a_{\lfloor\frac{m-1}{i}\rfloor})$$

众所周知，$\lfloor\dfrac{m}{i}\rfloor$ 和 $\lfloor\dfrac{m-1}{i}\rfloor$ 很多时候是一样的。只有 $i|m$ 的时候，有 $\lfloor\dfrac{m-1}{i}\rfloor=\lfloor\dfrac{m}{i}\rfloor-1$。因此我们可以将差分改写成：

$$b_m-b_{m-1}=\sum_{i|m}\mu(i)(a_{\frac{m}{i}}-a_{\frac{m}{i}-1})$$

一眼调和级数暴力，可是不够优。

官方题解甩了一句 $\text{Dirichlet}$ 前缀和就跑了。~~你倒是详细说说。~~

如果没有这个 $\mu$ 的话是就是 [P5495 Dirichlet 前缀和](https://www.luogu.com.cn/problem/P5495)，最典的板子。

但是有个 $\mu$。

记 $c_i=a_i-a_{i-1}$，那么式子改写为 $b_m-b_{m-1}=\sum_{i|m}\mu(i)c_{\frac{m}{i}}=\sum_{i|m}\mu(\frac{m}{i})c_{i}$。

考虑上面那个板子的做法，我们其实是在枚举质数，然后对每个质数的指数做完全背包。而考虑 $\mu$ 的性质，只有在**没有平方因子时 $\mu\not =0$**。

完全背包可以放任意个物品，即每个质数可以放任意个。而带了 $\mu$ 后非零位置的分解中，每个质数**最多一个。**

这提示我们将完全背包替换为 01 背包。实现上将板子的第二层循环由正序换为倒序即可。同时 $\mu$ 在多一个质因子时正负性改变，因此要将加法改为减法。

大致实现：

```cpp
for(int i=1;i<=cnt/*质数个数*/;i++)
	for(int j=5000000/pr[i];j>=1;j--)
		b[j*pr[i]]=(b[j*pr[i]]-b[j]+mod)%mod;
```

得到差分后前缀和一下就好了。

然后我们就能 $O(B\log\log B)$ 预处理前 $B$ 项。（$B$ 取 $m^{\frac{2}{3}}$）

然后把暴力记忆化一下直接做就行了。

因为有前 $B$ 项，做两边或三遍时前缀预处理仍然没有问题。

---

当然还有一个问题，上面那个东西换成其他积性函数我就不会了。比如求 $f(n)=\sum_{i=1}^n\varphi(i)g(\lfloor\dfrac{n}{i}\rfloor)$。


有无人教教我/kel。
