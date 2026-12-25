谁家小缝合怪。

看到连通之类可以想到建圆方树，那么询问的对象其实就是树上 $q$ 个圆点两两简单路径并上的那些点（不包括这 $q$ 个点本身）。考虑树剖加线段树，对于每个询问，把 $(d_1, d_2), (d_1, d_3), \dots, (d_1, d_q)$ 上的点打标，在线段树上统计全局答案（带标记点的和或最小值），再撤销标记。修改直接线段树单点修改即可。

有个细节是，询问时这样打标会包括这 $q$ 个点本身，所以在统计答案前，还需要将这些点的标记撤销。

具体见代码：

```cpp
#include <bits/stdc++.h>
#define an(i) (((i) & 1) ? ((i) + 1) : ((i) - 1))
using namespace std;

typedef long long ll;
const int N = 2e5 + 5;
const int M = 2e5 + 5;
const int INF = 0x3f3f3f3f;
struct edge{
	int v, nxt;
}e[M << 1];
int n, m, etot, ttt, D[N], w[N], head[N];
int top, num, tot, dfn[N], low[N], stk[N];
vector <int> T[N];

void link(int u, int v){
	e[++etot] = (edge){v, head[u]};
	head[u] = etot;
}
void tarjan(int u, int le){
	dfn[u] = low[u] = ++num;
	stk[++top] = u;
	for(int i = head[u]; i; i = e[i].nxt){
		if(i == an(le)) continue;
		int v = e[i].v;
		if(!dfn[v]){
			tarjan(v, i);
			low[u] = min(low[u], low[v]);
			if(low[v] >= dfn[u]){
				tot++;
				while(top && stk[top + 1] != v){
					T[n + tot].emplace_back(stk[top]);
					T[stk[top]].emplace_back(n + tot);
					top--;
				}
				T[n + tot].emplace_back(u);
				T[u].emplace_back(n + tot);
			}
		}
		else low[u] = min(low[u], dfn[v]);
	}
}

namespace TCP{ //树剖
	int num, fa[N], dep[N], siz[N], son[N], top[N], nw[N], dfn[N];
	void dfs1(int u, int f){
		fa[u] = f;
		dep[u] = dep[f] + 1;
		siz[u] = 1;
		for(int v : T[u]){
			if(v == f) continue;
			dfs1(v, u);
			siz[u] += siz[v];
			if(!son[u] || siz[son[u]] < siz[v]) son[u] = v;
		}
	}
	void dfs2(int u, int tp){
		top[u] = tp;
		dfn[u] = ++num;
		if(u <= n) nw[num] = w[u];
		if(son[u]) dfs2(son[u], tp);
		for(int v : T[u]){
			if(v == fa[u] || v == son[u]) continue;
			dfs2(v, v);
		}
	}
}

struct SGT{
	struct node{
		int l, r, omin, minn, tag;
		ll osum, sum;
		node(): tag(-1){}
	}t[N << 2];
	void pushup(int id){
		t[id].minn = min(t[id << 1].minn, t[id << 1 | 1].minn);
		t[id].sum = t[id << 1].sum + t[id << 1 | 1].sum;
	}
	void pushupo(int id){
		t[id].omin = min(t[id << 1].omin, t[id << 1 | 1].omin);
		t[id].osum = t[id << 1].osum + t[id << 1 | 1].osum;
	}
	void addtag(int id, int d){
		t[id].tag = d;
		if(d) t[id].minn = t[id].omin, t[id].sum = t[id].osum;
		else t[id].minn = INF, t[id].sum = 0;
	}
	void pushdown(int id){
		if(t[id].tag != -1){
			addtag(id << 1, t[id].tag);
			addtag(id << 1 | 1, t[id].tag);
			t[id].tag = -1;
		}
	}
	void build(int id, int l, int r){
		t[id].l = l, t[id].r = r, t[id].minn = INF;
		if(l == r){
			if(TCP::nw[l]) t[id].omin = t[id].osum = TCP::nw[l];
			else t[id].omin = INF, t[id].osum = 0;
			return;
		}
		int mid = ((r - l) >> 1) + l;
		build(id << 1, l, mid);
		build(id << 1 | 1, mid + 1, r);
		pushupo(id);
	}
	void update(int id, int p, int d){
		if(t[id].l == t[id].r) return t[id].omin = t[id].osum = d, void();
		pushdown(id);
		int mid = ((t[id].r - t[id].l) >> 1) + t[id].l;
		if(p <= mid) update(id << 1, p, d);
		else update(id << 1 | 1, p, d);
		pushupo(id);
		// pushup(id);
	}
	void assign(int id, int l, int r, int d){
		if(t[id].l >= l && t[id].r <= r) return addtag(id, d), void();
		pushdown(id);
		int mid = ((t[id].r - t[id].l) >> 1) + t[id].l;
		if(l <= mid) assign(id << 1, l, r, d);
		if(r > mid) assign(id << 1 | 1, l, r, d);
		pushup(id);
	}
	int querym(int id, int l, int r){
		if(t[id].l >= l && t[id].r <= r) return t[id].minn;
		pushdown(id);
		int mid = ((t[id].r - t[id].l) >> 1) + t[id].l, res = INF;
		if(l <= mid) res = min(res, querym(id << 1, l, r));
		if(r > mid) res = min(res, querym(id << 1 | 1, l, r));
		return res;
	}
	ll querys(int id, int l, int r){
		if(t[id].l >= l && t[id].r <= r) return t[id].sum;
		pushdown(id);
		int mid = ((t[id].r - t[id].l) >> 1) + t[id].l;
		ll res = 0;
		if(l <= mid) res += querys(id << 1, l, r);
		if(r > mid) res += querys(id << 1 | 1, l, r);
		return res;
	}
}sgt;

namespace TCP{
	void updatep(int u, int v, int d){
		while(top[u] != top[v]){
			if(dep[top[u]] < dep[top[v]]) swap(u, v);
			sgt.assign(1, dfn[top[u]], dfn[u], d);
			u = fa[top[u]];
		}
		if(dep[u] > dep[v]) swap(u, v);
		sgt.assign(1, dfn[u], dfn[v], d);
	}
}

int main(){

	ios :: sync_with_stdio(false);
	cin >> n >> m;
	for(int i = 1; i <= n; i++) cin >> w[i];
	for(int i = 1, u, v; i <= m; i++)
		cin >> u >> v, link(u, v), link(v, u);
	if(n == 1){
		cin >> ttt;
		int opt, x, y;
		while(ttt--){
			cin >> opt >> x >> y;
			if(opt == 1 || opt == 2) cout << "-1\n";
		}
		return 0;
	}
	tarjan(1, 0);
	TCP::dfs1(1, 0), TCP::dfs2(1, 1);
	sgt.build(1, 1, n + tot);
	cin >> ttt;
	int Q, opt;
	while(ttt--){
		cin >> opt >> Q;
		if(opt == 3){
			int x;
			cin >> x;
			sgt.update(1, TCP::dfn[Q], x);
			continue;
		}
		if(Q == 1){
			int x;
			cin >> x;
			cout << "-1\n";
			continue;
		}
		for(int i = 1; i <= Q; i++){
			cin >> D[i];
			if(i > 1) TCP::updatep(D[1], D[i], 1);
		}
		for(int i = 1; i <= Q; i++) sgt.assign(1, TCP::dfn[D[i]], TCP::dfn[D[i]], 0); //排除关键点的贡献
		ll ans;
		if(opt == 1){
			ans = sgt.querym(1, 1, n + tot);
			cout << (ans == INF ? -1 : ans) << '\n';
		}
		else{
			ans = sgt.querys(1, 1, n + tot);
			cout << (ans == 0 ? -1 : ans) << '\n';
		}
		for(int i = 2; i <= Q; i++) TCP::updatep(D[1], D[i], 0); //撤销标记，准备下次询问
	}

	return 0;
}
```
