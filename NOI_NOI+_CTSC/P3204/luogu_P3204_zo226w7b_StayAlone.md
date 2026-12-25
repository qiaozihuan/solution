$f_{i, s}$ 表示，考虑前 $i$ 米都已经**有过**公交车经停，其中 $[i-p+1, i]$ 米的每一个站点上，**当前**是否停有公交车。

有较为显然的暴力代码：

```cpp
f[K][(1 << K) - 1] = 1;
rep1(i, K, n - 1) rep1(s, 0, (1 << P) - 1) {
	rep1(p, 0, P - 1) if ((s >> p) & 1) {
		int t = (s ^ (1 << p)) % (1 << P - 1);
		(f[i + 1][t << 1 | 1] += f[i][s]) %= mod;
	}
}
printf("%d", f[n][(1 << K) - 1]);
```

原理是：对于每个状态，想要扩展到下一米，一定要从中选一个公交车（即是 $1$ 的位置）放到最后。

那么这个东西加一个矩阵优化转移即可。

发现矩阵过大，一个显然的优化是只有二进制下 $1$ 的数量为 $k$ 的状态有用。因为公交车一定只有 $k$ 辆，而如果不足 $k$ 辆，丢掉的公交车就会因为距离限制无法向后移动，不合题意。

加上这个优化后，仍然过不了。发现对于 $f_i$，第 $i$ 米上的公交站点必定有公交车（注意状态的定义是前 $i$ 米都已经有过公交车）。那么就能通过这道题了。

```cpp
int n, K, P;
const int mod = 30031;
int sz, ep[1500], pe[130];

struct matrix {
	int a[130][130];
	
	il void init() {
		memset(a, 0, sizeof a);
	}
	
	il matrix operator * (const matrix &r) const {
		matrix ans; ans.init();
		rep1(k, 1, sz) rep1(i, 1, sz) rep1(j, 1, sz) (ans.a[i][j] += a[i][k] * r.a[k][j]) %= mod;
		return ans;
	}
} base, ans;

il bool legal(int x) {
	return __builtin_popcount(x) == K && x & 1;
}

int main() {
	read(n, K, P);
	rep1(i, 0, (1 << P) - 1) if (legal(i)) {
		ep[i] = ++sz; pe[sz] = i;
	}
	ans.a[ep[(1 << K) - 1]][1] = 1;
	rep1(s, 0, (1 << P) - 1) if (legal(s)) {
		rep1(p, 0, P - 1) if ((s >> p) & 1) {
			int t = (s ^ (1 << p)) & ((1 << P) - 1);
			t = t << 1 | 1;
			if (legal(t)) base.a[ep[s]][ep[t]] = 1;
		}
	} int t = n - K;
	while (t) {
		if (t & 1) ans = base * ans;
		base = base * base; t >>= 1;
	} printf("%d", ans.a[ep[(1 << K) - 1]][1]);
	rout;
}
```
