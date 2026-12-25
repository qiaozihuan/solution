首先，我们注意到方差 $\sigma(x)$ 的定义中包含了平方项和平均数的计算，这在模运算下会变得复杂。为了简化问题，我们可以先考虑方差的另一种形式，即

$$\sigma(x) = \frac{1}{n}\sum_{i=1}^{n}x_i^2 - \left(\frac{1}{n}\sum_{i=1}^{n}x_i\right)^2$$

这是因为

$$\sum_{i=1}^{n}(x_i - \bar{x})^2 = \sum_{i=1}^{n}x_i^2 - 2\bar{x}\sum_{i=1}^{n}x_i + n\bar{x}^2 = \sum_{i=1}^{n}x_i^2 - n\bar{x}^2$$

现在，我们定义 $A = \sum_{i=1}^{n}a_i^2$，$B = \sum_{i=1}^{n}b_i^2$，$C = \sum_{i=1}^{n}a_i$，$D = \sum_{i=1}^{n}b_i$，以及 $G(d)$ 为所有满足 $\gcd(a_i, b_j) = d$ 的 $(i, j)$ 对的数量。

对于每一个 $d$，我们考虑所有可能的 $c_i = \gcd(a_i, b_{p_i}) = d$ 的情况。这样的 $c_i$ 会出现 $G(d)$ 次，因此它们对方差的贡献是

$$\frac{G(d) \cdot d^2}{n} - \left(\frac{G(d) \cdot d}{n}\right)^2$$

由于我们需要对所有可能的 $p$ 求和，因此总的方差和为

$$\sum_{d=1}^{\max(a_i, b_i)} \left( \frac{G(d) \cdot d^2}{n} - \left(\frac{G(d) \cdot d}{n}\right)^2 \right)$$

注意到 $G(d)$ 可以通过预处理 $a_i$ 和 $b_i$ 的因子来快速计算。

现在，我们定义 $M = 10^9 + 7$，并注意到在模 $M$ 下，我们可以将上述公式重写为

$$\sum_{d=1}^{\max(a_i, b_i)} \left( \frac{G(d) \cdot d^2 \cdot (n - G(d))}{n^2} \right) \mod M$$

这是因为 $\left(\frac{G(d) \cdot d}{n}\right)^2 = \frac{G(d)^2 \cdot d^2}{n^2}$，而 $G(d) \cdot (n - G(d))$ 是 $G(d)$ 和 $n - G(d)$ 的配对数，这对应于 $c_i = d$ 和 $c_i \neq d$ 的情况。

最后，我们注意到 $n$ 在分母中，但我们可以预先计算 $n^{-1}$（即 $n$ 在模 $M$ 下的乘法逆元）来避免在模运算中除以 $n$。
