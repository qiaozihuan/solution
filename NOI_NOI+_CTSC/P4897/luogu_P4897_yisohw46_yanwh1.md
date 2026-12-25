**前置芝士：[P3376 【模板】网络最大流](https://www.luogu.com.cn/problem/P3376)**

您是否经常因为要求多次最小割而烦恼？您是否因为多次求最小割而导致超时？它来啦，它来啦！最小割树，让您不再惧怕网络流，从此走上 OI 巅峰！

# 题意
给一张 $n$ 个点 $m$ 条边的无向图以及 $q$ 次询问，每次询问给出 $u$ 和 $v$，回答 $u$ 和 $v$ 的最小割。
# 原理
> 首先有一个定理，就是一个 $n$ 个点的图上，两点之间只有 $n$ 种本质不同的最小割。因此一定存在一棵树，满足树上两点的最小割等于原图上两点的最小割。我们把这样的树称之为“最小割树”。——Ebola

当然，~~我看不懂~~。
# 用途
最小割树常应用于多次求最小割的题目中，用它那看似超时的时间复杂度通过题目（主要是 dinic 太多玄学优化了）。
# 算法流程
最小割树算法主要分为两大类：建树以及查找。
## 建树
省流：最大流加分治。

首先我们需要在图上找出任意两点 $u,v$，然后对这两点找最大流，然后我们把这两个点连一条边（不要在原图连，这是为了建树）。

找完之后，可以发现图中的点可以分为两类：一类是能到 $u$ 的点，一类是能到 $v$ 的点（可以保证，查完后图中的点要么与 $u$ 相连，要么与 $v$ 相连）。

于是我们将这两个集合分治下去，重复以上操作，直到建成树（注意：每次找两点的最大流都是在全图找）。

建树的时间复杂度为 $O(n^3 \times m)$（~~真不知道这么大的时间复杂度怎么过的~~）。

贴下建树代码。

```cpp
inline void build(int l,int r){
	int m1=0,m2=0;
	if(l==r)return;
	int ans=dinic(rs[l],rs[l+1]);
	qwe[rs[l]].push_back({rs[l+1],ans});
	qwe[rs[l+1]].push_back({rs[l],ans});
	for(rint i=l;i<=r;i++){
		if(dis[rs[i]]!=inf)rs1[++m1]=rs[i];
		else rs2[++m2]=rs[i];
	}for(rint i=1;i<=m1;i++)rs[i+l-1]=rs1[i];
	for(rint i=1;i<=m2;i++)rs[i+l+m1-1]=rs2[i];
	build(l,l+m1-1),build(l+m1,r);
}
```

## 查询
剩下的查询就简单了：我们将在图上找最小割变成了在树上找最小割。于是如果我们要查找 $u$ $v$ 两点的最小割，就找它们路径上边的最小权值即可
省流：dfs。
，dfs 秒了。

这里太过于简单，就不贴代码了。
# 回归题目
理解了最小割树后，这道题就好做了。我们建好最小割树后，按上文所述 dfs 查询即可。
# 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
inline int read(){
    int f=0,t=0;
    char c=getchar();
    while(!isdigit(c)) t|=(c=='-'),c=getchar();
    while(isdigit(c)) f=(f<<3)+(f<<1)+c-48,c=getchar();
    return t?-f:f;
}
inline void write(long long x) {
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar('0'+x%10);
}const int N=505,M=1505,inf=INT_MAX;
int head[M],to[M<<1],nxt[M<<1],w[M<<1],cnt=1,n,m,s,t;
inline void add(int u,int v,int vl){nxt[++cnt]=head[u],to[cnt]=v,w[cnt]=vl,head[u]=cnt;}
int dis[N],now[N],rs[N],rs1[N],rs2[N];
queue<pair<int,int>>qe;
struct edge{int v,w;};
vector<edge>qwe[N];
inline int bfs(){
	for(rint i=1;i<=n;i++)dis[i]=inf;
	queue<int>q;q.push(s),dis[s]=0,now[s]=head[s];
	while(!q.empty()){
		int u=q.front();q.pop();
		for(rint i=head[u];i;i=nxt[i]){
			int v=to[i],vl=w[i];
			if(vl&&dis[v]==inf){
				q.push(v);
				dis[v]=dis[u]+1;
				now[v]=head[v];
				if(v==t)return 1;
			}
		}
	}return 0;
}inline int dfs(int u=s,int mn=inf){
	if(u==t||!mn)return mn;
	int k,res=0;
	for(rint i=now[u];i;i=nxt[i]){
		now[u]=i;int v=to[i],vl=w[i];
		if(vl&&dis[v]==dis[u]+1){
			k=dfs(v,min(vl,mn));
			if(!k)dis[v]=inf;
			w[i]-=k,w[i^1]+=k;
			qe.push(make_pair(i,k));
			res+=k,mn-=k;
			if(!mn)break;
		}
	}return res;
}inline int dinic(int u,int v){
	s=u,t=v;int ans=0;
	while(bfs())ans+=dfs();
	while(!qe.empty()){
		pair<int,int> res=qe.front();qe.pop();
		w[res.first]+=res.second;
		w[res.first^1]-=res.second;
	}return ans;
}inline void build(int l,int r){
	int m1=0,m2=0;
	if(l==r)return;
	int ans=dinic(rs[l],rs[l+1]);
	qwe[rs[l]].push_back({rs[l+1],ans});
	qwe[rs[l+1]].push_back({rs[l],ans});
	for(rint i=l;i<=r;i++){
		if(dis[rs[i]]!=inf)rs1[++m1]=rs[i];
		else rs2[++m2]=rs[i];
	}for(rint i=1;i<=m1;i++)rs[i+l-1]=rs1[i];
	for(rint i=1;i<=m2;i++)rs[i+l+m1-1]=rs2[i];
	build(l,l+m1-1),build(l+m1,r);
}inline int query(int u,int f,int wd){
	for(rint i=0;i<qwe[u].size();i++){
		int v=qwe[u][i].v,w=qwe[u][i].w;
		if(f==v)continue;
		if(v==wd)return w;
		int res=query(v,u,wd);
		if(res!=inf)return min(res,w);
	}return inf;
}
signed main(){
	n=read(),m=read();
	for(rint i=1;i<=n;i++)rs[i]=i;
	for(rint i=1;i<=m;i++){
		int u=read(),v=read(),e=read();
		add(u,v,e),add(v,u,e);
	}build(1,n);
	int q=read();
	while(q--){
		int u=read(),v=read();
		write(query(u,0,v)),puts("");
	}
	return 0;
}
```

# 算法进阶
有一些最小割树~~勾石~~豪题，要求你求出每个点对其它所有点的最小割，某些涉世未深的 OIer 们可能会一个一个去查，但是我们可以发现：每次 dfs 其实可以以搜索整张图为代价，算出该点与其它所有结点的最小割。于是时间复杂度查询操作从 $O(n^2 \times m)$ 变成 $O(n \times m)$。芜湖！

# 最小割树豪题
- [P4123 [CQOI2016] 不同的最小割](https://www.luogu.com.cn/problem/P4123)
- [P3329 [ZJOI2011] 最小割](https://www.luogu.com.cn/problem/P3329)
- [UVA11594 All Pairs Maximum Flow](https://www.luogu.com.cn/problem/UVA11594)
- [P4214 [CERC2015] Juice Junctions](https://www.luogu.com.cn/problem/P4214)
- [ CF343E Pumping Stations](https://www.luogu.com.cn/problem/CF343E)
