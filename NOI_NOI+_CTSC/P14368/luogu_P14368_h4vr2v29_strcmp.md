来一个讲题学到的逆天思路，基于算子法，来自 @pp_orange 老师。

观前提示：本文可能**符号非常不标准**，感受那股劲就行。

首先 $n$ 个数的排列有 $\le k$ 个上升的概率，跟 $n$ 个 $[0,\,1]$ 随机实变量有 $\le k$ 个上升的概率是一样的。

证明上可以考虑归纳法，这个归纳很简单，略过，感性理解也很显然。

本题是**欧拉数**（Eulerian Number）的最纯正模板题，而对于欧拉数的行前缀和，我们可以这样定义：

$$
SA(n,\,k) = n! \int_0^1 \int_0^1 \dots \int_0^1 [\sum_{i=1}^{n}x_i < k] d^nx
$$

中括号是艾弗森括号。

这个东西本质上就是在 $n$ 维单位超立方体里面均匀随机选取一个点，使得该点各维之和 $< k$。如果没有这个超立方体，那么这个问题的答案实际上是 $n$ 维单纯形体积，经典结论 $\dfrac{k^n}{n!}$。

问题是有了这个超立方体，我们做一些惊人的变换。

注意到 $\int_0^1 = \int_{0}^{+\infty} - \int_1^{+\infty}$，如下：

$$
\begin{aligned}
& SA(n,\,k) = n!\int_0^1 \int_0^1 \dots \int_0^1 [\sum_{i=1}^{n}x_i < k] d^nx \\
& = n! \left(\int_{0}^{+\infty} - \int_1^{+\infty}\right) \left(\int_{0}^{+\infty} - \int_1^{+\infty}\right) \dots \left(\int_{0}^{+\infty} - \int_1^{+\infty}\right) [\sum_{i=1}^{n}x_i < k] d^nx \\
\end{aligned}
$$

把这一坨二项式定理展开。

$$
\begin{aligned}
SA(n,\,k) = n! \sum_{i=0}^n \left((-1)^i\dbinom{n}{i}\left(\int_{0}^{+\infty}\right)^{n - i}\left(\int_{1}^{+\infty}\right)^{i} [\sum_{i=1}^{n}x_i < k] d^nx\right)
\end{aligned}
$$

对于 $\int_{1}^{+\infty}$ 的项来说，我们钦定其 $-1$，而 $< k$ 的概率也连带着变为 $< k - 1$ 的概率。总共有 $i$ 个这样的项（注意 $i \ge k$ 的时候合法面积为 $0$），所以：

$$
\begin{aligned}
& \left(\int_{0}^{+\infty}\right)^{n - i}\left(\int_{1}^{+\infty}\right)^{i} [\sum_{i=1}^{n}x_i < k] d^nx \\
& = \left(\int_{0}^{+\infty}\right)^n [\sum_{i=1}^{n}x_i < k - i] d^nx \\
& = \dfrac{(k - i)^n}{n!}
\end{aligned}
$$

所以：

$$
SA(n,\,k) = \sum_{i=0}^k (-1)^i\dbinom{n}{i} (k - i)^n
$$

答案为 $SA(n,\,k) - SA(n,\,k - 1)$，时间复杂度 $\Theta(n \log n)$，瓶颈在快速幂。

```cpp
inline ll ksm(ll a, ll b = mod - 2) { ll ls = 1; while (b) (b & 1) && (ls = ls * a % mod), a = a * a % mod, b >>= 1; return ls; }
int N, K; ll fc[maxn], iv[maxn];
inline ll C(int n, int m) { return fc[n] * iv[m] % mod * iv[n - m] % mod; }
inline ll SA(int n, int k) {
	ll ans = 0, w = 1;
	rep(i, 0, k) ans = (ans + w * C(n, i) % mod * ksm(k - i, n) % mod) % mod, w = mod - w;
	return ans;
}
int main() {
	scanf("%d%d", &N, &K); fc[0] = 1;
	rep(i, 1, N) fc[i] = fc[i - 1] * i % mod; iv[N] = ksm(fc[N]);
	per(i, N - 1, 0) iv[i] = iv[i + 1] * (i + 1) % mod;
	printf("%lld\n", (SA(N, K) - SA(N, K - 1) + mod) % mod);
	return 0;
}
```

这个做法好处就是式子非常好推，对于想要进一步了解的读者，可以看一看 AGC060D 题解区中 strapplE 的题解。
