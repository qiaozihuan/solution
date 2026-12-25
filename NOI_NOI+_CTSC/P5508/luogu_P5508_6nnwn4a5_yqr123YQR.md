### 分析
首先，区间向区间的连边可以用线段树优化建图，现在只需要考虑怎么将二类边加入。

显式连边不太行，考虑在 Dijkstra 取出堆顶时与二类边所得最小值比较。这时我们需要：
- 维护一次函数
- 支持删去单点的贡献

于是，我们可以在李超树上各结点维护计入贡献的最左 / 右编号，每次以 tag 所记线段在此两点取值更新最小值，与堆顶比较，在标记一个点 $i$ 取出过后，插入 $y=\mid x-i\mid v_i+{dis}_i$。

时间复杂度 $\Omicron(n\log^2n+m\log n\log(m\log n))$。
### 代码
```cpp
//...
constexpr int maxn = 50005, N = maxn * 10;
int n, m, idx, vis[N], a[maxn], pre[N];
ll dist[N];
std::vector<pii> g[N];
void link(int u, int v, int w) {g[u].push_back({v, w});}
struct segment_tree {//1:in 0:out
	int id[maxn << 2];
	void build(int k, int sl, int sr, int mode)
	{
		if(sl == sr) return void(id[k] = sl);
		id[k] = ++idx;
		int mid = sl + sr >> 1;
		build(k << 1, sl, mid, mode), build(k << 1 | 1, mid + 1, sr, mode);
		if(mode) ::link(id[k], id[k << 1], 0), ::link(id[k], id[k << 1 | 1], 0);
		else ::link(id[k << 1], id[k], 0), ::link(id[k << 1 | 1], id[k], 0);
	}
	void link(int k, int sl, int sr, int ql, int qr, int dot, int mode, int val)
	{
		if(ql <= sl && sr <= qr) return void(mode? ::link(dot, id[k], val): ::link(id[k], dot, val));
		int mid = sl + sr >> 1;
		if(ql <= mid) link(k << 1, sl, mid, ql, qr, dot, mode, val);
		if(qr > mid) link(k << 1 | 1, mid + 1, sr, ql, qr, dot, mode, val);
	}
}in, out;
struct node {
	int pos;
	ll dis;
	friend bool operator < (const node &a, const node &b) {return a.dis > b.dis;}
};
std::priority_queue<node> q;
template<typename t, typename T = t> void chmin(t &a, T b) {if(a > b) a = b;}
struct line {
	ll k, b;
}s[maxn << 1];
ll f(int idx, int x) {return s[idx].k * x + s[idx].b;}
struct lctree {
	static constexpr int maxn = ::maxn << 1;
	int rt, cnt, tag[maxn], l[maxn], r[maxn];
	std::pair<pli, int> val[maxn];
	std::set<int> s[maxn];
	lctree() {val[0] = {{1e18, 0}, 0};}
	int newnode(int sl, int sr)
	{
		std::set<int> &p = s[++cnt];
		for(int i = sl; i <= sr; i++) p.insert(i);
		return cnt;
	}
	void pushup(int k)
	{
		val[k] = min(val[l[k]], val[r[k]]);
		if(s[k].size()) chmin(val[k], {pli{f(tag[k], *s[k].begin()), *s[k].begin()}, tag[k]}),
			chmin(val[k], {pli{f(tag[k], *s[k].rbegin()), *s[k].rbegin()}, tag[k]});
	}
	void modify(int &k, int sl, int sr, int p)
	{
		if(!k) k = newnode(sl, sr);
		int mid = sl + sr >> 1;
		if(f(tag[k], mid) > f(p, mid)) std::swap(tag[k], p);
		if(sl == sr) goto end;
		if(f(tag[k], sl) > f(p, sl)) modify(l[k], sl, mid, p);
		if(f(tag[k], sr) > f(p, sr)) modify(r[k], mid + 1, sr, p);
		end:
		pushup(k);
	}
	void insert(int &k, int sl, int sr, int ql, int qr, int p)
	{
		if(ql <= sl && sr <= qr) return modify(k, sl, sr, p);
		int mid = sl + sr >> 1;
		if(ql <= mid) insert(l[k], sl, mid, ql, qr, p);
		if(qr > mid) insert(r[k], mid + 1, sr, ql, qr, p);
		pushup(k);
	}
	
	std::pair<pli, int> query() {return val[rt];}
	void erase(int &k, int sl, int sr, int q)
	{
		if(!k) k = newnode(sl, sr);
		s[k].erase(q);
		int mid = sl + sr >> 1;
		if(sl == sr) goto end;
		q <= mid? erase(l[k], sl, mid, q): erase(r[k], mid + 1, sr, q);
		end:
		pushup(k);
	}
}tree;
void dijkstra()
{
	dist[1] = 0;
	q.push({1, 0});
	while(q.size() || tree.query().second)
	{
		auto p = tree.query();
		int t = p.first.second, mode = 0;
		if(q.size() && q.top().dis < p.first.first) t = q.top().pos, q.pop();
		else chmin(dist[t], p.first.first), mode = 1;
		if(vis[t]) continue;
		// printf("t:%d\n", t);
		if(t <= n) tree.erase(tree.rt, 1, n, t);
		if(mode == 1) pre[t] = p.second >> 1;
		vis[t] = 1;
		if(t <= n && a[t])
		{
			s[t << 1] = {-a[t], (ll) t * a[t] + dist[t]};
			s[t << 1 | 1] = {a[t], (ll) -t * a[t] + dist[t]};
			tree.insert(tree.rt, 1, n, 1, t, t << 1);
			tree.insert(tree.rt, 1, n, t, n, t << 1 | 1);
		}
		for(auto [to, val] : g[t]) if(dist[to] > dist[t] + val)
			dist[to] = dist[t] + val, q.push({to, dist[to]}), pre[to] = t;
		// puts("finish");
		// if(t == 3) for(auto [pos, dis] : q.c) printf("[%d,%lld]\n", pos, dis);
	}
}
int main()
{
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	s[0].b = 1e18, memset(dist, 0x3f, sizeof dist);
	read(n, m), idx = n;
	in.build(1, 1, n, 1), out.build(1, 1, n, 0);
	for(int i = 1; i <= n; i++) read(a[i]);
	for(int i = 1, sl, sr, tl, tr, w; i <= m; i++)
	{
		read(sl, sr, tl, tr, w);
		out.link(1, 1, n, sl, sr, ++idx, 0, 0);
		in.link(1, 1, n, tl, tr, idx, 1, w);
	}
	dijkstra();
	if(dist[n] > 1e18) return puts("-1"), 0;
	printf("%lld\n", dist[n]);
	std::vector<int> p;
	for(int i = n; i; i = pre[i]) if(i <= n) p.push_back(i);
	printf("%llu\n", p.size());
	for(int i = p.size() - 1; i >= 0; i--) printf("%d ", p[i]);
	return 0;
}
```
