首先是这道题是欧拉数模板 $\left\langle n \atop m \right\rangle$ 表示长度为 $n$ 的排列恰好有 $m$ 个 $p_i > p_{i+1}$ 的个数（逆序对个数）。

这道题就是求 $\left\langle n \atop {m-1}\right\rangle$。

首先考虑通项公式，考虑从 $1,\dots,n-1$ 放数，放到 $n$ 时：

- 当插入左边时，产生贡献 $\left\langle {n-1} \atop {m-1}\right\rangle \to \left\langle n \atop {m}\right\rangle$
- 当插入右边时，不产生贡献 $\left\langle {n-1} \atop {m}\right\rangle \to \left\langle n \atop {m}\right\rangle$

- 当插入一个 $p_i > p_{i+1}$ 中间时，不产生贡献 $\left\langle {n-1} \atop {m} \right\rangle \times m \to \left\langle n \atop {m}\right\rangle$

- 当插入一个 $p_i < p_{i+1}$ 中间时，产生贡献 $\left\langle {n-1} \atop {m-1} \right\rangle \times {(n-m-1)} \to \left\langle n \atop {m}\right\rangle$

因此得到通项公式：

$$\left\langle n \atop {m}\right\rangle = \left\langle {n-1} \atop {m-1}\right\rangle \times (n-m) + \left\langle {n-1} \atop {m}\right\rangle \times (m+1)$$

然后 ~~观察发现~~ 得到：

$$\left\langle n \atop {m}\right\rangle =\sum\limits_{k=0}^m  \binom{n+1}{k}(m+1-k)^{n}(-1)^k $$

尝试证明，利用数学归纳法，带入其通项公式得到：


$$
  \begin{array}{rcl}
\left\langle n \atop m \right\rangle &=& (m+1)\sum\limits_{k=0}^m \binom{n}{k}(m+1-k)^{n-1}(-1)^k+(n-m)\sum\limits_{k=0}^{m-1} \binom{n}{k}(m-k)^{n-1}(-1)^k &(1) \\[2ex]
 &=& \sum\limits_{k=0}^m  \binom{n}{k}[(m+1)(m+1-k)^{n-1}(-1)^k+(n-m)(m-k)^{n-1}(-1)^k ]& (2) \\[2ex]
 
&=& \sum\limits_{k=0}^m  \binom{n}{k}[(m+1-k)(m+1-k)^{n-1}(-1)^k +(k)(m+1-k)^{n-1}(-1)^k+(n-m)(m-k)^{n-1}(-1)^k ]& (3)\\[2ex]

&=& \sum\limits_{k=0}^m  \binom{n}{k}[(m+1-k)^{n}(-1)^k +(k)(m+1-k)^{n-1}(-1)^k+(n-m)(m-k)^{n-1}(-1)^k ]& (4)\\[2ex]

&=& \sum\limits_{k=0}^m  \binom{n}{k}[(m+1-k)^{n}(-1)^k +(m+1-k)^{n}\frac{k}{m+1-k}(-1)^k+(n-m)(m-k)^{n-1}(-1)^k ]& (5)\\[2ex]

&=& \sum\limits_{k=0}^m  (\binom{n}{k}+\binom{n}{k-1})(m+1-k)^{n}(-1)^k - \sum\limits_{k=0}^m \binom{n}{k}(\frac{k}{n+1-k}-\frac{k}{m+1-k})(m+1-k)^n (-1)^k + \sum\limits_{k=0}^m \binom{n}{k}(n-m)(m-k)^{n-1}(-1)^k& (6)\\[2ex]

&=& \sum\limits_{k=0}^m  \binom{n+1}{k}(m+1-k)^{n}(-1)^k - \sum\limits_{k=0}^m \binom{n}{k}(\frac{k(m-n)}{(n+1-k)(m+1-k)})(m+1-k)^n (-1)^k + \sum\limits_{k=0}^m \binom{n}{k}(n-m)(m-k)^{n-1}(-1)^k& (7)\\[2ex]

&=& \sum\limits_{k=0}^m  \binom{n+1}{k}(m+1-k)^{n}(-1)^k - \sum\limits_{k=0}^m \binom{n}{k}(m-n)(\frac{k}{(n+1-k)})(m+1-k)^{n-1} (-1)^k + \sum\limits_{k=0}^m \binom{n}{k}(n-m)(m-k)^{n-1}(-1)^k& (8)\\[2ex]

&=& \sum\limits_{k=0}^m  \binom{n+1}{k}(m+1-k)^{n}(-1)^k - [\sum\limits_{k=0}^m \binom{n}{k-1}(m-n)(m+1-k)^{n-1} (-1)^k + \sum\limits_{k=1}^{m+1} \binom{n}{k-1}(n-m)(m-k+1)^{n-1}(-1)^k]& (9)\\[2ex]

&=& \sum\limits_{k=0}^m  \binom{n+1}{k}(m+1-k)^{n}(-1)^k - [\sum\limits_{k=0}^m \binom{n}{k-1}(m-n)(m+1-k)^{n-1} (-1)^k - \sum\limits_{k=1}^{m+1} \binom{n}{k-1}(m-n)(m+1-k)^{n-1}(-1)^k]& (10)\\[2ex]

&=& \sum\limits_{k=0}^m  \binom{n+1}{k}(m+1-k)^{n}(-1)^k - \sum\limits_{k\in{\{0,m+1\}}} \binom{n}{k-1}(m-n)(m+1-k)^{n-1} (-1)^k & (11)\\[2ex]

&=& \sum\limits_{k=0}^m  \binom{n+1}{k}(m+1-k)^{n}(-1)^k & (12)


\end{array}
$$

给一下解释：

$(1 \dots 6)$：不断的构造相同的形式，然后再化简。

$(7)$：观察到 $\dbinom{n}{k-1} = \dfrac{k}{n+1-k} \dbinom{n}{k}$。

$(8)$：$\dbinom{n+1}{k} = \dbinom{n}{k} + \dbinom{n}{k-1}$ 这是组合数通向公式。

$(9)$：尝试将后面两个和式构造成一样的。

$(11)$：观察到 $1\le k \le m$ 都是可以抵消的。

$(12)$：观察到 $k=0$ 时 $\dbinom{n}{k-1}$ 没有意义，当 $k=m+1$ 时 $(m+1-k)^n=0$，于是后面都没有贡献。 

证毕。
