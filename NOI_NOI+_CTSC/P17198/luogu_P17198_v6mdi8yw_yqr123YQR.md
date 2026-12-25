神金做法。

首先可以假装 A 不会走向右的跳板，B 不会走向左的跳板。

将二人位置 $(x,y)$ 扔到平面上，则二人不走跳板能走到 $(x,y)$ 及其右下方的所有点。而且可以发现，利用跳板跳一次后，其能走到的位置依旧形如 $(x',y')$ 及其右下方所有点。所以只需记录从初始位置用跳板拓展后的顶点就能判断了。

又因为这个顶点与其在 $y=x+1$ 这条直线的投影线段一一对应，记录该区间 $[l,r]$ 即可。其实际意义为 Alice 能走到的位置区间。

设当前区间 $[l,r]$，跳板 $p\to p'$，若 $p>p'$，只有 $l\leqslant p\leqslant r$ 时才能使用该跳板，将区间拓展为 $[\min(l,p'),r]$；若 $p<p'$，只有 $l\leqslant p-1\leqslant r$ 时才能使用该跳板，将区间拓展为 $[l,\max(r,p'-1)]$。暴力模拟该过程就是 $O(nq)$ 的了。

令 $a_i$ 表示以 $i$ 为右端点的向左跳板最左能到哪，$b_i$ 表示以 $i$ 为左端点的向右跳板最右能到哪（没有就设为 $i$，$a_i$ 同理），则 $[l,r]$ 不能拓展即为 $l\leqslant\min_{i=l}^ra_i,r\geqslant\max_{i=l}^rb_i$。我们称之为“稳定的”。

“稳定”区间的交、并若仍为区间，则必定“稳定”。借此可以说明，区间 $[l,r]$ 最终拓展到的区间恰为包含 $[l,r]$ 的最小“稳定”区间，也是 $\forall l\leqslant i\leqslant r,[i,i]$ 能拓展到的区间的并。

问题化为求包含某单点的最小“稳定”区间。由上述结论，点 $i$ 处答案可由 $[a_i,b_i]$ 中的点的答案拼起来，连边后求出每个点能到的最小 / 大点即可。利用线段树优化建图能做到单 $\log$。

::::info[Code]
```cpp
template<typename t, typename T = t> void chmax(t &a, const T &b) {if(a < b) a = b;}
template<typename t, typename T = t> void chmin(t &a, const T &b) {if(a > b) a = b;}
constexpr int maxn = 2e5 + 5;
int n, m, q, idx, le[maxn], ri[maxn];
int cnt, scccnt, dfn[maxn << 1], low[maxn << 1], vl[maxn << 1], vr[maxn << 1], scc[maxn << 1];
bool instk[maxn << 1];
stack<int> stk;
vector<int> g[maxn << 1], pos[maxn << 1];
struct seg {
	int id[maxn << 2];
	void build(int k, int sl, int sr)
	{
		if(sl == sr) return void(id[k] = sl);
		id[k] = ++idx;
		int mid = sl + sr >> 1;
		build(k << 1, sl, mid), build(k << 1 | 1, mid + 1, sr);
		g[id[k]].push_back(id[k << 1]);
		g[id[k]].push_back(id[k << 1 | 1]);
	}
	void link(int k, int sl, int sr, int ql, int qr, int fr)
	{
		if(ql <= sl && sr <= qr) return g[fr].push_back(id[k]);
		int mid = sl + sr >> 1;
		if(ql <= mid) link(k << 1, sl, mid, ql, qr, fr);
		if(qr > mid) link(k << 1 | 1, mid + 1, sr, ql, qr, fr);
	}
}tree;
void tarjan(int k)
{
	dfn[k] = low[k] = ++cnt;
	stk.push(k), instk[k] = 1;
	for(int i : g[k])
		if(!dfn[i]) tarjan(i), chmin(low[k], low[i]);
		else if(instk[i]) chmin(low[k], dfn[i]);
	if(low[k] == dfn[k])
	{
		int t;
		++scccnt;
		vl[scccnt] = maxn, vr[scccnt] = 0;
		do {
			scc[t = stk.top()] = scccnt, stk.pop();
			pos[scccnt].push_back(t), instk[t] = 0;
			if(t <= n) chmin(vl[scccnt], t), chmax(vr[scccnt], t);
		} while(t != k);
	}
}
int stl[18][maxn], str[18][maxn];
int qryl(int a, int b)
{
	int t = __lg(b - a + 1);
	return min(stl[t][a], stl[t][b - (1 << t) + 1]);
}
int qryr(int a, int b)
{
	int t = __lg(b - a + 1);
	return max(str[t][a], str[t][b - (1 << t) + 1]);
}
int main()
{
	read(n, m);
	for(int i = 1; i <= n; i++) le[i] = ri[i] = i;
	for(int i = 1, x, y; i <= m; i++)
	{
		read(x, y);
		if(x < y) chmax(ri[x - 1], y - 1);
		else chmin(le[x], y);
	}
	idx = --n, tree.build(1, 1, n);
	for(int i = 1; i <= n; i++) tree.link(1, 1, n, le[i], ri[i], i);
	for(int i = 1; i <= idx; i++) if(!dfn[i]) tarjan(i);
	for(int i = 1; i <= scccnt; i++)
		for(int j : pos[i]) for(int k : g[j])
			chmin(vl[i], vl[scc[k]]), chmax(vr[i], vr[scc[k]]);
	for(int i = 1; i <= n; i++) stl[0][i] = vl[scc[i]], str[0][i] = vr[scc[i]];
	for(int i = 1; i < 18; i++) for(int j = 1; j + (1 << i) - 1 <= n; j++)
		stl[i][j] = min(stl[i - 1][j], stl[i - 1][j + (1 << i - 1)]),
		str[i][j] = max(str[i - 1][j], str[i - 1][j + (1 << i - 1)]);
	read(q);
	for(int i = 1, a, b, c, d; i <= q; i++)
	{
		read(a, b, c, d), --b, --d;
		int na = qryl(a, b), nb = qryr(a, b);
		puts(na <= c && d <= nb? "YES": "NO");
	}
	return 0;
}
```
::::
