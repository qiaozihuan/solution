观察到如果 $p_i>p_{i+1}$ 就必定需要分开读；否则直接把 $p_{i+1}$ 跟在 $p_i$ 后面读一定不劣。

设 $f(k)$ 为钦定 $k$ 个 $>$ 的方案数，$g(k)$ 为恰好 $k$ 个 $>$ 的方案数，则：
$$
g(i)=\sum_{j=i}^{n}(-1)^{j-i}\binom{j}{i}\cdot f(j)
$$
考虑如何求 $f(k)$。钦定了 $k$ 个 $>$，即钦定了 $n-k$ 个下降子序列，因此考虑每个下降子序列的 $\text{EGF}$：
$$
\sum_{i=1}^\infty \frac{x^i}{i!}=e^x-1
$$
$n-k$ 个下降子序列的方案数即：
$$
[\frac{x^n}{n!}](e^x-1)^{n-k}
$$
根据二项式定理：
$$
(e^x-1)^m=\sum_{i=0}^m \binom{m}{i}e^{ix}\cdot(-1)^{m-i}
$$
因此:
$$
\begin{split}
[\frac{x^n}{n!}](e^x-1)^{n-x}=& [\frac{x^n}{n!}]\sum_{i=0}^{n-k}\binom{n-k}{i}e^{ix}\cdot(-1)^{n-k-i}\\
=& \sum_{i=0}^{n-k}(-1)^{n-k-i}\binom{n-k}{i}e^{ix}[\frac{x^n}{n!}]
\end{split}
$$
由于：
$$
e^{ix}=\sum_{j=0}^\infty \frac{(ix)^j}{j!}
$$
因此：
$$
f(k)=\sum_{i=0}^{n-k}(-1)^{n-k-i}\binom{n-k}{i}i^n
$$
二项式反演后：
$$
\begin{split}
g(k)=&\sum_{i=k}^{n}(-1)^{k-i}\binom{i}{k}
\left(\sum_{j=0}^{n-i}(-1)^{n-i-j}\binom{n-i}{j}j^n \right)\\
=&\sum_{i=k}^n\sum_{j=0}^{n-i}(-1)^{n-j}j^n\binom{i}{k}\binom{n-i}{j}
\end{split}
$$
内侧求和有个 $j^n$，考虑交换 $i,j$ 的顺序。
$$
\begin{split}
g(k)=&\sum_{j=0}^{n-k}(-1)^{n+k-j}j^n\sum_{i=k}^{n-j}\binom{i}{k}\binom{n-i}{j}
\end{split}
$$
考虑组合意义：
$$
\sum_{i=k}^{n-j}\binom{i}{k}\binom{n-i}{j}
$$
即在长度为 $n$ 的序列中枚举中间点 $i$，$[1,i]$ 选 $k$ 个，$(i,n]$ 选 $j$ 个的方案数，显然等价于 $n+1$ 个物品中选 $j+k+1$ 个。

故
$$
g(k)=\sum_{j=0}^{n-k}(-1)^{n+k-j}j^n\binom{n+1}{j+k+1}
$$
注意题目给的 $k$ 需要再 $-1$，因为没有 $>$ 时也要消耗一天。

:::info[Code]

```cpp
const int maxn = 2e5 + 5, N = 2e5 + 1; const ll mod = 1e9 + 7; 
int n, k; ll fact[maxn], invf[maxn], ans;

inline void madd(ll& x, const ll& y) { x+= y; (x >= mod) && (x-= mod); }
inline ll sgn(int x) { return (x & 1) ? mod - 1 : 1; }
inline ll qpow(ll x, ll y) { ll z = 1; for (; y; y>>= 1, x = x * x % mod) if (y & 1) z = z * x % mod; return z; }
inline ll comb(int x, int y) { if (y < 0 || y > x) return 0; if (y == 0 || y == x) return 1; return fact[x] * invf[x - y] % mod * invf[y] % mod; }

int main()
{
	read(n, k); --k;
	fact[0] = 1; rep(i, 1, N) fact[i] = fact[i - 1] * i % mod; 
	invf[N] = qpow(fact[N], mod - 2); fep(i, N, 1) invf[i - 1] = invf[i] * i % mod; 
	ll ter; 
	rep(j, 0, n - k)
	{
		ter = sgn(n + k - j) * qpow(j, n) % mod * comb(n + 1, j + k + 1) % mod; 
		madd(ans, ter); 
	}
	write(ans); pc(0xa); 
	return 0; 
}
```
