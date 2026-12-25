模板题。建议评绿。

首先先求一遍最小生成树。分别计算树边和非树边的答案：

  * 非树边 $(u,v)$：最小生成树上 $(u,v)$ 两点间的路径最大值。
  * 树边 $(u,v)$：如果这条边太大，则会被非树边替换掉。则可以知道答案为覆盖这条边的最小边权的非树边。（一条非树边 $(x,y)$ 能覆盖最小生成树上 $x,y$ 间的所有点）

然后想怎么维护怎么维护即可。最大点跑了 992ms，啥情况？

```cpp
#include <bits/stdc++.h>
using namespace std;

//#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 5e5 + 5;

int n, m, p[N], vis[N], sz[N], son[N], fat[N], dfn[N], idx, top[N], id[N], dep[N];
vector<PII> G[N];

struct edge {
  int u, v, w, id;
}ed[N], ed2[N];

int find(int x) {
  if (p[x] != x) p[x] = find(p[x]);
  return p[x];
}

struct fio{
	#define isdigit(x) (x >= '0' && x <= '9')
	char buf[1 << 20], *p1, pbuf[1 << 20], *p2, *pp;
	fio() : p1(buf), p2(buf), pp(pbuf){}
	~fio(){fwrite(pbuf, 1, pp - pbuf, stdout);}
	inline char gc(){return p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) ? EOF : *p1 ++;}
	inline void pc(const char &c){if (pp - pbuf == 1 << 20) fwrite(pbuf, 1, 1 << 20, stdout), pp = pbuf;*pp ++ = c;}
	inline bool blank(char ch){return ch == ' ' || ch == '\n' || ch == '\r' || ch == '\t';}
	template <class T> inline void read(T &x){
		long double tmp = 1;bool sign = 0;char ch = gc();x = 0;
		for (;!isdigit(ch);ch = gc()) if (ch == '-') sign = 1;
		for (;isdigit(ch);ch = gc()) x = x * 10 + (ch - '0');
		if (ch == '.') for (ch = gc();isdigit(ch);ch = gc()) tmp /= 10.0, x += tmp * (ch - '0');
		if (sign) x = -x;
	}
	inline void read(char *s){
    	char ch = gc();for (;blank(ch);ch = gc());
    	for (;!blank(ch);ch = gc()) *s ++ = ch;*s = 0;
    }
    inline void read(char &c){for (c = gc();blank(c);c = gc());}
	template <class T> inline void write(T x){
		if (x < 0) x = -x, pc('-');int sta[30];int top = 0;
		do sta[top ++] = x % 10, x /= 10;while (x);
		while (top) pc(sta[-- top] + '0');
	}
}io;

struct tt {
  struct edge {
    int l, r, maxn, lazy;
  }tree[N * 4];
  
  void push_up(int p) {
    tree[p].maxn = max(tree[p << 1].maxn, tree[p << 1 | 1].maxn);
  }
  
  void push_down(int p) {
    if (tree[p].lazy) {
      tree[p << 1].lazy = max(tree[p << 1].lazy, tree[p].lazy);
      tree[p << 1 | 1].lazy = max(tree[p << 1 | 1].lazy, tree[p].lazy);
      tree[p << 1].maxn = max(tree[p << 1].maxn, tree[p].lazy);
      tree[p << 1 | 1].maxn = max(tree[p << 1 | 1].maxn, tree[p].lazy);
      tree[p].lazy = 0;
    }
  }
  
  void build(int p, int l, int r) {
    tree[p].l = l, tree[p].r = r;
    if (l == r) return;
    int mid = (l + r) >> 1;
    build(p << 1, l, mid);
    build(p << 1 | 1, mid + 1, r);
  }
  
  void modify(int p, int l, int r, int v) {
    if (l <= tree[p].l && tree[p].r <= r) {
      tree[p].lazy = max(tree[p].lazy, v);
      tree[p].maxn = max(tree[p].maxn, v);
      return;
    }
    push_down(p); int mid = (tree[p].l + tree[p].r) >> 1;
    if (l <= mid) modify(p << 1, l, r, v);
    if (r > mid) modify(p << 1 | 1, l, r, v);
    push_up(p);
  }
  
  int query(int p, int l, int r) {
    if (l > r) return 0;
    if (l <= tree[p].l && tree[p].r <= r) return tree[p].maxn;
    push_down(p);
    int res = 0, mid = (tree[p].l + tree[p].r) >> 1;
    if (l <= mid) res = max(res, query(p << 1, l, r));
    if (r > mid) res = max(res, query(p << 1 | 1, l, r));
    return res; 
  }
}tr2;

struct tt2 {
  struct edge {
    int l, r, maxn, lazy;
  }tree[N * 4];
  
  void push_up(int p) {
    tree[p].maxn = min(tree[p << 1].maxn, tree[p << 1 | 1].maxn);
  }
  
  void push_down(int p) {
    if (tree[p].lazy != 1e9) {
      tree[p << 1].lazy = min(tree[p << 1].lazy, tree[p].lazy);
      tree[p << 1 | 1].lazy = min(tree[p << 1 | 1].lazy, tree[p].lazy);
      tree[p << 1].maxn = min(tree[p << 1].maxn, tree[p].lazy);
      tree[p << 1 | 1].maxn = min(tree[p << 1 | 1].maxn, tree[p].lazy);
      tree[p].lazy = 1e9;
    }
  }
  
  void build(int p, int l, int r) {
    tree[p].l = l, tree[p].r = r; tree[p].maxn = 1e9; tree[p].lazy = 1e9;
    if (l == r) return;
    int mid = (l + r) >> 1;
    build(p << 1, l, mid);
    build(p << 1 | 1, mid + 1, r);
  }
  
  void modify(int p, int l, int r, int v) {
    if (l <= tree[p].l && tree[p].r <= r) {
      tree[p].lazy = min(tree[p].lazy, v);
      tree[p].maxn = min(tree[p].maxn, v);
      return;
    }
    push_down(p); int mid = (tree[p].l + tree[p].r) >> 1;
    if (l <= mid) modify(p << 1, l, r, v);
    if (r > mid) modify(p << 1 | 1, l, r, v);
    push_up(p);
  }
  
  void modify2(int p, int x, int v) {
    if (tree[p].l == tree[p].r) {
      tree[p].maxn = v;
      return;
    }
    push_down(p); int mid = (tree[p].l + tree[p].r) >> 1;
    if (x <= mid) modify2(p << 1, x, v);
    if (x > mid) modify2(p << 1 | 1, x, v);
    push_up(p);
  }
  
  int query(int p, int l, int r) {
    if (l > r) return 1e9;
    if (l <= tree[p].l && tree[p].r <= r) return tree[p].maxn;
    push_down(p);
    int res = 1e9, mid = (tree[p].l + tree[p].r) >> 1;
    if (l <= mid) res = min(res, query(p << 1, l, r));
    if (r > mid) res = min(res, query(p << 1 | 1, l, r));
    return res; 
  }
}tr1;

void dfs(int u, int fa, int depth) {
  sz[u] = 1; fat[u] = fa; dep[u] = depth;
  for (auto e : G[u]) {
    int v = e.first;
    if (v == fa) continue;
    dfs(v, u, depth + 1);
    sz[u] += sz[v];
    if (sz[son[u]] < sz[v]) son[u] = v;
  }
}

void calc(int u, int fa, int t) {
  dfn[u] = ++idx; top[u] = t; id[idx] = u;
  if (!son[u]) return;
  calc(son[u], u, t);
  for (auto e : G[u]) {
    int v = e.first;
    if (v == fa || v == son[u]) continue;
    calc(v, u, v);
  }
}

int get_lca(int u, int v) {
  while (top[u] != top[v]) {
    if (dep[top[u]] > dep[top[v]]) u = fat[top[u]];
    else v = fat[top[v]]; 
  }
  if (dep[u] < dep[v]) return u;
  return v;
}

void modify_path(int u, int v, int w) {
  while (top[u] != top[v]) {
    if (dep[top[u]] < dep[top[v]]) swap(u, v);
    tr1.modify(1, dfn[top[u]], dfn[u], w);
    u = fat[top[u]];
  }
  if (dep[u] < dep[v]) tr1.modify(1, dfn[u], dfn[v], w);
  else tr1.modify(1, dfn[v], dfn[u], w);
}

inline int query_path(int u, int v, int t) {
  t = dfn[t];
  int res = 0;
  while (top[u] != top[v]) {
    if (dep[top[u]] < dep[top[v]]) swap(u, v);
    if (dfn[top[u]] <= t && t <= dfn[u]) res = max(res, max(tr2.query(1, dfn[top[u]], t - 1), tr2.query(1, t + 1, dfn[u])));
    else res = max(res, tr2.query(1, dfn[top[u]], dfn[u]));
    u = fat[top[u]];
  }
  if (dep[u] < dep[v]) {
    if (dfn[u] <= t && t <= dfn[v]) res = max(res, max(tr2.query(1, dfn[u], t - 1), tr2.query(1, t + 1, dfn[v])));
    else res = max(res, tr2.query(1, dfn[u], dfn[v]));
  }
  else {
    if (dfn[v] <= t && t <= dfn[u]) res = max(res, max(tr2.query(1, dfn[v], t - 1), tr2.query(1, t + 1, dfn[u])));
    else res = max(res, tr2.query(1, dfn[v], dfn[u]));
  }
  return res;
}

void wr(int x) {
  if (x < 0) putchar('-'), x =-x;
  if (x > 9) wr(x / 10);
  putchar(x % 10 + '0');
}

signed main() {
//  freopen("P14545_15.in", "r", stdin);
//  freopen("P14545_15.ans", "w", stdout);
  io.read(n); io.read(m);
  _for(i, 1, m) io.read(ed[i].u), io.read(ed[i].v), io.read(ed[i].w), ed2[i] = ed[i], ed[i].id = i;
  sort(ed + 1, ed + m + 1, [](edge x, edge y) { return x.w < y.w; });
  _for(i, 1, n) p[i] = i;
  _for(i, 1, m) {
    int fx = find(ed[i].u), fy = find(ed[i].v);
    if (fx != fy) {
      vis[ed[i].id] = 1;
      p[fx] = fy;
      G[ed[i].u].push_back({ed[i].v, ed[i].w});
      G[ed[i].v].push_back({ed[i].u, ed[i].w});
//      cout << ed[i].u << ' ' << ed[i].v << endl;
    }
  }
//  puts("www");
  dfs(1, 0, 1); 
  calc(1, 0, 1);
  tr2.build(1, 1, n); tr1.build(1, 1, n);
  _for(i, 1, m) {
    if (vis[i]) {
      if (dep[ed2[i].u] < dep[ed2[i].v]) tr2.modify(1, dfn[ed2[i].v], dfn[ed2[i].v], ed2[i].w);
      else tr2.modify(1, dfn[ed2[i].u], dfn[ed2[i].u], ed2[i].w);
    }
    else {
      int t = get_lca(ed2[i].u, ed2[i].v); 
      int tmp = tr1.query(1, dfn[t], dfn[t]);
      modify_path(ed2[i].u, ed2[i].v, ed2[i].w);
      tr1.modify2(1, dfn[t], tmp);
    }
  }
  _for(i, 1, m) {
    if (!vis[i]) {
      int t = get_lca(ed2[i].u, ed2[i].v); 
      wr(query_path(ed2[i].u, ed2[i].v, t)); 
      putchar('\n');
    }
    else {
      if (dep[ed2[i].u] < dep[ed2[i].v]) wr(tr1.query(1, dfn[ed2[i].v], dfn[ed2[i].v])), putchar('\n');
      else wr(tr1.query(1, dfn[ed2[i].u], dfn[ed2[i].u])), putchar('\n');
    }
  }
}
```
