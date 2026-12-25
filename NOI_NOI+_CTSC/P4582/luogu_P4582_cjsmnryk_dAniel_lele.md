分两类讨论。

原来树有两个重心时，对两个子树分别跑 $dp_{i,j}$ 表示 $i$ 子树选择一个大小为 $j$ 的连通块的方案数。可以树上依赖背包 $O(n^2)$。

树有一个重心时，直接跑一遍上述 dp。考虑容斥，钦定某一个子树的大小超过整个连通块的一半。可以使用 dp 反演 $O(n^2)$ 解决。

总复杂度 $O(n^2T)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=10007;
vector<int> vc[5005];
int n,minv,siz[5005];
int dp[5005][5005];
vector<int> rd;
void dfs(int now,int fa){
	siz[now]=1;
	int tmpm=0;
	for(auto v:vc[now]){
		if(v==fa) continue;
		dfs(v,now);
		tmpm=max(tmpm,siz[v]);
		siz[now]+=siz[v];
	}
	tmpm=max(tmpm,n-siz[now]);
	if(tmpm<minv){
		minv=tmpm;
		rd.clear();
	}
	if(tmpm==minv){
		rd.push_back(now);
	}
}
int tmp[5005],pre[5005];
void dfs1(int now,int fa){
	siz[now]=1;
	dp[now][1]=1;
	for(auto v:vc[now]){
		if(v==fa) continue;
		dfs1(v,now);
		memset(tmp,0,sizeof(tmp));
		for(int i=1;i<=siz[now];i++){
			for(int j=0;j<=siz[v];j++){
				tmp[i+j]+=dp[now][i]*dp[v][j];
			}
		}
		siz[now]+=siz[v];
		for(int i=1;i<=siz[now];i++) dp[now][i]=tmp[i]%mod;
	}
	dp[now][0]=1;
}
signed main(){
	int q; cin>>q;
	for(int pp=1;pp<=q;pp++){
		cin>>n;
		for(int i=1;i<=n;i++) vc[i].clear();
		for(int i=1;i<=n;i++) for(int j=0;j<=n;j++) dp[i][j]=0;
		for(int i=1;i<n;i++){
			int u,v; cin>>u>>v;
			vc[u].push_back(v);
			vc[v].push_back(u);
		}
		minv=n;
		dfs(1,0);
		cout<<"Case "<<pp<<": ";
		if(rd.size()==2){
			dfs1(rd[0],rd[1]);
			dfs1(rd[1],rd[0]);
			int ans=0;
			for(int i=1;i<=n;i++){
				(ans+=dp[rd[0]][i]*dp[rd[1]][i])%=mod;
			}
			cout<<ans;
		}
		else{
			dfs1(rd[0],0);
			int rt=rd[0];
			int ans=0;
			for(int i=1;i<=n;i++){
				(ans+=dp[rt][i])%=mod;
			}
			for(auto v:vc[rt]){
				for(int i=1;i<=n;i++) tmp[i]=dp[rt][i];
				for(int i=1;i<=n;i++){
					for(int j=1;i-j>=1;j++){
						(tmp[i]+=mod-tmp[i-j]*dp[v][j]%mod);
					}
					tmp[i]%=mod;
				}
				for(int i=1;i<=n;i++) (tmp[i]+=tmp[i-1])%=mod;
				for(int i=1;i<=n;i++){
					(ans+=mod-tmp[i]*dp[v][i]%mod)%=mod;
				}
			}
			cout<<ans;
		}
		cout<<"\n";
	}
	return 0;
}
```
