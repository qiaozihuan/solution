斯坦纳树板子。

根据题目，$k$ 只有 $5$，故而我们状压的时候就可以考虑把关键点状态加进去。

设 $dp_{i,j}$ 表示选择 $i$ 个边，关键点是否选择的二进制状态为 $j$，并且以 $i$ 为生成树的端点，保证关键点是联通的，最小权值是多少。

考虑两棵残血生成树，将他们合并，可以考虑松弛，这个操作形如用 $dp_{k,j}$ 去更新 $dp_{i,j}$，松弛操作显然可以最短路优化。

式子：$dp_{i,j}=\min(dp_{i,j},dp_{k,j}+w)$，$w$ 是边权。

还有一种情况，用 $j$ 的一个子集去更新 $dp_{i,j}$。

式子：$dp_{i,j}=\min(dp_{i,j},dp_{i,jj}+dp_{i,j xor jj})$，其中 $jj$ 是 $j$ 的子集。

枚举子集考虑用二进制。

另外，这个题貌似要卡常，最短路用 $dij$ 的话最好手写堆。


```cpp
#include<iostream>
#include<vector>
#include<queue>
#include<cstring>
#define pii pair<long long,int>
using namespace std;
int n,m,k,u,v,w,p[6];
long long dp[1<<6][200001];
bool vis[200001];
struct dui{
	int x;
	long long dis;
	inline friend bool operator <(const dui &a,const dui &b){
		return a.dis>b.dis;
	}
};
priority_queue<dui> qq;
vector<pair<int,int> > z[200001];
void dij(int x){
	memset(vis,0,sizeof(vis));
	while(qq.size()){
		dui info=qq.top();
		qq.pop();
		int f=info.x;
		if(vis[f])continue;
		vis[f]=true;
		for(auto zhc:z[f]){
			int u=zhc.first,w=zhc.second;
			if(dp[x][u]>dp[x][f]+w){
				dp[x][u]=dp[x][f]+w;
				qq.push((dui){u,dp[x][u]});
			}
		}
	}
}
inline int read(){int x=0,f=1;char ch=getchar();while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}return x*f;}void solve(){
	n=read(),k=read(),m=read();
	memset(dp,127/3,sizeof(dp));
	long long b=dp[0][0];
	for(short i=1;i<=k;i++){
		p[i]=read();
		dp[1<<i-1][p[i]]=0;
	}
	for(int i=1;i<=m;i++){
		u=read(),v=read(),w=read();
		z[u].push_back(make_pair(v,w));
		z[v].push_back(make_pair(u,w));
	}
	for(short mask=1;mask<(1<<k);mask++){
		for(int i=1;i<=n;i++){
			for(int mask2=mask&(mask-1);mask2;mask2=(mask2-1)&mask){
				dp[mask][i]=min(dp[mask][i],dp[mask2][i]+dp[mask^mask2][i]);
			}
			if(dp[mask][i]<b){
				qq.push((dui){i,dp[mask][i]});
			}
		}dij(mask);
	}
	long long ans=10000000000000;
	for(int i=1;i<=n;i++) ans=min(ans,dp[(1<<k)-1][i]);
	cout<<ans<<'\n';
}signed main(){solve();return 0;}
```
