点分治好题！这里一定给一个可读性高的点分治代码。

~~据说是雅礼的学长出的哦!~~
## 思路：
:::info[简化题意]{open}
已知权值 $a_i,b_i$，求好的路径的 $b_i$ 的和的最小值。

其中，好的路径满足 $\min_{i=1}^k a_{p_i} \times \sum_{i=1}^k b_{p_i}\ge V$。
:::
考虑点分治。

我们假定有一个点记为 $rt$，那么路径有两种情况：
1. 路径经过 $rt$。
2. 路径不经过 $rt$。

对于这两种情况，我们显然可以先处理情况 $1$。情况 $2$ 的处理，显然可以交给子树来处理。

点分治的思路想明白了，接着就是如何计算了。

我们可以将路径拆为两段：从 $u$ 到 $rt$ 和从 $v$ 到 $rt$。我们记：
- $da=\min_{i=1}^k a_{p_i}$
- $db=\sum_{i=1}^k b_{p_i}$
- $da_u$ 为 $u$ 到 $rt$ 路径上的 $a_i$ 的最小值
- $da_v$ 为 $v$ 到 $rt$ 路径上的 $a_i$ 的最小值
- $db_u$ 为 $u$ 到 $rt$ 路径上的 $b_i$ 的和
- $db_v$ 为 $v$ 到 $rt$ 路径上的 $b_i$ 的和。

于是有一个显然的结论：$da=\min(da_u,da_v),db=db_u+db_v-b_{rt}$。

所以要求变为 $\min(da_u,da_v)\times(db_u+db_v-b_{rt})\ge V$。

我们显然对于处理 $\min(da_u,da_v)$ 并不轻松，于是我们可以想到：设路径的已经加入被选路径的 $da$ 最小值为 $da_2$，现在准备加入的被选路径为 $da_1$，我们把 $da$ 从大到小加入不就可以 $\min(da_1,da_2)=da_1$ 了吗？

再设路径的已经加入被选路径的 $db$ 为 $da_2$，现在准备加入的被选路径为 $db_1$，于是我们通过这个性质化简条件：
$$da_1\times(db_1+db_2-b_{rt})\ge V$$
$$db_1+db_2-b_{rt}\ge \Big\lceil \frac{V}{da_1}\Big\rceil$$
$$db_2\ge \Big\lceil \frac{V}{da_1}\Big\rceil-db_1+b_{rt}$$

非常的 amazing 啊！我们令 $T=\Big\lceil \frac{V}{da_1}\Big\rceil-db_1+b_{rt}$，那么我们只要找到路径满足 $db_2\ge T$ 的 $da$ 最小值。显然我们可以用树状数组来进行后缀查询，只是需要记录最小值和次小值，这里要保证最小值与次小值的根不同，这是为了避免最小值与我们的待加入路径为同一个根，相同用次小值，不同用最小值。

最后我们需要离散化，显然路径长度会大于 $10^9$，但数量并不多，所以离散化来处理树状数组。我们的 $ans$ 显然取 $db_1+db_2-b_{rt}$ 最小值即可，$db_2$ 便是我们树状数组求得东西。

最后我们还有一个坑：就是单点也要判，即 $a_i\times b_i\ge T$ 时，也要让 $ans$ 取 $b_i$ 的最小值。

我觉得讲的很清楚了，相信大家一定可以写出来的。
## code：
:::warning[tips]
考虑到有人可能不认识这两行：
```cpp
edge():v(INF),rot(-1){}//清零专用（不赋值状态下自动赋值）
edge(int v,int r):v(v),rot(r){}//赋值专用
```
1. `edge():v(INF),rot(-1){}`\
其实就是当创建一个类型为 `edge` 的变量时，若不赋值，那么自动赋值，赋的值为 `v=INF,rot=1`。
2. `edge(int v,int r):v(v),rot(r){}`\
   其实就是当创建一个类型为 `edge` 的变量时，若赋值，例如 `edge cur(x,y)`，那么赋的值为 `v=x,rot=y`。
