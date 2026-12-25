考虑一个最暴力的 DP，$f(l,r,k)$ 表示，现在在 $[l,r]$ 这些天，前 $k$ 分钟都免费了。

转移枚举 $(t,d)$ 表示你现在买一个免费时间为 $t$ 的优惠券，优惠券持续 $d$ 天。

如果我们原先的优惠券，是有效期 $d_i$ 然后免费 $t_i$ 分钟，则相当于我们拥有了所有的 $(t,d)$，$t=t_i,d\leq d_i$。因为我们买完一个优惠券，只要后面新买的优惠券能省更多时间，相当于这个优惠券被截断了。这样处理一下有利于我们转移少考虑一些细节问题。

首先有两种转移，第一种是：

$$
f(l,r,k)\gets \min\{f(l+1,r,k)+\operatorname{cost}(l,l,k),\operatorname{cost}(l,r,k)\}
$$

$\operatorname{cost}(l,r,k)$ 表示 $[l,r]$ 的前 $k$ 分钟免费，到此为止结束，这一段 $a_i(l\leq i\leq r)$ 需要花多少钱。就是 $\sum\limits_{i=l}^r \max(0,a_i-k)\times c$。

这个 $\operatorname{cost}(l,r,k)$ 可以简单地 $\mathcal O(n^3)$ 或 $\mathcal O(n^4)$ 求出。  

还有一类可能的转移，我们枚举 $(t,d)$，有：

$$
f(l,r,k)\gets \min\limits_{(t,d),l+d-1\leq r,t\gt k}\{f(l,l+d-1,t)+f(l+d,r,k)+\mathrm{use}(t,d)\}
$$

$\operatorname{used}(t,d)$ 表示，我们使用一张前 $t$ 分钟免费的优惠券，需要 $d$ 天，则需要花多少钱买。这个可以直接 $\mathcal O(n^2)$ 求出来。

整理一下转移，直接做复杂度是 $\mathcal O(n^5)$ 的。难以通过。

我们发现，我们发现，我们枚举 $d$，只需要求出最小的 $f(l,l+d-1,t)+\operatorname{use}(t,d)$。

那这个就好办了，我们再记录 $g(l,d)$ 表示，最小的 $f(l,l+d-1,t)+\operatorname{use}(t,d)$。

我们对于 $g(l,d)$ 的转移，每次算完了一个 $f(l,r,k)$ 则 $g(l,r-l+1)\gets \min\{g(l,r-l+1),f(l,r,k)+\operatorname{use}(k,r-l+1)\}$ 即可。

DP 的时候倒着枚举 $k$，这样就可以保证 $g$ 的正确使用和转移。

视 $n,V$ 同阶，最后复杂度为 $\mathcal O(n^4)$，足以通过。
