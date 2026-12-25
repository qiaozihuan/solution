写出 $f_i$ 的普通生成函数：
$$
\sum_{j=1}^nf_jx^j=\sum_{j=1}^nx^j\sum_{i=1}^n a_i^k=\sum_{i=1}^n\frac 1{1-a_ix}
$$

考虑通分，并用分治算出分子和分母

设左区间的分式为 $\frac{P(x)}{Q(x)}$，右区间的分式为 $\frac{R(x)}{S(x)}$，那么合并后的分式就是：
$$
\frac{P(x)S(x)+Q(x)R(x)}{S(x)Q(x)}
$$

每次分治需要 6 次 DFT。

---

但是还有一种常数更小的做法。

考虑这样一个问题，求：
$$
\sum_{i=1}^nix^i
$$

的封闭形式。

$$
\begin{aligned}
\sum_{i=1}^nix^i&=x\sum_{i=0}^{n-1}(i+1)x^i \\
&=x\sum_{i=0}^{n-1}(x^{i+1})' \\
&=x\left(\sum_{i=0}^{n-1}x^{i+1}\right)' \\
&=x\left(\frac{1-x^n}{1-x}\right)' \\
&=\frac{(nx-n-1)x^{n+1}+x}{(x-1)^2}
\end{aligned}
$$

这种做法的本质就是将原式改一下，使得其积分好求，上面的过程就是注意到 $\int(i+1)x^i\text dx=x^{i+1}+C$ 也就是 $(x^{i+1})'=(i+1)x^i$。

我们再来考虑原来的问题，我们注意到：
$$
(\ln(1-a_ix))'=\frac{-a_i}{1-a_ix}
$$

显然原式可以通过变形转化为求这样的东西：
$$
\sum_{i=1}^n\frac{-a_i}{1-a_ix}
$$

只需要求出这个式子的封闭形式即可。用上面的技巧：
$$
\begin{aligned}
\sum_{i=1}^n\frac{-a_i}{1-a_ix}&=\sum_{i=1}^n(\ln(1-a_ix))' \\
&=\left(\sum_{i=1}^n\ln(1-a_ix)\right)' \\
&=\left(\ln\left(\prod_{i=1}^n(1-a_ix)\right)\right)'
\end{aligned}
$$

同样分治乘即可，但是每次分治只需要 3 次 DFT，常数显著提高。
