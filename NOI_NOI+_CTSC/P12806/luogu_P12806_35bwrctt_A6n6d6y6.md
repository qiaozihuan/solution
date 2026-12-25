## 闲话

非常好的思维数据结构题，建议评黑。

## 题意

[传送门](https://www.luogu.com.cn/problem/P12806)

## 思路

### 一些约定

以下称无人机为点，线缆为边，线缆断裂为边消失，第 $t$ 次操作的时刻为时刻 $t$。

以下认为 $n,m,k,q$ 同阶。

### 题意转化

如果我们知道每条边的最早消失时刻 $t_i$（若不会消失则 $t_i=+\infty$），即每条边从时刻 $1$ 存在到时刻 $t_i$，之后消失。

这一步有一些不同做法，这里给出一种在线的做法：

先求出关于 $t_i$ 的任意一棵最大生成树，$u$ 和 $v$ 的最早不连通时间即为树上的两点路径间的最小值。

正确性显然，证明考虑最大生成树的 Kruskal 算法构造过程，此处略去。

所以说，我们只需求出每条边的最早消失时刻。

### 弱化问题

每次修改一个点的带来的检查次数是与度数有关的，显然不优。

考虑一个弱化问题：原图是一棵树。

那么，对于每次修改某个点 $u$ 的 $z$ 坐标，如果能做到：

- 向它的父亲 $f$ 暴力检查边是否会消失，单次的复杂度显然是 $O(1)$ 的；
- 对于所有儿子 $v$，只遍历当前时刻新消失的边，跳过已经消失和暂不消失的边，那么因为每条边只会消失一次，总复杂度即为 $O(m)$。

这样，就能在 $O(k+m)$ 的复杂度内求出 $t_i$，具体地：

对于每个点 $u$，它的每个儿子 $v$ 都可以计算出关于 $u$ 的“安全区间”，即 $u$ 的 $z$ 坐标在区间 $[l_v,r_v]$ 时，$(u,v)$ 这条边不会断裂，计算方式此处按下不表。

那么一条边 $(u,v)$ 会消失，当且仅当修改后的 $z'<l_v$ 或 $z'>r_v$。考虑对于每个点，记录所有子节点关于自己的“安全区间”的集合 $S_u$。

每次修改点 $u$ 的 $z$ 坐标时：

- 如果到父亲的边还存在，向它的父亲 $f$ 暴力检查边是否会消失，若这条边暂未消失就向它的父亲更新“安全区间”。
- 从 $S_u$ 中找到左端点 $l_v$ 比 $z'$ 大的所有边与右端点 $r_v$ 比 $z'$ 小的所有边，记录 $t_i$ 后从 $S_u$ 中删除它们。

根据前文的复杂度分析，如果用 `std::set` 维护区间，能在 $O(n\log n)$ 的复杂度内求出 $t_i$。

### 转化模型

不难发现，之所以前面算法的复杂度优秀，是因为一个节点只有一个父亲。

这个工作在原无向图中等价于给边定向，将它指向的点认为是它的“父亲”，与每个“父亲”的边都需要暴力更新。

分析可知，每个点的修改复杂度瓶颈在它的出度，考虑与给边定向使得每个点的出度都尽可能的小。

根据 [【模板】无向图三元环计数](https://www.luogu.com.cn/problem/P1989) 的结论，如果边的定向规则为让度数小的点连向度数大的点，那么每个点的出度为 $O(\sqrt{m})$ 级别。

此时的复杂度为 $O(n\sqrt{n}\log n)$，已经可以通过此题。

不过，注意到题目中：

> 已知从每架无人机到其他每架无人机都有一条电缆序列（**电缆网络是连通的**）。
>
> 此外，为了避免电缆缠结，**没有两条线段相交**（它们只能有公共端点）。

这意味着这这个无向图是**简单连通平面图**！根据平面图的经典结论：

> 任何简单连通平面图中，至少存在一个度数不超过 $5$ 的顶点。

:::info[证明]
首先，简单平面图中，有 $m\le3n−6$（证明见 [OI-wiki](https://oi-wiki.org/graph/planar/)）。

若所有顶点的度数大于等于 $6$，则 $2m=\sum deg_u\ge6n$, 与 $m≤3n−6$ 显然矛盾，故结论成立。
:::

所以不难想到，类似拓扑排序，每次找到度数最小的点，连向其它未连向它的点，再删除这个点及其出边。

由于平面图删除一个点及其出边后显然还是平面图，所以每个点的出度不超过 $5$，可以认为是一个常数。

时间复杂度为 $O(n\lambda\log n)$，其中 $\lambda$ 是一个较小的常数。

## 代码

细节很多，由于给了 30 秒时限，应该不用卡常吧。

:::success[AC Code]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
#define ull unsigned long long
#define sqr(x) ((x)*(x))
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
const ull nowtime=chrono::steady_clock::now().time_since_epoch().count();
const int maxn=5e5+10,inf=0x3f3f3f3f3f3f3f3f;
struct myhash{
	static ull splitmix64(ull x){
		x+=0x9e3779b97f4a7c15ull;
		x=(x^(x>>30))*0xbf58476d1ce4e5b9ull;
		x=(x^(x>>27))*0x94d049bb133111ebull;
		return x^(x>>31);
	}
	ull operator()(ull x)const{
		return splitmix64(x+nowtime);
	}
};
struct point{
	int x,y,z;
	point(int a=0,int b=0,int c=0):x(a),y(b),z(c){}
	friend point operator+(const point p,int h){return point(p.x,p.y,p.z+h);}
	friend point& operator+=(point& p,int h){p.z+=h;return p;}
	friend pair<int,int> calc(const point& p,int a,int b,int d){
		int t=sqr(d)-sqr(p.x-a)-sqr(p.y-b);assert(t>=0);
		int r=floorl(sqrtl(t));return {p.z-r,p.z+r};
	}
	friend int dis2(const point& a,const point& b){
		return sqr(a.x-b.x)+sqr(a.y-b.y)+sqr(a.z-b.z);
	}
}a[maxn];
struct edge{int u,v,w,t;}e[maxn<<2];
bool cmp(const edge& a,const edge& b){return a.t>b.t;}
gp_hash_table<int,int,myhash>P[maxn],Q[maxn];
set<pair<int,int>>L[maxn],R[maxn];
int deg[maxn];
struct DSU{
	int fa[maxn],sz[maxn];
	void init(int n){for(int i=1;i<=n;i++)fa[i]=i,sz[i]=1;}
	int find(int u){
		if(fa[u]==u)return u;
		return fa[u]=find(fa[u]);
	}
	bool merge(int u,int v){
		u=find(u);v=find(v);
		if(u==v)return false;
		if(sz[u]>sz[v])swap(u,v);
		fa[u]=v;sz[v]+=sz[u];
		return true;
	}
}D;
vector<pair<int,int>>G[maxn];
int fa[maxn][20],mn[maxn][20],dp[maxn];
void dfs(int u,int w,int f){
	dp[u]=dp[fa[u][0]=f]+1;mn[u][0]=w;
	for(auto [v,w]:G[u])
		if(v!=f)dfs(v,w,u);
}
int query(int u,int v){
	int res=inf;
	if(dp[u]<dp[v])swap(u,v);
	for(int k=19;k>=0;k--)
		if(dp[fa[u][k]]>=dp[v])
			res=min(res,mn[u][k]),u=fa[u][k];
	if(u==v)return res==inf?-1:res;
	for(int k=19;k>=0;k--){
		if(fa[u][k]==fa[v][k])continue;
		res=min(res,mn[u][k]);
		res=min(res,mn[v][k]);
		u=fa[u][k];v=fa[v][k];
	}
	res=min(res,mn[u][0]);
	res=min(res,mn[v][0]);
	return res==inf?-1:res;
}
void solve(){
	int n;cin>>n;
	for(int i=1;i<=n;i++){
		L[i].clear();R[i].clear();
		P[i].clear();Q[i].clear();
		G[i].clear();deg[i]=0;
	}
	for(int i=1;i<=n;i++){
		auto& [x,y,z]=a[i];
		cin>>x>>y;z=0;
	}
	int m;cin>>m;
	for(int i=1;i<=m;i++){
		auto& [u,v,w,t]=e[i];
		cin>>u>>v>>w;t=inf;
		P[u].insert({v,i});
		P[v].insert({u,i});
		deg[u]++;deg[v]++;
	}
	set<pair<int,int>>st;
	for(int i=1;i<=n;i++)st.insert({deg[i],i});
	while(!st.empty()){
		int u=st.begin()->second;st.erase(st.begin());
		for(auto [f,x]:P[u]){
			st.erase({deg[f],f});
			st.insert({--deg[f],f});
			P[f].erase(u);Q[f].insert({u,x});
		}
	}
	for(int u=1;u<=n;u++){
		for(auto [f,x]:P[u]){
			auto [l,r]=calc(a[u],a[f].x,a[f].y,e[x].w);
			L[f].insert({l,u});R[f].insert({r,u});
		}
	}
	int k;cin>>k;
	for(int i=1;i<=k;i++){
		int u,h;cin>>u>>h;
		vector<int>bin;
		for(auto [f,x]:P[u]){
			auto [l,r]=calc(a[u],a[f].x,a[f].y,e[x].w);
			L[f].erase({l,u});R[f].erase({r,u});
			if(dis2(a[u]+h,a[f])<=sqr(e[x].w)){
				auto [l,r]=calc(a[u]+h,a[f].x,a[f].y,e[x].w);
				L[f].insert({l,u});R[f].insert({r,u});
			}else{
				e[x].t=i;
				bin.push_back(f);
			}
		}
		for(int f:bin){
			P[u].erase(f);
			Q[f].erase(u);
		}
		auto ip=L[u].upper_bound({a[u].z+h,+inf});
		for(auto it=ip;it!=L[u].end();){
			auto [_,v]=*it;int x=Q[u][v];e[x].t=i;
			auto [l,r]=calc(a[v],a[u].x,a[u].y,e[x].w);
			R[u].erase({r,v});P[v].erase(u);Q[u].erase(v);
			it=L[u].erase(it);
		}
		auto iq=R[u].upper_bound({a[u].z+h,-inf});
		for(auto it=R[u].begin();it!=iq;){
			auto [_,v]=*it;int x=Q[u][v];e[x].t=i;
			auto [l,r]=calc(a[v],a[u].x,a[u].y,e[x].w);
			L[u].erase({l,v});P[v].erase(u);Q[u].erase(v);
			it=R[u].erase(it);
		}	
		a[u]+=h;
	}
	sort(e+1,e+m+1,cmp);
	D.init(n);
	for(int i=1;i<=m;i++){
		auto [u,v,_,t]=e[i];
		if(!D.merge(u,v))continue;
		G[u].push_back({v,t});
		G[v].push_back({u,t});
	}
	dfs(1,inf,0);
	for(int k=1;k<=19;k++){
		for(int u=1;u<=n;u++){
			fa[u][k]=fa[fa[u][k-1]][k-1];
			mn[u][k]=min(mn[u][k-1],mn[fa[u][k-1]][k-1]);
		}
	}
	int q;cin>>q;
	for(int i=1;i<=q;i++){
		int u,v;cin>>u>>v;
		cout<<query(u,v)<<'\n';
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int t;cin>>t;
	while(t--)solve();
	return 0;
}
```
:::
