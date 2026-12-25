看到取模，考虑阈值分治。将 $k>B$ 的询问按照深度离线，暴力修改同余的点，使用树链剖分暴力跳就可以保证时间复杂度，为 $\mathcal O(\frac{qn}{B})$。

对于 $k$ 较小的部分，考虑对不同的 $k$ 分别处理，维护 $1\sim x$ 的路径上能实际减少的颜色数。一个颜色在 $x$ 处能被实际减少，当且仅当该颜色的所有出现位置都在 $1\sim x$ 的链上，且深度对 $k$ 同余。可以发现，某个位置能对子树内的、与 $x$ 点深度同余的某前缀贡献。将询问挂到树上，只需要差分一下，对于模 $k$ 的每个剩余系，在 dfs 的过程中使用标记维护即可，退出子树时删除标记。时间复杂度 $\mathcal O(nB+q)$。

有点抽象，可以看看代码。理论上 $B$ 取 $\sqrt q$ 最优，然而实际表现不尽人意。查看最优解发现神秘分治方式，效率提升很大。

[AC record](https://www.luogu.com.cn/record/216482528)

```cpp
int n, m, a[MAXN], opt[MAXN], X[MAXN], K[MAXN], cnt[MAXN], lstd[MAXN], lst[MAXN], _col[MAXN], nxt[MAXN], val[MAXN];
int stp, dep[MAXN], hson[MAXN], dfn[MAXN], to[MAXN], siz[MAXN], pa[MAXN], top[MAXN];
vector <int> delt, lnk[MAXN], dot[MAXN], qu1[MAXN], qu2[MAXN], qu3[MAXN];
ll tsum[MAXN];

il void add(const int &x, const int &y) {
	lnk[x].eb(y); lnk[y].eb(x);
}

il void dfs1(int x, int p) {
	dot[dep[x] = dep[pa[x] = p] + 1].eb(x); siz[x] = 1;
	for (auto v : lnk[x]) if (v ^ p) dfs1(v, x), siz[x] += siz[v], siz[v] > siz[hson[x]] && (hson[x] = v);
}

il void dfs2(int x, int t) {
	top[x] = t; to[dfn[x] = ++stp] = x;
	if (hson[x]) dfs2(hson[x], t);
	for (auto v : lnk[x]) if (v ^ pa[x] && v ^ hson[x]) dfs2(v, v);
}

il int kth_pa(int x, int k) {
	if (k >= dep[x]) return 0;
	while (k >= dep[x] - dep[top[x]] + 1) k -= dep[x] - dep[top[x]] + 1, x = pa[top[x]];
	return to[dfn[x] - k];
}

il bool isson(int x, int v) {
    return dfn[x] <= dfn[v] && dfn[v] < dfn[x] + siz[x];
}

const int B = 80;
int tag[MAXN << 1], now[B], _k;
il void dfs(int x, int p) {
    int ql = -1, qr = -1, g = dep[x] % _k; now[g] += tag[dep[x]];
    if (lstd[a[x]] > dep[x] && val[x] % _k == 0) {
        ql = dep[x], qr = dep[nxt[x]]; qr = ((qr - ql - 1) / _k + 1) * _k + ql;
        ++now[g]; --tag[qr];
    } int ans = _col[dep[x]] - now[g];
    while (qu3[x].size()) opt[qu3[x].back()] = ans, qu3[x].pop_back();
    for (auto v : lnk[x]) if (v ^ p) dfs(v, x);
    if (~ql) --now[g], ++tag[qr];
    now[g] -= tag[dep[x]];
}

int main() {
	read(n, m); rer(i, 1, n, a);
	rep1(i, 2, n) add(read(), read());
	dfs1(1, 0); dfs2(1, 1); int col = 0;
    rep1(i, 0, 1e5) lstd[i] = n + 1;
	rep1(i, 1, m) read(X[i], K[i]), tsum[K[i]] += dep[X[i]] / K[i] + 1;
    rep1(i, 1, m) {
        if (tsum[K[i]] <= 8e5) qu1[dep[X[i]]].eb(i);
        else qu2[K[i]].eb(i);
    }
	rep1(i, 1, n) {
		for (auto v : dot[i]) {
            int q = a[v];
            if (!cnt[q]++) ++col;
            if (lst[q] && lstd[q] > n && !isson(lst[q], v)) lstd[q] = i;
            if (lst[q]) val[v] = __gcd(val[lst[q]], dep[v] - dep[lst[q]]);
            nxt[lst[q]] = v; lst[q] = v;
        } _col[i] = col;
		for (auto id : qu1[i]) {
			int _col = col, x = X[id], k = K[id];
			while (x) _col -= !--cnt[a[x]], delt.eb(a[x]), x = kth_pa(x, k);
			opt[id] = _col;
			while (delt.size()) ++cnt[delt.back()], delt.pop_back();
		}
	} dep[0] = *max_element(dep + 1, dep + 1 + n) + 1;
    rep1(k, 1, n) if (qu2[k].size()) {
        for (auto v : qu2[k]) qu3[X[v]].eb(v);
        _k = k; dfs(1, 0);
    }
	rep1(i, 1, m) printf("%d\n", opt[i]);
	return 0;
}
```
