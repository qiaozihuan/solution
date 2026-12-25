约定：本文中所有字母均指代非负整数，区间默认与 $\mathbb{Z}$ 取交。

---

异或和 $\sigma_0$ 显然不兼容，硬算显然是行不通的。

联想到二维的树状数组，我们有良好的性质：

> **性质。**
> 记 $\operatorname{lowbit}(n)$ 表示正整数 $n$ 的最低一位二进制代表的数。
> 
> 取正整数 $r,d$，命 $l=r-\operatorname{lowbit}(r)$，$u=d-\operatorname{lowbit}(d)$。不失一般性地设 $\operatorname{lowbit}(r)\le \operatorname{lowbit}(d)$。
> 
> 则有以下结论：
> - $S(r,d)=\{i \operatorname{xor} j : (i,j) \in [l,r)\times [u,d) \}$ 填满了一段区间（也就是存在 $[s,t)$，使得 $S(r,d)=[s,t)$）。
> - $S(r,d)$ 中每个元素实际上出现了 $\operatorname{lowbit}(r)$ 次。
> - $s$ 实际上就是将 $(l \operatorname{xor} u)$ 的最低 $\log_2 \operatorname{lowbit}(d)$ 位抹掉（意思是全设为 $0$）得到的。$t=s+\operatorname{lowbit}(d)$。

> **证明。**
> $\operatorname{xor}$ 是可逆的线性变换。
>
> 考虑将 $[u,d)$ 划分为 $\operatorname{lowbit}(u)/\operatorname{lowbit}(r)$ 段连续段，每段长度为 $\operatorname{lowbit}(r)$。任取一段 $[a,b)$，任取元素 $x\in [l,r)$，则显然 $\{x \operatorname{xor} y: y\in [a,b)\}=[a,b)$。由此即证明了前两条。
> 
> 根据前两条结论，第三条是显然的。

再异或上 $x$ 的结论仿照证明易得。

如此，我们不难将 $[0,n)\times [0,m)$ 划分成 $\mathcal{O}(\log n\log m)$ 个区间，每个区间内我们只需要计算 $\sigma_0$ 的前缀和。

全题最难的地方来了：怎么算 $\sigma_0$ 的前缀和？？这东西杜教筛和 PN 筛都筛不了，只能上 min_25 了吗/jk

非也。注意到 $\displaystyle \sum_{1\le i\le n} \sigma_0(i)=\sum_{1\le i\le n}\sum_{d\mid i} 1=\sum_{1\le d\le n}\lfloor n/d\rfloor$，**这是不难 $\Theta(n^{0.5})$ 计算的。**（事实上，存在 $\mathcal{O}(n^{1/3}\log n)$ 计算的方法，但是我不会（）

命 $m=\Theta(n)$，直接做是 $\Theta(n^{0.5}\log^2 n)$ 的。加上记忆化就是 $\Theta(n^{0.5}\log n)$ 的（根据上面的证明易证），可以通过。

[代码](https://www.luogu.com.cn/paste/zmowzsi9)。
