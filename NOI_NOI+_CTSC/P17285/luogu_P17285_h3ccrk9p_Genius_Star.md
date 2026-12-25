作为验题人，div1 只会这道题。

推式子没有任何思维含量，只需要推推推即可。

### 思路：

考虑 GF，容易列出式子：$F_0(z) = 1$，满足：

$$F_x(z) = (1 - z^2)(F_{x - 1}'(z)) + nz F_{x - 1}(z)$$

问题是求 $[z^k]F_m(z)$；考虑 $F_i$ 的二元指数生成函数，令：

$$G(x, z) = \sum_{i = 0}^{+\infty} F_i(z) \frac{x^i}{i!}$$

分别对 $x$ 和 $z$ 求偏导：

$$\begin{aligned} G_x &= \frac{\partial}{\partial x}  \sum_{i = 0}^{+\infty} F_i(z) \frac{x^i}{i!} \\ &= \sum_{i = 0}^{+\infty} F_i(z) \frac{\frac{\partial}{\partial x} x^i}{i!} \\ &= \sum_{i = 1}^{+\infty} F_i(z) \frac{x^{i - 1}}{(i - 1)!} \\ &= \sum_{i = 0}^{+\infty} F_{i + 1}(z) \frac{x^i}{i!}\end{aligned} $$

$$\begin{aligned} G_z &= \frac{\partial}{\partial z} \sum_{i = 0}^{+\infty} F_i(z) \frac{x^i}{i!} \\ &= \sum_{i = 0}^{+\infty} F'_i(z) \frac{x^i}{i!}\end{aligned}$$

然后根据之前的递推式带入 $G_x$：

$$\begin{aligned} G_x &= \sum_{i = 0}^{+\infty} \left((1 - z^2)(F_i'(z)) + nz F_i(z)\right) \frac{x^i}{i!} \\ &= (1 - z^2) \sum_{i = 0}^{+\infty} F_i'(z) \frac{x^i}{i!} + nz \sum_{i = 0}^{+\infty} F_i(z) \frac{x^i}{i!} \\ &= (1 - z^2) G_z + nz G\end{aligned}$$

得到偏微分方程 $G_x = (1 - z^2) G_z + nzG$，解一下可以得到：

$$G(x, z) = (\cosh x + z \sinh x)^n$$

而 $\cosh x = \frac{e^x + e^{-x}}{2}, \sinh x = \frac{e^x - e^{-x}}{2}$，则 $\cosh x + z \sinh x = \frac{1 + z}{2} e^x + \frac{1 - z}{2} e^{-x}$，于是：

$$G(x, z) = (\frac{1 + z}{2} e^x + \frac{1 - z}{2} e^{-x})^n$$

二项式定理暴力展开得到：

$$G(x, z) = \sum_{i = 0}^n \binom{n}{i} \left(\frac{1 + z}{2}\right)^i \left( \frac{1 - z}{2} \right)^{n - i} e^{(2i - n)x}$$

显然：

$$e^{(2i - n)x} = \sum_{j = 0}^{+\infty} (2i - n)^j \frac{x^j}{j!}$$

带入得到：

$$G(x, z) = \sum_{j = 0}^{+\infty} \frac{x^j}{j!}  \sum_{i = 0}^n (2i - n)^j \binom{n}{i} \left(\frac{1 + z}{2}\right)^i \left( \frac{1 - z}{2} \right)^{n - i}$$

于是：

$$F_m(z) = \sum_{i = 0}^n (2i - n)^m \binom{n}{i} \left(\frac{1 + z}{2}\right)^i \left( \frac{1 - z}{2} \right)^{n - i}$$

于是答案就只要快速对每个 $i$ 求 $[z^k]\left(\frac{1 + z}{2}\right)^i \left( \frac{1 - z}{2} \right)^{n - i}$，这步在官方题解里有线性做法，这就不阐述了。

时间复杂度为 $O(n)$。
