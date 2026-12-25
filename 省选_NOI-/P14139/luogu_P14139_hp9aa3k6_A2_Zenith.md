UPD 1025：修正了一些笔误。

推式子。

第一个感觉是 $\frac{i^2}{n}$ 与 $\sqrt {ni}$ 存在着某种神秘的同构关系。

看到这两个下取整，很容易想到枚举 $\lfloor d \rfloor$ 的值。很快就会发现这样做不好做。这时我们联想到一个转化：$\lfloor t\rfloor = \sum\limits_{i \in \mathbb{N}^*}[i \le t]$。尝试根据这个性质推式子。

$$
\begin{aligned}
&\sum\limits_{i=1}^n\lfloor\frac{i^2}{n}\rfloor + \lfloor\sqrt{ni}\rfloor\\
=&\sum\limits_{i=1}^n\lfloor\frac{i^2}{n}\rfloor + \sum\limits_{i=1}^n\lfloor\sqrt{ni}\rfloor\\
=&\sum\limits_{i=1}^n\sum\limits_{d=1}^n[nd \le i^2] + \sum\limits_{i=1}^n\sum\limits_{d=1}^n[d^2 \le ni]\\
\end{aligned}
$$
 
注意，同构的性质在这里更加明显了。

$$
\begin{aligned}

=&\sum\limits_{i=1}^n\sum\limits_{d=1}^n[nd \le i^2] + \sum\limits_{i=1}^n\sum\limits_{d=1}^n[i^2 \le nd]\\

=&\sum\limits_{i=1}^n\sum\limits_{d=1}^n[nd \le i^2] + [i^2 \le nd]\\

=&\sum\limits_{i=1}^n\sum\limits_{d=1}^n1 + [i^2 = nd]\\
\end{aligned}
$$

我们把结论推了出来。然后 $i^2 = nd$ 的那一块相当于是 $1 \sim n$ 中有多少个完全平方数是 $n$ 的倍数。令 $m$ 为最小的正整数满足 $nm$ 是完全平方数。发现 $\sum\limits_{i=1}^n\sum\limits_{d=1}^n[i^2 = nd] = \sqrt \frac{n}{m}$。现在只需要求 $m$ 就好了。然后发现一个很不好的事情，就是 $n$ 是 $10^{18}$ 级别的，平方枚举质因子肯定寄了。但是我们发现，问题主要出现在那几个超大的质因子枚举不到，怎么办呢。我们将 $n$ 的质因子对 $m$ 的贡献分成两部分，一种是 $10^6$ 以下的质因子贡献的，一种是 $10^6$ 以上贡献的。$10^6$ 以下直接枚举所有 $10^6$ 以下的质数算。发现如果我们去掉了 $n$ 中所有 $10^6$ 及以下的质因子得到一个 $n'$，那 $n^\prime$ 剩下的质因子肯定都大于 $10^6$，发现 $n'$ 至多是两个这样的质因子的乘积。分讨：$n'=p$ 或 $n' = pq$ 或 $n' = p^2$，那 $n'$ 对 $m$ 的贡献就是 $n'$ 或 $1$，贡献是 $1$ 当且仅当 $n'$ 是完全平方数，这个是可以 $\mathcal{O}(1)$ 判的。

就做完了，复杂度 $\mathcal{O}(T \pi(\sqrt[3]V)) = \mathcal{O}(T \frac{\sqrt[3] V}{\log V})$。
