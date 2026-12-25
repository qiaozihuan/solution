### 50 pts

考虑 $n\le 1000$ 的数据。

设 $f_{u,k}$ 表示子树 $u$ 中第 $k$ 层之间两两距离之和。

设 $g_{u,k}$ 表示子树 $u$ 中第 $k$ 层有多少个节点。

设 $h_{u,k}$ 表示子树 $u$ 中第 $k$ 层的所有点到 $u$ 的距离之和。

首先考虑转移 $g$，$g$ 比较好转移，直接从子树中将 $k-1$，求和即可：

$$g_{u,k}\gets \sum_{v\in son_u}g_{v,k-1}$$

初始 $g_{u,0}\gets 1$，转移即可，接下来考虑 $h$，$h$ 可以考虑枚举每一个子树，然后对 $(u,v)$ 这条边所对的权值乘上个数再加上本来到达儿子的贡献：

$$h_{u,k}\gets \sum_{v\in son_u} h_{v,k-1}
+w(u,v)\times g_{v,k-1}$$

最后考虑转移 $f$，实际上 $f$ 是两两子树之间互相到达，以及子树内部互相到达，所以转移为：

$$f_{u,k}\gets \sum_{v\in son_u}f_{v,k-1}+h_{v,k-1}\times (g_{u,k}-g_{v-1,k})+w(u,v)\times g_{v-1,k}\times (g_{u,k}-g_{v-1,k})$$

最后对于每组询问，直接输出 $f_{u,k}$ 即可。

```cpp
#include<bits/stdc++.h>
#define mem(a,x) memset(a,x,sizeof(a))
#define re register
#define il inline
using namespace std;
typedef pair<int,int>PII;
const int N=1e3+5;
const int mod=1e9+7;
int n,m,f[N][N],g[N][N],h[N][N];
vector<PII>G[N];
il void dp(int u,int fa){
	g[u][0]=1;
	for(auto v:G[u]) 
		if(v.first!=fa) dp(v.first,u);
	for(re int k=1;k<=1000;k++)
		for(auto v:G[u])
			if(v.first!=fa) g[u][k]+=g[v.first][k-1],h[u][k]=((h[u][k]+h[v.first][k-1])%mod+1ll*v.second*g[v.first][k-1]%mod)%mod;
	for(re int k=1;k<=1000;k++){
		int sg=g[u][k];
		for(auto v:G[u])
			if(v.first!=fa){
//				if(u==1 && k==2){
//					cout<<v.first<<'\n';
//				}
				f[u][k]=((((f[u][k]+1ll*h[v.first][k-1]*(sg-g[v.first][k-1])%mod)%mod)+1ll*v.second*g[v.first][k-1]%mod*(sg-g[v.first][k-1])%mod)+f[v.first][k-1])%mod;	
			}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(re int i=1,u,v,w;i<n;i++){
		cin>>u>>v>>w;
		G[u].push_back(PII(v,w)),G[v].push_back(PII(u,w));
	}
	dp(1,0);
//	cout<<h[3][1]*(g[1][2]-g[3][1])+3*g[3][1]*(g[1][2]-g[3][1])+f[3][1]<<'\n';
	while(m--){
		int u,k;
		cin>>u>>k;
		cout<<f[u][k]<<'\n';
	}
	return 0;
}
```

### 80 pts

考虑线段树合并，线段树维护的是当前子树内不同深度的点到根节点的距离和以及它们的个数。

考虑如何合并，假设当前正在合并 $x$ 的子树，假设当前已经合并完成的子树为 $u$，即将合并进去的子树为 $v$，考虑它的贡献是什么？实际上等同于从 $u$ 中选择一个点，$v$ 中选择一个点，然后统计它们的距离，可以表示为：

$$\sum_{i\in son_u}\sum_{j\in son_v}dis_i+dis_j-2\times dis_x$$

很显然可以优化，将后面定值求出来，然后求和乘上对方的个数即可。

