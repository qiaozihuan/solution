### [P11822 [湖北省选模拟 2025] 团队分组 / divide](https://www.luogu.com.cn/problem/P11822)
### Solution
首先 $\mathcal O(n^2)$ 是简单的，考虑字典序从大到小确定 $a$，但这个做法看似不可优化。注意到若两次选了同一个区间 $[l,r)$，那么 $l$ 前面的区间一定是与之前一样的，可以记忆化。下面证明本做法时间复杂度为 $\mathcal O(n \sqrt n \log n)$。$\\$
设阈值 $B$，$p$ 选择的区间为 $[l,p)$，长度为 $L$。$\\$
- $L \ge B$，则最多遍历 $\frac{n}{B}$ 个**不交**区间，所以总复杂度 $\mathcal O(\frac{n^2}{B})$。
- $L < B$，则记忆化，一共 $\mathcal O(nB)$ 个状态，所以是 $\mathcal O(nB)$ 的。

取 $B = \sqrt n$，加上二分的复杂度，则 $\mathcal O(n \sqrt n \log n)$。
```cpp
int n, w[N];
LL s[N];
pii val[N][B];

LL sum(int l, int r) {
	if (!l) return s[r];
	return s[r] - s[l - 1];
}
pii solve(int p, int lst) {
	if (p == 0) return {0, 0};
	int l = lower_bound(s, s + p, 2 * s[p - 1] - s[lst - 1]) - s;
	int L = p - l; if (L < B && val[p][L].fi) return val[p][L];
	pii st = solve(l, p); st = {st.fi + 1, st.se + 1LL * (st.fi + 1) * p};
	if (L < B) return val[p][L] = st; 
	return st;
}

int main() {
	freopen("divide.in", "r", stdin); freopen("divide.out", "w", stdout);
	rd(n);
	for (int i = 1; i <= n; i ++ ) rd(w[i]);
	s[0] = 1e11;
	for (int i = 1; i <= n; i ++ ) {
		s[i] = s[i - 1] + w[i];
		if (i < B) val[i][i] = {1, i};
	}
	for (int i = 1; i <= n; i ++ ) {
		pii st = solve(i, i + 1);
		printf("%lld ", (st.se + 1LL * (st.fi + 1) * (i + 1)));
	}
	return 0;
}
```
