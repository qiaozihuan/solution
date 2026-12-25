来个 $O(n\log n)$ 的点分治。

定义“关键边”为路径两端都为中心的边。

考虑平移找到关键边的条件。

容易发现两边距离应该是相等的，所以两边的点数是相等的。因此，容易发现，关键边两边的关键点点数应该是相等的，所以当点数为奇数时答案为 $1$。

因此，所有的重心一定会是条链。而链又分为两种：

- 链上两点成祖孙关系，令链上从上往下第二个点为 $t$，那么贡献为 $\min\{n-siz_t,siz_u\}$。

- 否则贡献为 $\min\{siz_u,siz_v\}$。

注意此时只算了最多的点数，所以求答案的时候还要取后缀 $\max$，同时，点不一定能均分，所以答案要和 $1$ 取 $\max$。

点分的时候，第一种显然可以直接算，对于第二种，考虑钦定 $\min$。

然后我们要找到 $siz$ 大于等于它的不和它在同一个子树的点中 $dep$ 最大的那一个，开个桶然后维护 $dep$ 的最大和次大保证这两个不在同一个子树内即可。

::::info[code]

```cpp line-numbers
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f 
#define endl '\n'
using namespace std;
const int N=2e5+5;
int n,tot,r,f[N],siz[N],dep[N],top[N];
bool flg[N];
vector<int> G[N];
vector<pair<int,int> > t[N];
void dfs1(int u,int fa){
	siz[u]=1,++tot;
	for(auto v:G[u]){
		if(flg[v]||v==fa) continue;
		dfs1(v,u);
		siz[u]+=siz[v];
	}
}
void dfs2(int u,int fa){
	int mx=tot-siz[u];
	for(auto v:G[u]){
		if(flg[v]||v==fa) continue;
		dfs2(v,u);
		mx=max(mx,siz[v]);
	}
	if(mx<=tot/2) r=u;
}
void dfs(int u,int fa){
	siz[u]=1;
	for(auto v:G[u]){
		if(flg[v]||v==fa) continue;
		top[v]=top[u],dep[v]=dep[u]+1;
		dfs(v,u);
		siz[u]+=siz[v];
	}
	t[siz[u]].emplace_back(make_pair(top[u],dep[u]));
}
void update(int u,int fa){
	f[min(siz[u],siz[r]-siz[top[u]])]=max(f[min(siz[u],siz[r]-siz[top[u]])],dep[u]);
	for(auto v:G[u]){
		if(flg[v]||v==fa) continue;
		update(v,u); 
	}
}
void dfz(int u){
	tot=0,dfs1(u,0),dfs2(u,0);
	dep[r]=1,siz[r]=1;
	for(auto v:G[r]){
		if(flg[v]) continue;
		top[v]=v,dep[v]=dep[r]+1;
		dfs(v,r);
		siz[r]+=siz[v];
	}
	for(auto v:G[r]){
		if(flg[v]) continue;
		update(v,r);
	}
	pair<int,int> p[2];
	p[0]=make_pair(-inf,-inf);
	p[1]=make_pair(-inf,-inf);
	for(int i=siz[r];i;--i) for(auto w:t[i]){
		if(w.first==p[0].first) f[i]=max(f[i],w.second+p[1].second-1);
		else f[i]=max(f[i],w.second+p[0].second-1);
		if(w.second>p[0].second){
			if(p[0].first!=w.first) p[1]=p[0];
			p[0]=w;
		} else if(w.second>p[1].second&&w.first!=p[0].first) p[1]=w;
	}
	for(int i=1;i<=siz[r];++i) t[i].clear(),t[i].shrink_to_fit();
	flg[r]=1;
	for(auto v:G[r]){
		if(flg[v]) continue;
		dfz(v);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1,u,v;i<n;++i){
		cin>>u>>v;
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	dfz(1);
	for(int i=n;i;--i) f[i]=max(f[i],f[i+1]);
	for(int i=1;i<=n;++i)
		if(i&1) cout<<1<<endl;
		else cout<<max(1,f[i>>1])<<endl; 
	return 0;
}
```
::::
