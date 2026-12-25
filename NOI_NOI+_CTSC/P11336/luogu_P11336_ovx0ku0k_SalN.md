首先对于边 $i$，肯定会选择更美丽的道路中权值最大的边复制，即 $\Delta_i=\max_{j>i}\{w_j\}$。问题变成对每一个 $i\in [1,m)$ 求出 $w_i\to w_i+\Delta_i$ 后 $1\to n$ 的最短路，分类讨论取 $\min$ 就是新的最短路，如果经过这条边最短路变为 $f_n+\Delta_i$，所以我们还要额外求出删除原 $1\to n$ 最短路经上的边 $e_1,\dots,e_m$ 后的最短路分别是多少。

不妨在最短路形成的 DAG 上考虑问题，特别的权为 $0$ 的边按照计算最短路时的拓展序定向（原图上处理最短路的时候我们可以将 $0$ 权边和连通的点视作一个整体，联通块对外的顺序是一定的，而拓展序符合这个关系）。现在考虑删除某一条边 $e$ 的影响，首先如果 $1\to n$ 的最短路不一定要经过 $e$，那么答案不会变化。

所以我们进一步考虑 $e$ 是最短路 DAG 的割边的情况，我们会选择 DAG 前半部分的 $i$ 和后半部分的 $j$，用一些在 DAG 外的边将其连接 $i\to o_1\to ...\to o_t\to j$，绿边都是非 DAG 边，注意到 $o$ 的前/后缀应该在 DAG 的前/后半部分不然肯定不是最短路，所以只要 $o$ 上跨越前后缀的那一条非 DAG 边就足够了，别的直接用 DAG 边就不劣了。

![](https://cdn.luogu.com.cn/upload/image_hosting/g7pyvmck.png)

我们现在要想办法划分开前后缀的点集分别是什么（要在实际上需要划分的时候划分正确），顺便维护跨越的非树边 $\{(u,v)\}$ 集合是什么、最小路径长度是什么。首先快速对 $(u,v)$ 求出答案可以预处理出反图的最短路 $g$，答案就是 $f_u+g_v+w(u\to v)$，维护边集只依赖点集划分的信息、而划分点集只要连通性充分就行了，所以不妨考虑随便来一棵 DAG 的生成树（比如说 dij 转移关系），当然也可以不建树写诡异到极点的另类拓扑排序但我个人不是很建议嗯对（？），这样子非 DAG 边贡献给哪些 $e$ 就很明了是 $1\to n$ 路径的一个区间来的，类似差分把贡献打上去、用 multiset 求 rmq 即可。还有就是要让这个做法适应于 $e$ 不是割边的情况，显然是把 DAG 上的非树边也扔进去贡献就好了。

实现的话可以 dij 的时候记录 $f_u$ 从 $fa_u$ 转移，然后写并查集，$1\to n$ 的路径为并查集的祖先，别的点向 $fa_u$ 合并，对于顺着 DAG 的可能贡献的边，并查集快速找到区间。还有什么别的可以去看 alenchoi 大神的题解。

```cpp
#include<bits/stdc++.h>
#define int long long
#define up(i,l,r) for(int i=l; i<=r; ++i)
#define dn(i,r,l) for(int i=r; i>=l; --i)
#define pii pair<int,int>
#define mp make_pair
#define pb push_back

using namespace std;

const int N=300005, inf=1e18;

int n, m, tot, tag[N], dis[N], g[N], fa[N], Ans, dsu[N], val[N];
vector<pii> to[N];
vector<int> add[N], del[N];
map<pii,int> id;
priority_queue<pii,vector<pii>,greater<pii> > q;
multiset<int> qwq;

int get(int x) { return x==dsu[x]?x:dsu[x]=get(dsu[x]); }

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> m;
	up(i,1,m) {
		int u, v, w;
		cin >> u >> v >> w;
		to[u].pb(mp(v,w));
		to[v].pb(mp(u,w));
		id[mp(u,v)]=id[mp(v,u)]=i;
		val[i]=w;
	}
	dn(i,m,1) val[i]=max(val[i],val[i+1]);
	
	up(i,2,n) dis[i]=inf;
	q.push(mp(0,1));
	while(q.size()) {
		int x=q.top().second; q.pop();
		if(tag[x]) continue;
		tag[x]=1;
		for(pii sav:to[x]) {
			int y=sav.first, w=sav.second;
			if(dis[x]+w<dis[y]) {
				fa[y]=x, dis[y]=dis[x]+w;
				q.push(mp(dis[y],y));
			}
		}
	}
	
	up(i,1,n) tag[i]=0, g[i]=inf;
	g[n]=0, q.push(mp(0,n));
	while(q.size()) {
		int x=q.top().second; q.pop();
		if(tag[x]) continue;
		tag[x]=1;
		for(pii sav:to[x]) {
			int y=sav.first, w=sav.second;
			if(g[x]+w<g[y]) {
				g[y]=g[x]+w;
				q.push(mp(g[y],y));
			}
		}
	} 
	
	up(i,1,n) tag[i]=0;
	for(int i=n; i; i=fa[i]) tag[i]=-(++tot);
	up(i,1,n) dsu[i]=tag[i]?i:fa[i];
	
	up(x,1,n) for(pii sav:to[x]) {
		int y=sav.first, w=sav.second;
		int xx=get(x), yy=get(y);
		if(tag[xx]>=tag[yy]) continue;
		if(tag[xx]+1==tag[yy]&&x==xx&&y==yy) continue;
		int len=dis[x]+w+g[y];
		add[yy].pb(len), del[xx].pb(len);
	}
	
	
	Ans=dis[n];
	for(int i=n; i!=1; i=fa[i]) {
		for(int v:add[i]) qwq.insert(v);
		for(int v:del[i]) qwq.erase(qwq.find(v));
		if(id[mp(i,fa[i])]<m) {
			int ran=dis[n]+val[id[mp(i,fa[i])]+1];
			if(qwq.size()) ran=min(ran,*qwq.begin());
			Ans=max(Ans,ran);
		}
	}
	cout << Ans << '\n';
	return 0;
}
```
