### [P4075 [SDOI2016] 模式字符串](https://www.luogu.com.cn/problem/P4075)
dirty work 题。$\\$
考虑点分治，钦定重心 $R$ 的字符算入结尾的那一段字符串。那么只需要求出对于 $R$ 为根的子树中可以成为 $S$ 的开头和 $S$ 的结尾的点集，然后直接扫一遍即可。现在考虑如何求出成为 $S$ 的前后缀。那么直接哈希即可。代码由于 dirty work 过于抽象。$\mathcal O(n \log n)$。
```cpp
int n, m; ll res;
char w[N], s[N];
vector<int> e[N];
int sz[N], mx[N], R;
bool st[N];
struct dat {
	int L, x; 
};
vector<dat> info, cur;
ull ha[N], hb[N], pw[N];

void findroot(int id, int f, int tot) {
	mx[id] = 0; sz[id] = 1; 
	for (int it : e[id]) {
		if (it == f || st[it]) continue ;
		findroot(it, id, tot); sz[id] += sz[it];
		mx[id] = max(mx[id], sz[it]);
	} mx[id] = max(mx[id], tot - sz[id]);
	if (mx[id] < mx[R]) R = id;
}
inline ull get(int l, int r) { if (l > r) return 0; return ha[r] - ha[l - 1] * pw[r - l + 1]; }
void getinfo(int id, int f, ull p, int L, int flg) {
	if (!flg) p = (w[id] - 'a' + 1) * pw[L] + p;
	else p = p * 131 + w[id] - 'a' + 1;
	L ++ ; int cyc = L / m;
	if (!flg && p == hb[cyc] * pw[L % m] + ha[L % m]) {
		cur.push_back({L % m, 0}); info.push_back({L % m, 0});
	}
	if (flg && p == get(m - L % m + 1, m) * pw[cyc * m] + hb[cyc]) {
		cur.push_back({(m - L % m) % m + 1, 1}); info.push_back({(m - L % m) % m + 1, 1});
	}
	
	for (int it : e[id]) if (it != f && !st[it]) {
		getinfo(it, id, p, L, flg);
	}
}
void calc(vector<dat> c, int sgn) {
	static int buc[N];
	for (dat it : c) if (it.x == 1) buc[it.L] ++ ;
	for (dat it : c) if (it.x == 0) res += buc[it.L % m + 1] * sgn;
	for (dat it : c) if (it.x == 1) buc[it.L] -- ;
}
void divide(int id) {
	st[id] = 1;
	for (int it : e[id]) {
		if (st[it]) continue ;
		cur.clear();
		getinfo(it, id, 0, 0, 0);
		ull p = w[id] - 'a' + 1;
		getinfo(it, id, p, 1, 1);
		calc(cur, -1);
	} 
	if (w[id] == s[m]) info.push_back({m, 1});
	info.push_back({0, 0});
	calc(info, 1); info.clear();
	for (int it : e[id]) {
		if (st[it]) continue ;
		R = 0; findroot(it, id, sz[it]); divide(R);
	}
}

void mian() {
	scanf("%d%d", &n, &m);
	scanf("%s", w + 1); ha[0] = hb[0] = 0;
	memset(st, 0, sizeof st);
	for (int i = 1; i <= n; i ++ ) e[i].clear();
	for (int i = 0, u, v; i < n - 1; i ++ ) {
		scanf("%d%d", &u, &v);
		e[u].push_back(v), e[v].push_back(u);
	} scanf("%s", s + 1); pw[0] = 1;
	for (int i = 1; i <= n; i ++ ) pw[i] = pw[i - 1] * 131;
	for (int i = 1; i <= m; i ++ ) ha[i] = ha[i - 1] * 131 + (s[i] - 'a' + 1);
	for (int i = 1; i <= n / m; i ++ ) hb[i] = hb[i - 1] * pw[m] + ha[m];
	mx[0] = N; R = 0; res = 0; findroot(1, 0, n); divide(R);
	printf("%lld\n", res);
}
```
