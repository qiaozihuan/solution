直接 dp 是没有任何前途的，只能寻找一些性质。

题目转化一下等价求 $k$ 条垂直链使得边权和最大且两两无交。

考虑贪心，每次选取可以产生贡献最大的点，将这个点到根的路径上的点都标记出来，剩下的权值暴力修改，获得 $O(nk)$ 做法。

$k$ 次不太能省，考虑快速找出这个权值最大的点，我们在向上跳的过程中，修改这个点的所有儿子的子树内结点权值。注意到同个子树内权值变化量应该是一样的。

此时得到了一个 $O(\sum \text{deg}^2)$ 的做法，再注意到权值的变化形式其实之和原来标记边的权值最大和当前边权值有关，考虑一开始将边权排序，这样权值连续的结点子树所构成的 dfn 序是连续的。每个结点所含子树只会被暴力修改一次。时间复杂度 $O(k \log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
#define pii pair<int,int>
#define fi first
#define se second
#define mp make_pair

const int N = 5e5 + 10;
const int inf = 1e9;

int n,kmax,vist;
int ff[N],vis[N],val[N],dfn[N],rdfn[N],vv[N],sz[N],gugu[N],rk[N],llst[N];
int mx[N << 2],tag[N << 2];
struct edge{ int to,w; };
vector <edge> g[N],g2[N];

void dfs (int u,int f,int now){
	ff[u] = f;
	sz[u] = 1;
	val[u] = now;
	for (auto e : g[u]){
		int v = e.to,w = e.w;
		if (v == f) continue;
		dfs(v,u,now + w);
		sz[u] += sz[v];
		gugu[v] = w;
	}
	//cout << u << ' ' << dep[u] << endl;
}
void pushup (int o){ mx[o] = max(mx[o << 1],mx[o << 1 | 1]); }
void build (int o,int l,int r){
	if (l == r) return mx[o] = val[rdfn[l]],void();
	int mid = (l + r) >> 1;
	build(o << 1,l,mid);
	build(o << 1 | 1,mid + 1,r);
	pushup(o);
}
void maketag (int o,int w){ tag[o] += w; mx[o] += w; }
void pushdown (int o){
	maketag(o << 1,tag[o]);
	maketag(o << 1 | 1,tag[o]);
	tag[o] = 0;
}
void update (int o,int l,int r,int ql,int qr,int w){
	if (ql <= l && r <= qr) return maketag(o,w),void();
	pushdown(o);
	int mid = (l + r) >> 1;
	if (ql <= mid) update(o << 1,l,mid,ql,qr,w);
	if (qr > mid) update(o << 1 | 1,mid + 1,r,ql,qr,w);
	pushup(o);
}
pii query (int o,int l,int r){
	if (l == r) return mp(l,mx[o]);
	pushdown(o);
	int mid = (l + r) >> 1;
	if (mx[o << 1] > mx[o << 1 | 1]) return query(o << 1,l,mid);
	else return query(o << 1 | 1,mid + 1,r);
}
bool cmp (edge x,edge y){ return x.w < y.w; }
void dfs2 (int u){
	dfn[u] = ++vist;
	rdfn[vist] = u;
	for (auto e : g2[u]) dfs2(e.to);
}
void solve(){
	cin >> n >> kmax;
	int ans = 0;
	for (int i = 1 ; i < n ; i++){
		int u,v,w;
		cin >> u >> v >> w;
		g[u].push_back((edge){v,w});
		g[v].push_back((edge){u,w});
		ans += 2 * w;
	}
	dfs(1,0,0);
	for (int i = 1 ; i <= n ; i++){
		for (auto e : g[i]){
			if (e.to == ff[i]) continue;
			g2[i].push_back(e);
		}
		sort(g2[i].begin(),g2[i].end(),cmp);
		int cnt = 0;
		for (auto e : g2[i]){
			rk[e.to] = cnt;
			cnt++;
		}
		llst[i] = -1;
	}
	dfs2(1);
	//for (int i = 1 ; i <= n ; i++) cout << val[i] << ' ';
	//cout << endl;
	//for (int i = 1 ; i <= n ; i++) cout << gugu[i] << ' ';
	//cout << endl;
	build(1,1,n);
	for (int k = 1 ; k <= kmax ; k++){
		pii tmp = query(1,1,n);
		int id = rdfn[tmp.fi],val2 = tmp.se;
		if (val2 <= 0){
			cout << ans << endl;
			continue;
		}
		while (id && !vis[id]){
			vis[id] = 1; int u = ff[id];
			if (u){
				//cout << "jiedian " << u << endl;
				vector <int> tmp;
				if (vv[u] < gugu[id]){
					int lst = llst[u],now = rk[id];
					//cout << lst << ' ' << now << endl;
					for (int k = lst + 1 ; k < now ; k++){
						int del = g2[u][k].w - (lst == -1 ? 0 : g2[u][lst].w),v = g2[u][k].to;
						update(1,1,n,dfn[v],dfn[v] + sz[v] - 1,-del);
					}
					int vvv = -(g2[u][now].w - (lst == -1 ? 0 : g2[u][lst].w));
					update(1,1,n,dfn[id],dfn[id] + sz[id] - 1,vvv);
					if (now + 1 < g2[u].size()){
						int ll = dfn[g2[u][now + 1].to],rr = dfn[u] + sz[u] - 1;
						update(1,1,n,ll,rr,vvv);
					}
					llst[u] = now;
					vv[u] = g2[u][now].w;
					/*
					int lst = vv[u]; vv[u] = gugu[id];
					vector <edge> nxt;
					for (auto e : g[u])
						if (e.to == id) vv[u] = max(vv[u],e.w);
					for (auto e : g[u]){
						int v = e.to,w = e.w;
						if (v == ff[u]) continue;
						//cout << "value " << v << ' ' << w << endl; 
						int del = max(0ll,e.w - lst) - max(0ll,e.w - vv[u]);
						update(1,1,n,dfn[v],dfn[v] + sz[v] - 1,-del);
						if (e.w > vv[u]) nxt.push_back(e);
					}	
					g[u] = nxt;
					*/
				}
			}
			id = u;
		}
		ans -= val2;
		cout << ans << endl;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	int T = 1; //cin >> T;
	while (T--) solve();
	return 0;
} 
```