:::
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int NA=2e5+5,INF=1e18;
vector<int> g[NA];
struct node{
	int da,db,id,rot;
}tmp[NA];
bool cmp(node x,node y){
	return x.da>y.da;
}
struct edge{
	int v,rot;
	edge():v(INF),rot(-1){}//清零专用（不赋值状态下自动赋值）
	edge(int v,int r):v(v),rot(r){}//赋值专用
};
vector<int> rec,dis;
edge tr1[NA],tr2[NA];
int m;
int lowbit(int x){
	return x&-x;
}
void modify(int x,int v,int r){
	while(x){
		rec.push_back(x);
		edge t(v,r);
		if(t.v<tr1[x].v){
			if(tr1[x].rot!=t.rot) tr2[x]=tr1[x];
			tr1[x]=t;
		}
		else if(t.v<tr2[x].v&&t.rot!=tr1[x].rot){
			tr2[x]=t;
		}
		x-=lowbit(x);
	}
}
pair<edge,edge> query(int x){
	edge ans1,ans2;
	while(x<=m){
		if(tr1[x].v<ans1.v){
			if(ans1.rot!=tr1[x].rot) ans2=ans1;
			ans1=tr1[x];
		}
		else if(tr1[x].v<ans2.v&&tr1[x].rot!=ans1.rot){
			ans2=tr1[x];
		}
		if(tr2[x].v<ans1.v){
			if(ans1.rot!=tr2[x].rot) ans2=ans1;
			ans1=tr2[x];
		}
		else if(tr2[x].v<ans2.v&&tr2[x].rot!=ans1.rot){
			ans2=tr2[x];
		}
		x+=lowbit(x);
	}
	return {ans1,ans2};
}
int get_rk(int x){
	return lower_bound(dis.begin(),dis.end(),x)-dis.begin()+1;
}
int n,V,rt,maxp,id,tot,ans=INF;
int siz[NA],a[NA],b[NA];
bool vis[NA];
void get_size(int u,int fa){
	siz[u]=1;
	for(auto v:g[u]){
		if(v==fa||vis[v]) continue;
		get_size(v,u);
		siz[u]+=siz[v];
	} 
}
void get_rt(int u,int fa){
	int maxn=0;
	for(auto v:g[u]){
		if(v==fa||vis[v]) continue;
		get_rt(v,u);
		maxn=max(maxn,siz[v]);
	} 
	maxn=max(maxn,tot-siz[u]);
	if(maxn<maxp){
		maxp=maxn;
		rt=u;
	}
}
void get_dis(int u,int fa,int da,int db,int rot){
	tmp[++id]={da,db,u,rot};
	dis.push_back(db);
	for(auto v:g[u]){
		if(fa==v||vis[v]) continue;
		get_dis(v,u,min(da,a[v]),db+b[v],rot);
	}
}
void solve(int u){
	get_size(u,-1);
	tot=siz[u];
	maxp=0x3f3f3f3f;
	get_rt(u,-1);
	id=0;
	dis.clear();
	dis.push_back(b[rt]);
	for(auto v:g[rt]){
		if(vis[v]) continue;
		get_dis(v,rt,min(a[rt],a[v]),b[rt]+b[v],v);
	}
	sort(dis.begin(),dis.end());
	dis.erase(unique(dis.begin(),dis.end()),dis.end());
	m=dis.size();
	sort(tmp+1,tmp+id+1,cmp);
	for(auto i:rec) tr1[i]=tr2[i]=edge();
	rec.clear();
	modify(get_rk(b[rt]),b[rt],0);
	for(int i=1;i<=id;i++){
		auto p=tmp[i];
		int T=(V+p.da-1)/p.da-p.db+b[rt];
		auto [mn1,mn2]=query(get_rk(T));
		int best=INF;
		if(mn1.v!=INF){
			if(mn1.rot!=p.rot){
				best=mn1.v;
			}
			else if(mn2.v!=INF){
				best=mn2.v;
			}
		}
		if(best!=INF){
			ans=min(ans,p.db+best-b[rt]);
		}
		modify(get_rk(p.db),p.db,p.rot);
	}
	int cur=rt;
	vis[cur]=1;
	for(auto v:g[cur]){
		if(vis[v]) continue;
		solve(v);
	}
}
signed main(){
	cin>>n>>V;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		if(a[i]*b[i]>=V){
			ans=min(ans,b[i]);
		}
	}
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	solve(1);
	cout<<ans;
	return 0;
} 
```
