一血持有者题解。

---

显然 $n=a b^2$ 的分解唯一，**其中** $a$ **无平方因子**，即 $\mu^2(a) = 1$。

考虑枚举 $a$。然后考虑 $b$ 的取值范围，由 $a b^2 \le n$，有 $b \le \displaystyle{\left\lfloor \sqrt{\frac{n}{a}} \right\rfloor}$。

设 $F(n) = \displaystyle{\sum\limits_{i = 1}^{n} f(i)}$，则：

$$
\begin{aligned}
F(n) &= \sum\limits_{a = 1}^{n} a \left\lfloor \sqrt{\frac{n}{a}} \right\rfloor \mu^2(a)\\
&= \sum\limits_{a = 1}^{n} a \left\lfloor \sqrt{\frac{n}{a}} \right\rfloor \sum\limits_{d^2 \mid a} \mu(d)\\
&= \sum\limits_{d = 1}^{\left\lfloor \sqrt{n} \right\rfloor} \mu(d) \sum\limits_{\substack{a = 1 \\ d^2 \mid a}}^{n} a \left\lfloor \sqrt{\frac{n}{a}} \right\rfloor\\
&= \sum\limits_{d = 1}^{\left\lfloor \sqrt{n} \right\rfloor} d^2 \mu(d) \sum\limits_{i = 1}^{\left\lfloor \frac{n}{d^2} \right\rfloor} i \left\lfloor \sqrt{\frac{n}{d^2 i}} \right\rfloor\\
&= \sum\limits_{d = 1}^{\left\lfloor \sqrt{n} \right\rfloor} d^2 \mu(d) \sum\limits_{i = 1}^{\left\lfloor \frac{n}{d^2} \right\rfloor} i \left\lfloor \sqrt{\frac{\left\lfloor \frac{n}{d^2} \right\rfloor}{i}} \right\rfloor.
\end{aligned}
$$

设 $D(n) = \displaystyle{\sum\limits_{i = 1}^{n} i \left\lfloor \sqrt{\frac{n}{i}} \right\rfloor}$。

则：

$$
\begin{aligned}
D(n) &= \sum\limits_{i = 1}^{n} i \sum\limits_{j = 1}^{\left\lfloor \sqrt{\frac{n}{i}} \right\rfloor} 1\\
&= \sum\limits_{i = 1}^{n} i \sum\limits_{j = 1}^{\left\lfloor \sqrt{n} \right\rfloor} [i j^2 \le n]\\
&= \sum\limits_{j = 1}^{\left\lfloor \sqrt{n} \right\rfloor} \sum\limits_{i = 1}^{n} [i j^2 \le n] \, i\\
&= \sum\limits_{j = 1}^{\left\lfloor \sqrt{n} \right\rfloor} \sum\limits_{i = 1}^{\left\lfloor \frac{n}{j^2} \right\rfloor} i\\
&= \sum\limits_{j = 1}^{\left\lfloor \sqrt{n} \right\rfloor} S \left( \left\lfloor \frac{n}{j^2} \right\rfloor \right).
\end{aligned}
$$

其中 $S(n) = \dfrac{n(n+1)}{2}$。

代入：

$$
\begin{aligned}
F(n) &= \sum\limits_{d = 1}^{\left\lfloor \sqrt{n} \right\rfloor} d^2 \mu(d) \sum\limits_{i = 1}^{\left\lfloor \frac{\sqrt{n}}{d} \right\rfloor} S \left( \left\lfloor \frac{n}{d^2 i^2} \right\rfloor \right)\\
&= \sum\limits_{d = 1}^{\left\lfloor \sqrt{n} \right\rfloor} d^2 \mu(d) \sum\limits_{\substack{\ell = 1 \\ d \mid \ell}}^{\left\lfloor \sqrt{n} \right\rfloor} S \left( \left\lfloor \frac{n}{\ell ^2} \right\rfloor \right)\\
&= \sum\limits_{\ell = 1}^{\left\lfloor \sqrt{n} \right\rfloor} \left( \sum\limits_{d \mid \ell} d^2 \mu(d) \right) S \left( \left\lfloor \frac{n}{\ell ^2} \right\rfloor \right).
\end{aligned}
$$

Dirichlet 前缀和预处理 $\displaystyle{\left( \sum\limits_{d \mid \ell} d^2 \mu(d) \right)}$，复杂度 $\mathcal{O}(\sqrt{n} \log \log n)$。

然后数论分块计算 $F(n)$ 即可，复杂度 $\mathcal{O} \left( n^{\frac{1}{3}} \right)$。

总复杂度 $\mathcal{O} \left( \sqrt{n} \log \log n +  q n^{\frac{1}{3}} \right)$。
