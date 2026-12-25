先将每个数除掉它所有的平方因子，那么乘起来是完全平方数当且仅当这两个数相等。因此把所有相等的数放到一块进行考虑。

定义不合法数对即相等的一对数。

考虑一块一块进行 dp，然后容斥。设 $f_{i, j}$ 表示顺次放置完前 $i$ 块，钦定有 $j$ 对不合法数对的方案数。

转移时，需要计算一个长度为 $x$ 的连通块，贡献钦定 $y$ 对不合法数对的方案数。需要注意的是，由于后面容斥时会乘上阶乘的系数，因此在这里，类似如下几种方案是**不被区分**的。

```
1 2 | 3 | 4 5
1 2 | 4 5 | 3
4 5 | 1 2 | 3
4 5 | 3 | 1 2
3 | 1 2 | 4 5
3 | 4 5 | 1 2
```

方案数可以这样考虑：这个问题等价于将 $x$ 个数分成 $x-y$ 个**连续的部分**。

- 可以联系刚才的例子考虑。上面的问题就是为长度为 $5$ 的连通块，钦定 $2$ 对不合法数对的方案数，等价于将 $5$ 个数分成 $5-2=3$ 个部分。

那么先从 $x$ 个位置中选出 $x-y$ 个位置定为头部，那么剩下的位置分别有 $x-y,x-y+1,x-y+2,\cdots,x-1$ 个位置选择。也就是说，方案数为 $g_{x,y}=C_{x}^{x-y}\times \dfrac{(x-1)!}{(x-y-1)!}$。

记总共有 $m$ 块，第 $i$ 块有 $c_i$ 个位置。那么 $f_{i, j}=\sum_{k=0}^{j} f_{i - 1,k}\times g_{c_i,j - k}$。

可以发现，若将“绑在一起”的每一块看做一个整体，那么若钦定了 $i$ 对不合法数对，则有 $n-i$ 个整体可以进行排列。

- “绑在一起”是指在将块内元素分成多个部分时，被分在一起的数。

故答案为：$\sum_{i=0}^{n-1} (-1)^i\times (n-i)!\times f_{m,i}$。

------------

我走的弯路：计算 $g_{x,y}$ 时，考虑隔板法，从 $x-1$ 个间隙中选择 $x-y-1$ 个，然后将所有数进行排列，错误地认为 $g_{x,y}=C_{x-1}^{x-y-1}\times x!$。这个错误其实很显然，就是上面的例子，会把每种方案都算一遍，而实际上只能算一遍。

时间复杂度 $\mathcal O(n^3)$。

[AC record](https://www.luogu.com.cn/record/125757047)

```cpp
int n, m, c[310], C[310][310]; map <int, int> cnt;
const int mod = 1e9 + 7;
ll ans, f[310][310], fac[310], inv[310];

il int get(int i, int j) {
	if (i <= j) return 0;
	return C[i][j] * fac[i - 1] % mod * inv[i - j - 1] % mod;
}

il int qpow(ll a, int b) {
	ll ans = 1;
	while (b) {
		if (b & 1) (ans *= a) %= mod;
		(a *= a) %= mod; b >>= 1;
	} return ans;
}

int main() {
	read(n);
	rep1(i, 0, n) C[i][0] = 1;
	rep1(i, 1, n) rep1(j, 1, i) C[i][j] = (C[i - 1][j] + C[i - 1][j - 1]) % mod;
	rep1(i, 1, n) {
		int x = read();
		rep1(j, 2, sqrt(x)) if (x % j == 0) {
			int t = j * j;
			while (x % t == 0) x /= t;
		} ++cnt[x];
	}
	for (auto v : cnt) c[++m] = v.snd;
	fac[0] = 1;
	rep1(i, 1, n) fac[i] = fac[i - 1] * i % mod;
	rep1(i, 0, n) inv[i] = qpow(fac[i], mod - 2);
	f[0][0] = 1; int s = 0;
	rep1(i, 1, m) {
		s += c[i];
		rep1(j, 0, s - 1) {
			rep1(k, 0, j) (f[i][j] += f[i - 1][k] * get(c[i], j - k)) %= mod;
		}
	}
	rep1(j, 0, n - 1) (ans += (j & 1 ? -1 : 1) * f[m][j] * fac[n - j]) %= mod;
	printf("%lld", (ans + mod) % mod);
	rout;
}
