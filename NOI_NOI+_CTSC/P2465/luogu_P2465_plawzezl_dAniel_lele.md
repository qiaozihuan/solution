首先计算出每个点新建一个部门集合 $S$ 时需要的花费以及包含部门集合 $S$ 时带来的收益。

考虑 $dp_{i,S}$ 表示看到 $i$ 点的子树，包含 $S$ 部门集合的最大收益。转移可以 $3^p$ 合并各个子树，$3^p$ 添加部门。

总复杂度 $O(n3^p)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define lowbit(i) (i&(-i))
#define add(i,j) ((i+j>=mod)?i+j-mod:i+j)
using namespace std;
int dp[105][5005];
int f[5005],val[105][15];
vector<int> vc[5005];
int pr[5005],tmpv[5005],p,to[5005];
void dfs(int now,int fa){
	dp[now][0]=0;
	for(auto v:vc[now]){
		if(v==fa) continue;
		dfs(v,now);
		for(int j=0;j<(1<<p);j++) to[j]=-1e18;
		for(int j=0;j<(1<<p);j++){
			for(int i=j;;i=(i-1)&j){
				to[j]=max(to[j],dp[now][i]+dp[v][i^j]);
				if(!i) break;
			}
		}
		for(int j=0;j<(1<<p);j++) dp[now][j]=to[j];
	}
	for(int i=0;i<(1<<p);i++){
		tmpv[i]=0;
		for(int j=1;j<=p;j++) tmpv[i]+=((i>>(j-1))&1)*val[now][j];
	}
	for(int j=0;j<(1<<p);j++) to[j]=-1e18;
	for(int j=0;j<(1<<p);j++){
		for(int i=j;;i=(i-1)&j){
			to[j]=max(to[j],dp[now][i]-tmpv[i^j]);
			if(!i) break;
		}
	}
	for(int j=0;j<(1<<p);j++) dp[now][j]=to[j]+pr[j];
}
signed main(){
	int n; cin>>n>>p;
	for(int i=1;i<=n;i++) for(int j=0;j<(1<<p);j++) dp[i][j]=-1e18;
	for(int i=1;i<n;i++){
		int u,v; cin>>u>>v;
		vc[u].push_back(v);
		vc[v].push_back(u);
	}
	for(int i=1;i<=n;i++) for(int j=1;j<=p;j++) cin>>val[i][j];
	int t; cin>>t;
	while(t--){
		int g,v; cin>>g>>v; int sta=0;
		while(v--){
			int c; cin>>c;
			sta|=(1<<(c-1));
		}
		pr[sta]+=g;
	}
	for(int i=1;i<=p;i++) for(int j=0;j<(1<<p);j++) if((j>>(i-1))&1) pr[j]+=pr[j^(1<<(i-1))];
	dfs(1,0);
	cout<<dp[1][(1<<p)-1];
	return 0;
}
```
