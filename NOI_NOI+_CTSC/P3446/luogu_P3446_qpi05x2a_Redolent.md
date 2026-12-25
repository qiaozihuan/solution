简单 dp。代价是相邻两个串的长度差的绝对值，因此可以想到把上一次的决策点记进状态里。设 $dp_{i,j}$ 表示当前到 $i$，上一次在 $j$，有转移：

$$
dp_{i,j}=\min\limits_{k<j}\{dp_{j,k}+|(s_i-s_j+i-j-1)-(s_j-s_k+j-k-1)|\}
$$

由于 $s_i$ 单调递增，所以绝对值的变化点单调递减。直接对于每个 $j$ 维护一个指针表示当前转移，维护前后缀 $\min$ 即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N=2e3+3;
int n,m,dp[N][N],p[N],a[N];
long long s[N],pre[N][N],suf[N][N];
void solve(){
	cin>>m>>n;
	for(int i=1;i<=n;i++)cin>>a[i],s[i]=s[i-1]+a[i];
	for(int i=1;i<=n;i++)p[i]=i-1;
	memset(dp,0x3f,sizeof(dp)),memset(pre,0x3f,sizeof(pre)),memset(suf,0x3f,sizeof(suf));
	dp[0][0]=pre[0][0]=suf[0][0]=0;
	for(int i=1;i<=n;i++){
		if(s[i]+i-1<=m)dp[i][0]=0;
		for(int j=i-1;j>=1;j--){
			int x=s[i]-s[j]+i-j-1;
			if(x>m)break;
			while(p[j]>=0&&s[j]-s[p[j]]+j-p[j]-1<=x)p[j]--;
			if(p[j]>=0)dp[i][j]=min(pre[j][p[j]]-x,suf[j][p[j]+1]+x);
			else dp[i][j]=suf[j][p[j]+1]+x;
		}pre[i][0]=dp[i][0]+s[i]-s[0]+i-1;
		for(int j=1;j<i;j++)pre[i][j]=min(pre[i][j-1],dp[i][j]+(s[i]-s[j]+i-j-1));
		for(int j=i-1;j>=0;j--)suf[i][j]=min(suf[i][j+1],dp[i][j]-(s[i]-s[j]+i-j-1));
	}
	int ans=1e9;
	for(int i=0;i<n;i++)ans=min(ans,dp[n][i]);
	cout<<ans<<'\n';
}
signed main(){
	clock_t _st=clock();
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int t=1;
	while(t--)solve();
	clock_t _ed=clock();
	cerr<<(_ed-_st)*1.0/CLOCKS_PER_SEC<<'\n';
	return 0;
}
```
