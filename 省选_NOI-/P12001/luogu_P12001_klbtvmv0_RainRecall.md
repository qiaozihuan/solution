这里给一个支持单点修改的做法。

考虑将每个 $a_i$ 分解质因数，然后用一个集合存储这些质因数。现在问题转化为了，每次给定一条路径，求路径上所有点的集合的并集大小。

这个问题可以采用树链剖分套线段树维护 bitset 实现，具体来说，用 bitset 存储每个点的集合，再用树链剖分配合线段树维护一条重链上的 bitset 的或和，就可以得到答案。

这个方法应该是支持单点修改的（虽然这题没有），时间复杂度为 $O(\frac{nV\log^2 n}{w\ln V})$，实际上跑的很快，最大点只有 $300+$ 毫秒。


```cpp
#include<bits/stdc++.h>
#define int long long
#define N 100005
#define M 50005
using namespace std;
int n,q,p[N],vis[N],t;
int cnt,son[M],id[M],fa[M],dep[M],siz[M],top[M];
void init(int n){
	for(int i=2;i<=n;++i){
		if(!vis[i])p[++t]=i;
		for(int j=1;j<=t&&p[j]*i<=n;++j){
			vis[p[j]*i]=1;
			if(i%p[j]==0)break;
		}
	}
}
bitset<10000>d[M],b[M],a[M*4];
vector<int>e[M];
void dfs1(int u,int f,int d){
	dep[u]=d;fa[u]=f;siz[u]=1;
	int maxn=-1;
	for(int v:e[u]){
		if(v==f)continue;
		dfs1(v,u,d+1);
		siz[u]+=siz[v];
		if(siz[v]>maxn)maxn=siz[v],son[u]=v;
	}
}
void dfs2(int u,int t){
	id[u]=++cnt;b[cnt]=d[u];top[u]=t;
	if(!son[u])return;
	dfs2(son[u],t);
	for(int v:e[u]){
		if(v!=fa[u]&&v!=son[u])dfs2(v,v);
	}
}
void pushup(int x){
	a[x]=a[x*2]|a[x*2+1];
}
void build(int x,int l,int r){
	if(l==r){
		a[x]=b[l];return;
	}
	int mid=(l+r)>>1;
	build(x*2,l,mid);build(x*2+1,mid+1,r);
	pushup(x);
}
bitset<10000>linshi;
void query(int x,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr){
		linshi|=a[x];return;
	}
	int mid=(l+r)>>1;
	if(ql<=mid)query(x*2,l,mid,ql,qr);
	if(qr>mid)query(x*2+1,mid+1,r,ql,qr); 
}
int qwq(int x,int y){
	linshi.reset();
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		query(1,1,n,id[top[x]],id[x]);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	query(1,1,n,id[x],id[y]);
	return linshi.count();
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	init(N-5);
	cin>>n>>q;
	for(int i=1;i<=n;++i){
		int x;cin>>x;
		for(int j=1;p[j]*p[j]<=x;++j){
			if(x%p[j]==0){
				d[i][j]=1;
				while(x%p[j]==0)x/=p[j];
			}
		}
		if(x!=1)d[i][lower_bound(p+1,p+t+1,x)-p]=1;
	}
	for(int i=1;i<n;++i){
		int u,v;cin>>u>>v;e[u].push_back(v);e[v].push_back(u);
	}
	dfs1(1,0,1);dfs2(1,1);
	build(1,1,n);
	while(q--){
		int u,v;
		cin>>u>>v;
		cout<<qwq(u,v)<<'\n';
	}
	return 0;
}
```
