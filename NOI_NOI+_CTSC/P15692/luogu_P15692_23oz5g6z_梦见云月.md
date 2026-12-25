💤

首先定义如下：

> $S={1,2,\dots,n}$。
>
> $\operatorname{Xor}(T)=\oplus_{x \in T} x$。
>
> $m=2^{17}$。

首先有：

$$ans=\sum_{T\subseteq S}[\operatorname{Xor(T)=0}] 2^{|T|}$$

因为每个在集合中的元素可以选在放左边或者右边。

然后这个 $\operatorname{Xor}$ 有点恶心，我们拆成这样：

$$ans=\sum_{T\subseteq S} 2^{|T|} \dfrac{1}{m}\sum_{i=0}^{m-1} (-1)^{\operatorname{popcount}(\operatorname{Xor(T)} \& i)} $$

交换求和顺序，再把 $\operatorname{Xor(T)} \& i$ 拆开到每一个元素，这样有：

$$ans=\dfrac{1}{m}\sum_{k=0}^{m-1} \prod_{i=1}^{n} (1+2\times (-1)^{\operatorname{popcount(a_i\&k)}})$$

记 $s_k=\sum(-1)^{\operatorname{popcount(k \& a_i)}}$，则有：

$$ans=\dfrac{1}{m} \sum_{k=0}^{m-1} 3^{\frac{s_k+n}{2}}\times(-1)^{\frac{n-sk}{2}}$$

FWT 把 $s_k$ 草出来就好了。
