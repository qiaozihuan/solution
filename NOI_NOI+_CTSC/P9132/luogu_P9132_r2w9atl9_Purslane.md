# Solution

显然如果 $k \ge \sqrt n$，我们最多选 $\sqrt n$ 个连通块。因此可以做一个 $O(n \sqrt n)$ 的树形背包，记录 $k$ 个连通块。

$k< \sqrt n$ 时，做一个 $O(n)$ 的简单背包也就行了。

整体复杂度 $O(n \sqrt n)$。

卡常。放弃递归，直接排到 DFS 序上做即可，能过。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10;
int n,sze[MAXN],ans[MAXN],dfn[MAXN],tot,rev[MAXN],fa[MAXN];
vector<int> G[MAXN],T[MAXN];
string S;
int g[MAXN][2];
vector<int> dp[MAXN][2];
void dfs1(int k) {
	ffor(u,1,n) {
		g[u][0]=g[u][1]=0x3f3f3f3f;
		if(S[u]=='0') g[u][0]=0,g[u][1]=1;
		else g[u][1]=1;
	}
	roff(mzx,n,1) {
		int v=rev[mzx],u=fa[v];
		g[v][0]=min(g[v][0],g[v][1]+k);
		g[u][1]=min(g[u][1]+g[v][0],g[u][1]+g[v][1]),g[u][0]+=g[v][0];
	}
	return ;
}
const int B=120;
int tmp[B+2][2];
void dfs(int u,int f) {
	dfn[u]=++tot,rev[tot]=u,fa[u]=f;
	ffor(i,0,1) dp[u][0].push_back(0x3f3f3f3f),dp[u][1].push_back(0x3f3f3f3f);
	if(S[u]=='0') dp[u][0][0]=0,dp[u][1][1]=1;
	else dp[u][1][1]=1;
	sze[u]=1;
	for(auto v:G[u]) if(v!=f) {
		T[u].push_back(v);
		dfs(v,u);
		memset(tmp,0x3f,sizeof(tmp));
		ffor(i,0,min(B,sze[u])) ffor(j,0,min(B-i,sze[v])) ffor(o1,0,1) ffor(o2,0,o1) if(i+j>=o2) tmp[i+j-o2][o1]=min(tmp[i+j-o2][o1],dp[u][o1][i]+dp[v][o2][j]);
		sze[u]+=sze[v];
		dp[u][0].resize(min(sze[u],B)+1),dp[u][1].resize(min(sze[u],B)+1);
		vector<int> ().swap(dp[v][0]);
		vector<int> ().swap(dp[v][1]);
		ffor(j,0,min(sze[u],B)) dp[u][0][j]=tmp[j][0],dp[u][1][j]=tmp[j][1];
	}
	ffor(i,0,min(sze[u],B)) dp[u][0][i]=min(dp[u][0][i],dp[u][1][i]);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>S,S="&"+S;
	ffor(i,1,n-1) {int u,v;cin>>u>>v,G[u].push_back(v),G[v].push_back(u);}
	dfs(1,0);
	ffor(i,1,n/B) dfs1(i),ans[i]=g[1][0];
	ffor(i,n/B+1,n) {
		ans[i]=INT_MAX;
		ffor(j,1,dp[1][0].size()-1) ans[i]=min(ans[i],dp[1][0][j]+j*i);	
	}
	ffor(i,1,n) cout<<ans[i]<<'\n';
	
	return 0;
}
```
