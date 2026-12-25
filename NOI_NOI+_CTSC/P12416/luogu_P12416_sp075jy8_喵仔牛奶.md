## Solution

先将 $a$ 数组差分，$b$ 数组后缀和，然后翻转两个数组，问题变为：
> 求所有 $\sum ia_i=m$ 的方案的 $\sum a_ib_i$ 和。

考虑怎么数方案，方案的 GF 显然为：
$$F(x)=\prod_{i=1}^{n}\frac{1}{1-x^i}$$

这是 [P4389 付公主的背包](https://www.luogu.com.cn/problem/P4389)。

考虑算贡献，答案为：
$$\sum_{i=1}^{n}b_i\sum_{j\ge 1}j[x^{m-ij}]\left((1-x^i)F(x)\right)$$

复杂度 $\mathcal O(m\log m)$。我的 MTT 板子终于能派上用场了！！

:::info[code]
[提交记录](https://www.luogu.com.cn/record/234163606)。
```cpp
const int N = 1e6 + 5, mod = 1e9 + 7;
typedef mint<mod> MI;
typedef polynomial<MI, MTT> poly;
LL n, m; MI rs, a[N]; Comb<MI> C;
int main() {
	cin >> n >> m, C.init(m);
	REP(i, 1, n) cin >> a[i];
	reverse(a + 1, a + 1 + n);
	REP(i, 1, n) a[i] += a[i - 1];
	poly f(m + 1);
	REP(i, 1, n) REP(j, 1, m / i)
		f[i * j] += ivc(j);
	f = f.exp();
	REP(i, 1, n) REP(j, 1, m / i) {
		int x = m - i * j, y = x - i;
		MI w = (x < 0 ? 0 : f[x]) - (y < 0 ? 0 : f[y]);
		rs += w * a[i] * j;
	}
	cout << rs << '\n';
	return 0;
}
```
:::
