考虑 $dp_{i,j,k}$ 表示看到 $i$ 位，目前填了 $j$ 个 $1$，上一次填了长度为 $k$ 的 $1$ 连续段。

考虑转移，不难发现只可以转移到 $i'\geq i+k'+1,k'>k$ 的所有 $(i',j+k',k')$ 位置。

考虑用前缀和去刻画这个转移。先转移到 $dp_{i+k+2,j+(k+1),k+1}$，然后要么同时增加 $i',j+k',k'$，要么单独增加 $i'$。

预处理出 $pre_{i,k}$ 表示 $i-k+1\sim i$ 位置这样就可以 $O(n^3)$ 时间/空间解决了。

注意到在以上前缀和优化的转移中，最后一维一直只会有 $k\to k+1$，故一维可以使用滚动数组将空间优化到 $O(n^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
int pre[805][805],dp[2][805][805];
int pos[805],tot;
signed main(){
	string s; cin>>s; int n=s.size(); s=" "+s;
	for(int i=1;i<=n;i++) if(s[i]=='1') pos[++tot]=i;
	for(int i=1;i<=n;i++){
		pre[i][1]=(s[i]=='0');
		for(int j=2;j<=tot&&i+j-1<=n;j++){
			pre[i][j]=pre[i][j-1]+(s[i+j-1]=='0');
		}
	}
	memset(dp,0x3f,sizeof(dp));
	dp[1][1][0]=0;
	dp[1][1][1]=0;
	int ans=1e9;
	for(int k=1;k<=tot;k++){
		memset(dp[(k&1)^1],0x3f,sizeof(dp[(k&1)^1]));
		for(int i=1;i<=n;i++){
			for(int j=k;j<=min(i,tot);j++){
				dp[k&1][i+1][j]=min(dp[k&1][i+1][j],dp[k&1][i][j]);
				dp[(k&1)^1][i+1][j+1]=min(dp[(k&1)^1][i+1][j+1],dp[k&1][i][j]);
				dp[k&1][i][j]+=pre[i-k+1][k];
				if(i+k+2<=n) dp[(k&1)^1][i+k+2][j+(k+1)]=min(dp[(k&1)^1][i+k+2][j+(k+1)],dp[k&1][i][j]);
			}
		}
		for(int i=1;i<=n;i++){
			ans=min(ans,dp[k&1][i][tot]);
		}
	}
	cout<<ans;
	return 0;
}
```
