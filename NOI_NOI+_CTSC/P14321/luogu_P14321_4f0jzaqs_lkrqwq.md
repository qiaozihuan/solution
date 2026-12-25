upd: 修复了两处 typo。

将军！

注意到操作 $1$ 不改变奇偶性，操作 $2$ 是在对奇偶性做反转。

考虑这样的策略：先做操作 $2$ 让数列内数的奇偶性相等，然后对于每个数进行操作 $1$ 操作到最大值即可。

设 $a_i = p_i \bmod 2$，枚举最终的奇偶性 $v$，设 $f_i$ 为 $i$ 和 $i + 1$ 被操作次数的奇偶性，那么对于所有 $1 \le i \le n$ 都应有：

$$
a_i \oplus f_i \oplus f_{i-1} = v \Rightarrow f_i = f_{i - 1} \oplus (v \oplus a_i) \Rightarrow f_i = \left(\bigoplus_{j = 1}^i a_j\right) \oplus [(i \bmod 2) \cdot v].
$$

操作 $2$ 的次数就是 $\displaystyle \sum_{i = 1} ^ {n - 1} f_i = \sum_{i = 1} ^ {n - 1} \left(\bigoplus_{j = 1}^i a_j\right) \oplus ((i \bmod 2) \cdot v)$。

然后你发现一个结论：

> **结论 1** 对于 $n \equiv 1 \pmod{4}$ 只能取 $v = 1$，$n \equiv 3 \pmod{4}$ 只能取 $v = 0$。

证明很简单。首先，每次 $2$ 操作只会让 $a_i$ 中 $1$ 的个数 $\pm 2$ 或不变，这说明当 $a_i$ 中 $1$ 的个数为奇数时我们只能变全 $1$，否则变全 $0$。当 $n \equiv 1 \pmod{4}$ 时有 $\displaystyle\frac{n + 1}{2} \equiv 1 \pmod{2}$，所以只能全变 $1$，那么 $v = 1$；当 $n \equiv 3 \pmod{4}$ 时有 $\displaystyle\frac{n + 1}{2} \equiv 0 \pmod{2}$，所以只能全变 $0$，那么 $v = 0$。

考虑咋求和呢？记 $\displaystyle k = \frac{n + 1}{2}$，考虑枚举 $a_i$，只要让它的和等于排列中奇数的数量就行了，那么有：

$$
k!(n-k)!\sum_{\sum a_i = k}\left( \sum_{i = 1} ^ {n - 1} \left(\bigoplus_{j = 1}^i a_j\right) \oplus ((i \bmod 2) \cdot v)\right).
$$

当我们确定了 $a$ 的时候，值为 $1$ 的位置和值为 $0$ 的位置可以任意重排，所以会产生上面的系数。

接着记 $\displaystyle f(n) = \sum_{\sum a_i = k}\left( \sum_{i = 1} ^ {n - 1} \left(\bigoplus_{j = 1}^i a_j\right) \oplus ((i \bmod 2) \cdot v)\right), g(i) = \bigoplus_{j = 1}^i a_j$，那么有：

$$
\begin{aligned}
f(n) &= \sum_{\sum a_i = k}\left( \sum_{i = 1} ^ {n - 1} g(i) \oplus ((i \bmod 2) \cdot v)\right)  \\
&= \sum_{i = 1} ^ {n - 1} \sum_{\sum a_i = k}[g(i) \equiv ((i \bmod 2) \cdot v) \oplus 1 \pmod{2}].
\end{aligned}
$$

$g(i)$ 为 $1$ 当且仅当 $1 \sim i$ 前缀中 $a_j = 1$ 的个数为奇数，为 $0$ 同理。那么考虑记 $f_0(i)$ 和 $f_1(i)$ 为让 $g(i) = 0 / 1$ 的方案数，有：

$$
f_0(i) = \sum_{0 \le j \le i, j \equiv 0 \pmod{2}} \binom{i}{j}\binom{n - i}{k - j} \\
f_1(i) = \sum_{0 \le j \le i, j \equiv 1 \pmod{2}}\binom{i}{j}\binom{n - i}{k - j}.
$$

令 $\displaystyle t_i = \sum_{j = 0} ^ i (-1)^j \binom{i}{j}\binom{n - i}{k - j}$，则可以转换为：

$$
f_0(i) = \frac{1}{2}\left[\binom{n}{k} + t_i\right], f_1(i) = \frac{1}{2}\left[\binom{n}{k} - t_i\right].
$$

考虑将 $t_i$写成生成函数的形式就是 $\displaystyle[x^k]((1 - x)^i(1 + x)^{n - i}) = [x^k]\left(\left(\frac{1 - x}{1 + x}\right)^i(1 + x)^{n}\right)$。那么 $f(n)$ 就是：

$$
\sum_{i = 1} ^ {n - 1} \frac{1}{2}\left[\binom{n}{k} + c_i t_i\right] = 
\frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}\sum_{i = 1} ^ {n - 1} c_it_i.
$$

其中，

$$
c_i =
\begin{cases}
-1, & v = 0\\
(-1)^{i + 1}, & v = 1.
\end{cases}
$$

