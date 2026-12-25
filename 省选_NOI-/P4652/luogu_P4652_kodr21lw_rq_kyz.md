# 【题解】 P4652 [CEOI2017] One-Way Streets

### 传送门

[P4652 [CEOI2017] One-Way Streets](https://www.luogu.com.cn/problem/P4652)

---

### 题意

有一张 $n$ 个点、$m$ 条边的无向图，有 $p$ 个限制条件 $(x,y)$，表示点 $x$ 可以走到点 $y$，问能否给图中的每条边定向，若可以，则是哪个方向。

---

### 分析

楼上很多大佬都是用的树上差分做法，这里来搞一个并差集做法。

我们发现，限制条件 $(x,y)$ 只会影响桥（割边），对于不是桥的边，一定有一种方案不走这条边，也就是说，不是桥的边一定不定向。

这样我们的思路就比较清晰了，首先通过边双缩点，缩完的图一定是一棵树，保留下来的边一定都是桥。现在我们考虑如何在树上将 $x$ 到 $y$ 的路径上的所有边全部更新方向。

那么接下来应该怎么做呢？暴力更新是 $O(n^2)$，肯定不行。我们注意到，一条边只会被更新一次，如果有很多次更新，那也只有第一次是有效的。所以我们可以使用并差集进行维护。

并差集维护点，如果 $fa-u$ 的这条边已经被更新，则将这两个点放入同一个并差集中，注意这里需要**将 $u$ 的并差集父亲设为 $fa$**，不能反过来。因为这样的话我们就可以通过并差集向上快速跳跃，跃过那些已经更新过的边，从而降低时间复杂度。

另外，~~据说本题还可以用树链剖分~~，奈何作者码力太蒻，就不给大家展示了。

---

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
ll last[100001];//链式前向星
struct s1{
	ll t,to;
}nxet[200001];
ll cd=0;
void lj(ll x,ll y){
	nxet[cd].t=last[x];
	nxet[cd].to=y;
	last[x]=cd;
	cd++;
}
struct s2{//记录边
	ll x,y;
}b[100001];
ll cnt=0,dfn[100001],low[100001];
stack<ll> sta;
ll sc=0,belong[100001],sz[100001];
vector<ll> scc[100001];
void Tarjan(ll u,ll pre){//Tarjan求边双
	dfn[u]=low[u]=++cnt;
	sta.push(u);
	for(ll j=last[u];~j;j=nxet[j].t){
		ll v=nxet[j].to;
		if(j==(pre^1))
			continue;
		if(!dfn[v]){
			Tarjan(v,j);
			low[u]=min(low[u],low[v]);
		}
		else
			low[u]=min(low[u],dfn[v]);
	}
	if(low[u]==dfn[u]){
		sc++;
		while(1){
			ll x=sta.top();
			sta.pop();
			belong[x]=sc;
			sz[sc]++;
			scc[sc].push_back(x);
			if(x==u)
				break;
		}
	}
}
ll fa[100001],depth[100001];
void dfs(ll u){//dfs求出每个点的father和depth
	depth[u]=depth[fa[u]]+1;
	for(ll j=last[u];~j;j=nxet[j].t){
		ll v=nxet[j].to;
		if(v!=fa[u]){
			fa[v]=u;
			dfs(v);
		}
	}
}
ll bcj[100001];//并差集
void init(ll n){
	for(ll i=1;i<=n;i++)
		bcj[i]=i;
}
ll getfather(ll x){
	if(x==bcj[x])
		return x;
	return bcj[x]=getfather(bcj[x]);
}
ll ans[100001];//记录边的方向，一条边用它下方的点u表示，1表示从u到fa，-1表示从fa到u，0表示还没有更新
void add(ll u,ll v){//修改函数
	u=getfather(u);
	v=getfather(v);
	ll k=1;
	while(u!=v){
		if(depth[u]<depth[v]){
			u^=v^=u^=v;
			k=-k;
		}
		ans[u]=k;
		bcj[u]=getfather(fa[u]);
		u=bcj[u];//向上跳跃
	}
}
int main(){
	ll n,m;
	scanf("%lld%lld",&n,&m);
	memset(last,-1,sizeof(last));
	for(ll i=1;i<=m;i++){
		scanf("%lld%lld",&b[i].x,&b[i].y);
		lj(b[i].x,b[i].y);
		lj(b[i].y,b[i].x);
	}
	for(ll i=1;i<=n;i++)//边双缩点
		if(!dfn[i])
			Tarjan(i,-1);
	memset(last,-1,sizeof(last));//没用的空间回收再利用
	cd=0;
	for(ll i=1;i<=m;i++){
		ll x=b[i].x,y=b[i].y;
		if(belong[x]!=belong[y]){//在新图中建边
			lj(belong[x],belong[y]);
			lj(belong[y],belong[x]);
		}
	}
	for(ll i=1;i<=sc;i++)//dfs遍历树
		if(!depth[i])
			dfs(i);
	init(sc);//并差集初始化
	ll q;
	scanf("%lld",&q);
	while(q--){
		ll x,y;
		scanf("%lld%lld",&x,&y);
		add(belong[x],belong[y]);//更新
	}
	for(ll i=1;i<=m;i++){
		ll x=b[i].x,y=b[i].y;
		if(belong[x]==belong[y])//不是桥
			printf("B");
		else if(fa[belong[y]]==belong[x])//是桥，输入方向为从上到下
			printf("%c",!ans[belong[y]]?'B':(ans[belong[y]]<0?'R':'L'));
		else//是桥，输入方向为从下到上
			printf("%c",!ans[belong[x]]?'B':(ans[belong[x]]>0?'R':'L'));
	}
	return 0;
}
```
