容易发现，最多只和一个位于它东边的城市直接通过公路相连等价于形成一棵树。

原题等价于把树剖成若干条链，使得链不交，求所有点到根经过链外的边的最大值的最小值，以及取到最小值的方案。

这个模型和树剖一样，于是可以使用树剖经典结论：一个点只需要经过 $O(\log n)$ 条轻链就可以到达根，于是第一问答案不超过 $O(\log n)$。

接下来可以考虑一个 $dp_{i,j,0/1/2}$ 表示 $i$ 号点，子树内最多经过轻链数为 $j$，目前点往下接了 $0/1/2$ 条链。接了 $0/1$ 条链可以继续连接父亲，而 $2$ 条链不可以。

找到第一个 $dp_{1,j,0/1/2}$ 不为零的 $j$ 输出，这样只能得 $90$ 分。原因是有一个 $Q=2$。于是考虑新加一个 $vis_{i,j,0/1/2}$ 表示有没有方案即可。

总复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define s(i,j) ((i-1)*n+j)
#define mid ((l+r)>>1)
#define add(i,j) ((i+j)>=mod?i+j-mod:i+j)
using namespace std;
vector<int> vc[100005];
int mod;
int dp[100005][21][3],vis[100005][21][3];
void dfs(int now,int fa){
	for(int i=0;i<=20;i++) dp[now][i][0]=vis[now][i][0]=1;
	for(auto v:vc[now]){
		if(v==fa) continue;
		dfs(v,now);
		for(int i=0;i<=20;i++){
			int tmp0=0,tmp1=0,tmp2=0;
			(tmp1+=dp[now][i][0]*(dp[v][i][0]+dp[v][i][1]))%=mod;
			(tmp2+=dp[now][i][1]*(dp[v][i][0]+dp[v][i][1]))%=mod;
			if(i!=0){
				(tmp0+=dp[now][i][0]*(dp[v][i-1][0]+dp[v][i-1][1]+dp[v][i-1][2]))%=mod;
				(tmp1+=dp[now][i][1]*(dp[v][i-1][0]+dp[v][i-1][1]+dp[v][i-1][2]))%=mod;
				(tmp2+=dp[now][i][2]*(dp[v][i-1][0]+dp[v][i-1][1]+dp[v][i-1][2]))%=mod;
			}
			dp[now][i][0]=tmp0,dp[now][i][1]=tmp1,dp[now][i][2]=tmp2;
			tmp0=0,tmp1=0,tmp2=0;
			tmp1|=vis[now][i][0]&(vis[v][i][0]|vis[v][i][1]);
			tmp2|=vis[now][i][1]&(vis[v][i][0]|vis[v][i][1]);
			if(i!=0){
				tmp0|=vis[now][i][0]&(vis[v][i-1][0]|vis[v][i-1][1]|vis[v][i-1][2]);
				tmp1|=vis[now][i][1]&(vis[v][i-1][0]|vis[v][i-1][1]|vis[v][i-1][2]);
				tmp2|=vis[now][i][2]&(vis[v][i-1][0]|vis[v][i-1][1]|vis[v][i-1][2]);
			}
			vis[now][i][0]=tmp0,vis[now][i][1]=tmp1,vis[now][i][2]=tmp2;
		}
	}
}
signed main(){
	int n,m; cin>>n>>m>>mod;
	for(int i=1;i<=m;i++){
		int u,v; cin>>u>>v;
		vc[u].push_back(v);
		vc[v].push_back(u);
	}
	if(m!=n-1){
		cout<<"-1\n-1";
		return 0;
	}
	dfs(1,0);
	for(int i=0;i<=20;i++){
		if(vis[1][i][0]|vis[1][i][1]|vis[1][i][2]){
			cout<<i<<"\n"<<(dp[1][i][0]+dp[1][i][1]+dp[1][i][2])%mod;
			break;
		}
	}
	return 0; 
}
```
