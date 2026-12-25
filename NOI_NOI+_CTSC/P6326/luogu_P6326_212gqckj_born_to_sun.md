### 前言
提供一个不用 dfs 序的方法，如果你觉得 dfn 序理解起来比较困难，可以采纳我的方法。

树形 dp 可以父亲转移到儿子，也可以儿子转移到父亲，但在本题，你将会同时见到两种转移，令你大跌眼镜。

### 思路
前面的点分治就不提了，我们直接跳到背包优化那一步。

设状态 $f_{u,i}$ 为 $u$ 到分治中心的每个点至少都选一个，花费为 $i$ 的最大收益。

转移直接从父亲转移即可，但是这样我们只能维护一条链，无法维护树上连通块。

接下来是**智慧的一步**，设当前节点为 $u$，父亲为 $fa$，儿子为 $v$，我们考虑这样做：
+ 在进入 $u$ 时从 $fa$ 转移
+ 在递归完 $u$ 一个儿子 $v$ 后，将 $f_u$ 的每个位置对 $f_v$ 取 $\max$，即 $f_{u,i}\leftarrow \max(f_{u,i},f_{v,i})$

手玩几组后，你们发现这样就能维护出来连通块的信息了。

时间复杂度：$O(nm\log n\log d)$

咱都知道通常二进制分组比单调队列跑的快对吧，我造了 $T=5,n=500,m=4000,w_i=1,c_i=1,d_i=2000$ 的链都卡不掉。

### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=505;
const int inf=1e9;
vector<int> e[N];
int w[N],c[N],d[N];
struct no{
	int val,cs;
};
vector<no> a[N];
int rt,tot_sz;
int siz[N],vis[N];
int ans;
int n,m;
void find_rt(int u,int ft){
	for(auto v:e[u]){
		if(vis[v]||v==ft) continue;
		find_rt(v,u);
	}
	if(!rt&&siz[u]*2>=tot_sz) rt=u;
}
void find_tot(int u,int ft){
	siz[u]=1;tot_sz++;
	for(auto v:e[u]){
		if(vis[v]||v==ft) continue;
		find_tot(v,u);
		siz[u]+=siz[v];
	}
}
int f[N][4005];
void dfs2(int u,int ft){
	memcpy(f[u],f[ft],sizeof(f[u]));
	for(auto x:a[u]){
		int val=x.val,cs=x.cs;
		for(int i=m;i>=cs;i--) f[u][i]=max(f[u][i],f[u][i-cs]+val);
	}
	for(int i=m;i>=c[u];i--) f[u][i]=f[u][i-c[u]]+w[u];
	for(int i=0;i<c[u];i++) f[u][i]=-inf;
	for(auto v:e[u]){
		if(vis[v]||v==ft) continue;
		dfs2(v,u);
		for(int i=0;i<=m;i++) f[u][i]=max(f[u][i],f[v][i]);
	}
}
void dfs(int u){
	if(vis[u]) return;
	vis[u]=1;
	dfs2(u,0);
	for(int i=0;i<=m;i++) ans=max(ans,f[u][i]);
	for(auto v:e[u]){
		if(vis[v]) continue;
		rt=tot_sz=0;
		find_tot(v,u);find_rt(v,u);
		dfs(rt);
	}
}
void solve(){
	rt=tot_sz=0;
	find_tot(1,0);find_rt(1,0);
	dfs(rt);
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T;cin>>T;
	while(T--){
		for(int i=1;i<=n;i++) vis[i]=0,e[i].clear(),a[i].clear();
		ans=0;
		cin>>n>>m;
		for(int i=1;i<=n;i++) cin>>w[i];
		for(int i=1;i<=n;i++) cin>>c[i];
		for(int i=1;i<=n;i++){
			int sum;cin>>sum;sum--;
			int x=1;
			while(x<=sum){
				a[i].push_back({x*w[i],x*c[i]});
				sum-=x;
				x<<=1;
			}
			if(sum) a[i].push_back({sum*w[i],sum*c[i]});
		}
		for(int i=1;i<n;i++){
			int u,v;cin>>u>>v;e[u].push_back(v);e[v].push_back(u);
		}
		solve();
		cout<<ans<<'\n';
	}
	return 0;
}
```
