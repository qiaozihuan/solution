摘自 [OI 中的数学基础](https://www.luogu.com.cn/article/bhxqoy6g)第 13&14 章。

## 13.1 第二类 Stirling 数

**第二类 Stirling 数** $S(n,k)$ 表示将 $n$ 个不同元素分为 $k$ 个互不区分的非空**子集**的方案数。

### 13.1.2 通项公式

$$
S(n,k)=\sum_{i=0}^{k} \dfrac{(-1)^{k-i} i^n}{i!(k-i)!}
$$

#### 证明

发现这个东西长的像二项式反演的式子，故设将 $n$ 个不同元素划分到 $i$ 个不同**可空**集合的方案数为 $g_i$，将 $n$ 个不同元素划分到 $i$ 个不同**非空**集合的方案数为 $g_i$。由乘法原理易得
$$
g_i=i^n
$$
枚举选出多少个元素 $j$，则
$$
g_i=\sum_{j=0}^{i} C_i^j f_j
$$
这是二项式反演的标准形式。由二项式反演
$$
\begin{aligned}
f_i&=\sum_{j=0}^{i} (-1)^{i-j} C_i^j g_j\\
&=\sum_{j=0}^{i} (-1)^{i-j} C_i^j j^n\\
&=\sum_{j=0}^{i} \dfrac{i!(-1)^{i-j}j^n}{j!(i-j)!}
\end{aligned}
$$
得到了 $f_i$ 的通项公式。因为 $S(n,i)$ 中的子集互不区分，所以 $f_i$ 在 $S(n,i)$ 的基础上作了全排列，即 $f_i=i! \times S(n,i)$，所以
$$
S(n,k)=\dfrac{f_k}{k!}=\sum_{i=0}^{k} \dfrac{(-1)^{k-i} i^n}{i!(k-i)!}
$$

## 14. Bell 数

**Bell 数** $B_n$ 表示大小为 $n$ 的集合的划分方法数，参见 [A000110](https://oeis.org/A000110)。例如，对于集合 $\{1,2,3\}$，有 $5$ 种划分方法：

```
{1},{2},{3}
{1,2},{3}
{1,3},{2}
{1},{2,3}
{1,2,3}
```

所以 $B_3=5$。

枚举划分成 $k$ 个非空集合，则每种情况的方案数为第二类 Stirling 数 $S(n,k)$。于是：

$$
B_n=\sum_{k=0}^n S(n,k)
$$

这表明：Bell 数 $B_n$ 就是第 $n$ 行第二类 Stirling 数的和。

### [P5748 集合划分计数](https://www.luogu.com.cn/problem/P5748)

$O(n)$ 求 Bell 数的板子。观察数据范围，严格 $O(Tn)$ 的算法可以通过本题。推式子：
$$
\begin{aligned}
B_n&=\sum_{i=0}^n S(n,i) \\
&=\sum_{i=0}^{n} \sum_{j=0}^{i} \dfrac{(-1)^{j} (i-j)^n}{j!(i-j)!}\\
&=\sum_{i=0}^{n} \dfrac{(-1)^j}{j!} \sum_{j=0}^{i} \dfrac{(i-j)^n}{(i-j)!}\\
&=\sum_{j=0}^{n} \dfrac{(-1)^j}{j!} \sum_{i=j}^{n} \dfrac{(i-j)^n}{(i-j)!}\\
&=\sum_{j=0}^{n} \dfrac{(-1)^j}{j!} \sum_{i=0}^{n-j} \dfrac{i^n}{i!}
\end{aligned}
$$
内层循环预处理前缀和即可。至此可以做到 $O(Tn \log n)$，瓶颈在快速幂。

注意到 $i^n$ 是积性函数，线性筛预处理 $i^n$ 可以做到 $O(n)$。于是我们得到了单个 Bell 数的 $O(n)$ 求法。 

```cpp
const int N = 1e5 + 5;
int n;
mint fac[N], ifac[N], pw[N], pre[N];
bitset<N> isprime;
vector<int> prime;

void prework() {
	fac[0] = ifac[0] = 1;
	for (int i = 1; i < N; i++) fac[i] = fac[i - 1] * i, ifac[i] = ~fac[i];
	isprime.set(), isprime[0] = isprime[1] = 0;
	for (int i = 2; i < N; i++) {  
		if (!isprime[i]) continue;
		prime.emplace_back(i);
		for (int j = i << 1; j < N; j += i) isprime[j] = 0;
	}
}
void solve() {
	pw[0] = 0, pw[1] = 1;
	for (int i = 2; i <= n; i++) {
		if (isprime[i]) pw[i] = mint(i).pow(n);
		for (int j : prime) {
			if (1LL * i * j > n || j > i) break;
			pw[i * j] = pw[i] * pw[j];
			if (i % j == 0) break;
		}
	}
}

void _main() {
	cin >> n;
	solve();
	for (int i = 1; i <= n; i++) pre[i] = pre[i - 1] + pw[i] * ifac[i];
	mint res = 0;
	for (int j = 0; j <= n; j++) {
		if (j & 1) res -= pre[n - j] * ifac[j];
		else res += pre[n - j] * ifac[j];
	} cout << res << '\n';
}
```