```cpp
#include<bits/stdc++.h>
#define mem(a,x) memset(a,x,sizeof(a))
#define re register
#define il inline
using namespace std;
typedef pair<int,int>PII;
const int N=1e6+5;
const int mod=1e9+7;
int n,m;
int ans[N],dep[N],dis[N],limit,idx;
int rt[N],ls[N*20],rs[N*20],val[N*20],sum[N*20],sz[N*20];
vector<PII>G[N],que[N];
//il void pushup(int p){
//	sz[p]=sz[ls[p]]+sz[rs[p]];
//}
il void upd(int &p,int l,int r,int x,int v){
	if(!p) p=++idx;
	if(l==r){
		sum[p]=v,sz[p]++;
		return ;
	}
	int mid=l+r>>1;
	if(x<=mid) upd(ls[p],l,mid,x,v);
	else upd(rs[p],mid+1,r,x,v);
//	pushup(p);
}
il int merge(int u,int v,int l,int r,int x){
	if(!u || !v) return u+v;
	if(l==r){
		val[u]=((((((val[u]+val[v])%mod+1ll*sz[u]*sum[v]%mod)%mod+1ll*sz[v]*sum[u]%mod)%mod)-2ll*sz[u]*sz[v]%mod*dis[x]%mod)%mod+mod)%mod;
		sz[u]+=sz[v];
		sum[u]=(sum[u]+sum[v])%mod;
		return u;
	}
	int mid=l+r>>1;
	ls[u]=merge(ls[u],ls[v],l,mid,x),rs[u]=merge(rs[u],rs[v],mid+1,r,x);
	return u;
}
il int query(int p,int l,int r,int k){
	if(!p) return 0;
	if(l==r) return val[p];
	int mid=l+r>>1;
	if(k<=mid) return query(ls[p],l,mid,k);
	return query(rs[p],mid+1,r,k);
}
il int S(int p,int l,int r,int k){
	if(!p) return 0;
	if(l==r) return val[p];
	int mid=l+r>>1;
	if(k<=mid) return S(ls[p],l,mid,k);
	return S(rs[p],mid+1,r,k);
}
il void dfs(int u,int fa){
	dep[u]=dep[fa]+1,limit=max(limit,dep[u]);
	for(auto v:G[u])
		if(v.first!=fa) dis[v.first]=(dis[u]+v.second)%mod,dfs(v.first,u);
}
il void dp(int u,int fa){
	for(auto v:G[u])
		if(v.first!=fa) dp(v.first,u),rt[u]=merge(rt[u],rt[v.first],1,limit,u);
	for(auto x:que[u])
		if(dep[u]+x.second<=limit) ans[x.first]=query(rt[u],1,limit,dep[u]+x.second);
		else ans[x.first]=0;
//	cout<<'x'<<u<<' '<<S(rt[u],1,limit,3)<<'\n';
	upd(rt[u],1,limit,dep[u],dis[u]);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(re int i=1,u,v,w;i<n;i++){
		cin>>u>>v>>w;
		G[u].push_back(PII(v,w)),G[v].push_back(PII(u,w));
	}
	for(re int i=1;i<=m;i++){
		int x,k;
		cin>>x>>k;
		que[x].push_back(PII(i,k));
	}
	dfs(1,0),dp(1,0);
//	cout<<limit<<'\n';
	for(re int i=1;i<=m;i++)
		cout<<ans[i]<<'\n';
	return 0;
}
/*
5 1
1 2 2
1 3 1
2 4 1
2 5 2
2 1

10 1
1 2 1
1 3 3
2 4 2
2 5 2
3 6 3
3 7 1
5 8 2
6 9 1
6 10 3
1 2
*/
```

### 100pts

发现会 MLE，因为我们在线段树合并的时候会开太多的点，删除的点没用后就造成了空间的浪费，考虑将被删除的点用栈存下来，然后新开线段树节点的时候如果能用被删除的点就用删除的点，否则就新开一个点，这样就可以大大节约空间，不过这个做法如果精心构造还是会被卡，但是本题没有被卡，线段树合并实现线性空间还需要其它做法。

```cpp
#include<bits/stdc++.h>
#define mem(a,x) memset(a,x,sizeof(a))
#define re register
#define il inline
using namespace std;
typedef pair<int,int>PII;
const int N=1e6+5;
const int mod=1e9+7;
int n,m;
int ans[N],dep[N],mdep[N],dis[N],limit,idx;
int rt[N],ls[N],rs[N],val[N],sum[N],sz[N],trash[N],top;
vector<PII>G[N],que[N];
il int add(){
	if(!top) return ++idx;
	return trash[top--];
}
il void del(int x){
	ls[x]=rs[x]=sum[x]=val[x]=sz[x]=0,trash[++top]=x;
}
il void upd(int &p,int l,int r,int x,int v){
	if(!p) p=add();
	sz[p]++;
	if(l==r){
		sum[p]=v;
		return ;
	}
	int mid=l+r>>1;
	if(x<=mid) upd(ls[p],l,mid,x,v);
	else upd(rs[p],mid+1,r,x,v);
}
il int merge(int u,int v,int l,int r,int x){
	if(!u || !v) return u+v;
	if(l==r){
		val[u]=((((((val[u]+val[v])%mod+1ll*sz[u]*sum[v]%mod)%mod+1ll*sz[v]*sum[u]%mod)%mod)-2ll*sz[u]*sz[v]%mod*dis[x]%mod)%mod+mod)%mod,sz[u]+=sz[v],sum[u]=(sum[u]+sum[v])%mod,del(v);
		return u;
	}
	int mid=l+r>>1;
	ls[u]=merge(ls[u],ls[v],l,mid,x),rs[u]=merge(rs[u],rs[v],mid+1,r,x),del(v);
	return u;
}
il int query(int p,int l,int r,int k){
	if(!p || !sz[p]) return 0;
	if(l==r) return val[p];
	int mid=l+r>>1;
	if(k<=mid) return query(ls[p],l,mid,k);
	return query(rs[p],mid+1,r,k);
}
il void dfs(int u,int fa){
	mdep[u]=dep[u]=dep[fa]+1,limit=max(limit,dep[u]);
	for(auto v:G[u])
		if(v.first!=fa) dis[v.first]=(dis[u]+v.second)%mod,dfs(v.first,u),mdep[u]=max(mdep[u],mdep[v.first]);
}
il void dp(int u,int fa){
	for(auto v:G[u])
		if(v.first!=fa) dp(v.first,u),rt[u]=merge(rt[u],rt[v.first],1,limit,u);
	for(auto x:que[u])
		if(dep[u]+x.second<=limit && mdep[u]>=x.second+dep[u]) ans[x.first]=query(rt[u],1,limit,dep[u]+x.second);
		else ans[x.first]=0;
	upd(rt[u],1,limit,dep[u],dis[u]);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(re int i=1,u,v,w;i<n;i++){
		cin>>u>>v>>w;
		G[u].push_back(PII(v,w)),G[v].push_back(PII(u,w));
	}
	for(re int i=1;i<=m;i++){
		int x,k;
		cin>>x>>k;
		que[x].push_back(PII(i,k));
	}
	dfs(1,0),dp(1,0);
	for(re int i=1;i<=m;i++)
		cout<<ans[i]<<'\n';
	return 0;
}
```
