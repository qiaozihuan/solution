注意到最终的答案如果 $x$ 的位数固定，那么就是一个关于 $x$ 的出现次数的多项式，那么显然前缀和之后也是一个多项式，那么我们只需要求出 $\mathcal{O}(n \log n)$ 个点的点值就可以插值算答案了。

考虑怎么算出答案。

首先有一个朴素的 $\mathcal{O}(n^2)$ 的 dp 就是你记 $f_{i}$ 表示 $[1,i]$ 的所有情况的答案，然后转移的时候我们直接枚举上一个 $? \rightarrow \times$ 的位置在哪里就好了。

然后考虑怎么优化，注意到贡献可以写成一个类似于 $f_j \times \frac{s_j-s_i}{10^i}$ 的形式，那么我们直接维护 $f_js_j$ 的和还有 $f_j$ 的和就做完了。

时间复杂度 $\mathcal{O}(n^2 \log n)$。

参考代码：

```cpp
const int N = 4010;
const int M = 1e5 + 10;
const i64 P = 1e9 + 7;
int n, cnt;
i64 l, r, pw[N], pw10[M], ipw10[M], sum[N], val[N], pt[N];
char s[N];

i64 qpow(i64 a, i64 b) {
	i64 ret = 1;
	for (; b; b >>= 1) {
		if (b & 1)
			ret = ret * a % P;
		a = a * a % P;
	}
	return ret;
}

void mod(i64 &x, i64 y) {
	x += y;
	if (x >= P)
		x -= P;
}

i64 calc(int len, i64 val) {
	for (int i = 0; i <= n + 1; i ++)
		pw[i] = sum[i] = 0;
	val %= P;
	for (int i = n - 1; i >= 1; i --) {
		if (isdigit(s[i + 1]))
			pw[i] = pw[i + 1] + 1;
		else
			pw[i] = pw[i + 1] + len;
	}
	for (int i = n; i >= 1; i --) {
		sum[i] = sum[i + 1];
		if (s[i] == '?')
			mod(sum[i], pw10[pw[i]] * val % P);
		else
			mod(sum[i], pw10[pw[i]] * (s[i] - '0') % P);
	}
	i64 sumf = 1, sumfs = sum[1];
	for (int i = 1; i <= n; i ++) if (s[i] == '?') {
		i64 fval = (sumfs - sum[i] * sumf % P + P) % P * ipw10[pw[i - 1]] % P;
		mod(sumf, fval);
		mod(sumfs, fval * sum[i + 1] % P);
	}
	return sumfs;
}

i64 lagrange(i64 x, int d) {
	i64 ret = 0;
	for (int i = 1; i <= d; i ++) {
		i64 top = 1, bot = 1;
		for (int j = 1; j <= d; j ++)
			if (i != j)
				top = (x % P - pt[j] % P + P) % P * top % P,
				bot = (pt[i] % P - pt[j] % P + P) % P * bot % P;
		mod(ret, top * qpow(bot, P - 2) % P * val[i] % P);
	}
	return ret;
}

void solve() {
	cin >> (s + 1) >> l >> r;
	n = strlen(s + 1);
	for (int i = 1; i <= n; i ++)
		cnt += (s[i] == '?');
	cnt = (cnt + 1) / 2 + 2;
	pw10[0] = 1;
	for (int i = 1; i <= 40 * n; i ++)
		pw10[i] = pw10[i - 1] * 10 % P;
	for (int i = 0; i <= 40 * n; i ++)
		ipw10[i] = qpow(pw10[i], P - 2);
	i64 ans = 0;
	for (i64 L = 0, R, len = 10, i = 1; i <= 18; i ++, len = len * 10, L = R + 1) {
		R = len - 1;
		if (R < l || r < L)
			continue;
		for (i64 j = L; j <= L + cnt - 1; j ++) {
			pt[j - L + 1] = j;
			val[j - L + 1] = calc(i, j);
			mod(val[j - L + 1], val[j - L]);
		}
		i64 cl = max(L, l), cr = min(R, r);
		mod(ans, lagrange(cr, cnt));
		if (cl - 1 >= L)
			mod(ans, P - lagrange(cl - 1, cnt));
	}
	cout << ans << "\n";
}
```
