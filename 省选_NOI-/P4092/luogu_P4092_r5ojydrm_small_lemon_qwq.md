树剖、LCT、离线见鬼去吧。

只需要普通的 dfs 序以及树上前缀和（差分）就可以了。

考虑树上前缀和，有标记为 $0$，否则为标记次数，显然用树状数组维护。

修改就是将节点 $u$ 的所有子树的前缀和值加 $1$，树状数组区间加即可，所以这里用的树状数组是区间加，单点查询的树状数组。

考虑查询，比较暴力的方法是二分答案与 $u$ 的深度差，再用类似倍增法 LCA 的方式得到当前二分的答案是那个点，直接差分判断即可，时间复杂度是 $\operatorname{O}(n\log^2n)$。

但实际上不用这么麻烦，倍增法 LCA 的最后一步就是直接贪心，如果直跳向上 $2^i$ 步不是答案，那就让 LCA 的两个点同时往上跳 $2^i$ 步（$i$ 从大到小枚举），这里也可以用一样的方式来求，但时间复杂度就还是 $\operatorname{O}(n\log^2n)$，因为查询需要时间，不过也能过。

用分块可以做到 $\operatorname{O}(n\sqrt n)$，但我没写。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,f[100005][18],sz[100005],dep[100005],pos[100005],cnt;
vector<int>g[100005];
void dfs(int x,int fa){
	pos[x]=++cnt;
	f[x][0]=fa;
	sz[x]=1;
	for(auto y:g[x]){
		if(y==fa)continue;
		dep[y]=dep[x]+1;
		dfs(y,x);
		sz[x]+=sz[y];
	}
}
int t[100005];
inline void add(int x,int d){
	while(x<=n){
		t[x]+=d;
		x+=x&-x;
	}
}
int ask(int x){
	int ans=0;
	while(x){
		ans+=t[x];
		x-=x&-x;
	}
	return ans;
}
inline void update(int l,int r,int c){
	add(l,c);
	add(r+1,-c);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<n;i++){
		int x,y;
		cin>>x>>y;
		g[x].push_back(y);
		g[y].push_back(x);
	}
	dep[1]=1;
	dfs(1,1);
	add(1,1);
	for(int i=1;i<=__lg(n);i++){
		for(int j=1;j<=n;j++){
			f[j][i]=f[f[j][i-1]][i-1];
		}
	}
	while(m--){
		char op;
		int u;
		cin>>op>>u;
		if(op=='C'){
			update(pos[u],pos[u]+sz[u]-1,1);
		}else if(op=='Q'){
			for(int i=__lg(dep[u]);i>=0;--i){
				if(ask(pos[f[u][i]])==ask(pos[u])){
					u=f[u][i];
				}
			}
			cout<<u<<"\n";
		}
	}
	return 0;
}
```
