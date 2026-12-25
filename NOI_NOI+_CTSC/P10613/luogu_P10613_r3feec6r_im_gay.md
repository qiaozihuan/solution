[双倍经验：P6189 跑步](https://www.luogu.com.cn/problem/P6189)。

原题即求有多少正整数多重集元素和为 $n$。

考虑分治，记 $f(n,m)$ 表示把 $n$ 分成值域 $[0,m]$ 的多重集的和的方案数（其中 $m<B$），$g(n,m)$ 表示把 $n$ 分成 $m$ 个 $[B,n]$ 的多重集的和的方案数。

$f$ 的求法为 $\mathcal O(nB)$ 的，分讨是否存在 $m$：如果存在去掉一个它，不存在则等价于 $f(n,m-1)$。

$$f(n,m)=f(n-m,m)+f(n,m-1)$$

考虑 $g$ 的求法，依旧考虑方案中是否存在 $B$。如果不存在 $B$，将每个数减小 $1$ 得到 $g(n-m,m)$；如果存在 $B$，将 $B$ 去掉得到 $g(n−B,m−1)$，于是有

$$g(n,m)=g(n-m,m)+g(n-B,m-1)$$

由于 $m \le \lfloor \dfrac{n}{B} \rfloor$，所以时间复杂度 $\mathcal O(\dfrac{n^2}{B})$。

最后答案枚举 $f$ 的总和 $j$，则 $g$ 总和为 $n-j$，有

$$\sum\limits_{j=0}^n f(j,B-1) \times \left( \sum\limits_{k=0}^{\lfloor\frac{n}{B}\rfloor} g(n-j,k)\right)$$

总复杂度 $\mathcal O(nB+\dfrac{n^2}{B})$，取 $B=\sqrt n$ 即可做到 $\mathcal O(n \sqrt n)$。

实现的时候需要把 $f$ 滚掉一维。

---

代码层面的话，注意阈值取值，我 $B=1000,B=2000$ 都过了，但 $B=\sqrt n$ 过不了，不是很能理解。

注意欧拉定理 $a^b \equiv a^{b \bmod (p-1)} \pmod p$，所以实际处理 $x$ 的时候模数应为 $10^9-402$。