根据结论 1，$v$ 取到 $0$ 当且仅当 $n \equiv 3 \pmod{4}$，那么有：

$$
\begin{aligned}
f(n) &= \frac{n - 1}{2} \binom{n}{k} - \frac{1}{2}\sum_{i = 1} ^ {n - 1} t_i \\
&= \frac{n - 1}{2} \binom{n}{k} - \frac{1}{2}[x^k](1 + x)^n\sum_{i = 1} ^ {n - 1} \left(\frac{1 - x}{1 + x}\right)^i (\text{set } a \gets \frac{1 - x}{1 + x}) \\
&= \frac{n - 1}{2} \binom{n}{k} - \frac{1}{2}[x^k](1 + x)^n\frac{a - a^n}{1 - a} \\

&= \frac{n - 1}{2} \binom{n}{k} - \frac{1}{2}[x^k](1 + x)^n\left(\frac{\dfrac{1 - x}{1 + x}}{1 - \dfrac{1 - x}{1 + x}} - \frac{\left(\dfrac{1 - x}{1 + x}\right)^n}{1 - \dfrac{1 - x}{1 + x}}\right) \\
&= \frac{n - 1}{2} \binom{n}{k} - \frac{1}{2}[x^k](1 + x)^n\left(\left(\frac{1}{2x} - \frac{1}{2}\right) - \frac{(1 - x)^n}{2x(1 + x)^{n - 1}}\right) \\
&= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}\left([x^k]\frac{(1 + x)^ n}{2} - [x^k]\frac{(1 + x)^n}{2x} + [x^k]\frac{(1-x)^n(1+x)}{2x}\right) \\
&= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}\left(\frac{1}{2}\left(\binom{n}{k} - \binom{n}{k + 1}\right) + \frac{1}{2}\left((-1)^{k + 1}\binom{n}{k + 1} + (-1)^k \binom{n}{k}\right)\right) \left(= \frac{1}{2}\left(\binom{n}{k} - \binom{n}{k + 1}\right) \text{because } k \text{ is even}\right) \\
&= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}\left(\binom{n}{k} - \binom{n}{k + 1}\right) \\
&= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2} \cdot\frac{1}{k + 1}\binom{2k}{k}.
\end{aligned}
$$

你发现这里可以直接求了，但是我们想要一个更简单的封闭形式，则答案就是：

$$
\begin{aligned}
f(n) \cdot k!(n-k)! &= n! \cdot \frac{n - 1}{2} + \frac{1}{2} \cdot \frac{1}{k + 1}\binom{2k}{k} \cdot k!(n-k)! \\
&= (2k - 1)! \cdot \frac{2k - 2}{2} + \frac{1}{2} \cdot \frac{1}{k + 1}\binom{2k}{k} \cdot k!(k-1)! \\
&= (2k - 1)! (k-1) + \frac{1}{k+1}(2k - 1)! \\
&= (2k - 1)! \cdot \frac{k^2}{k + 1} \\
&= n! \cdot \frac{(n+1)^2}{2n+6}.
\end{aligned}
$$

$v$ 取到 $1$ 当且仅当 $n \equiv 1 \pmod{4}$，那么有：

$$
\begin{aligned}
f(n) &= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}\sum_{i = 1} ^ {n - 1} (-1)^{i + 1}t_i \\
&= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}[x^k](1 + x)^n\sum_{i = 1} ^ {n - 1} (-1)^{i + 1}\left(\frac{1 - x}{1 + x}\right)^i (\text{set } a \gets \frac{1 - x}{1 + x}) \\
&= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}[x^k](1 + x)^n\left(\frac{a}{1 + a} - \frac{a(-a)^{n - 1}}{1 + a}\right) \\
&= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}[x^k](1 + x)^n\left(\frac{\dfrac{1-x}{1+x}}{1 + \dfrac{1-x}{1+x}} - \frac{\dfrac{1-x}{1+x}\left(-\dfrac{1-x}{1+x}\right)^{n - 1}}{1 + \dfrac{1-x}{1+x}}\right) \\
&= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}[x^k](1 + x)^n\left(\frac{1-x}{2} - \frac{(1-x)^n(1+x)}{2(1+x)^n}\right) \\
&= \frac{n - 1}{2} \binom{n}{k} + \frac{1}{2}[x^k]\frac{1}{2}\left((1 + x)^n(1-x) - (1-x)^n(1+x)\right) \\
&= \frac{n - 1}{2} \binom{n}{k} + 0 \left(\binom{n}{k} - \binom{n}{k - 1} = 0 \text{ when } k = \frac{n + 1}{2}\right).
\end{aligned}
$$

则答案为 $\displaystyle \frac{n - 1}{2} \binom{n}{k} k!(n-k)! = n! \cdot \frac{n - 1}{2}$。

综上，答案为：

$$
\begin{cases}
n! \cdot \dfrac{n - 1}{2}, & n \equiv 1 \pmod{4}\\
n! \cdot \dfrac{(n+1)^2}{2n+6}, & n \equiv 3 \pmod{4}.
\end{cases}
$$
