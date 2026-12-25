看讨论区，这题之前是绿题，还是太超模了。

首先，朴素 $dp$ 是 $dp_{i,u,v,w}$ 为前 $i$ 天有 $u$ 天没练习喝汽水，有 $v$ 天没练习猎狐，有 $w$ 天没练习炒股。

但这样绝对过不了，所以尝试优化。

首先，一个常见的优化就是 $u$，$v$，$w$ 里的一个必须为 $0$，所以我们可以记录 $0$，$1$，$2$ 中哪个是 $0$。

但这样是 $O(n^3)$ 的，于是考虑继续找性质优化。

还有一个点，一个项目的熟练度不会第二次为 $0$，因为只要为 $0$ 了不如去练其他项目。

所以我们又发现怠工一个项目 $n$ 天减的熟练度是 $O(n^2)$ 级别的，大约是 $4n^2$ 的样子。

这里我们间隔 $2\sqrt{a_{i,j}}$ 天以上不练习，其实不如第 $i$ 天去练习其他项目。

所以 $u$ 和 $v$ 最优解的最大值为 $200$。

设 $a_{i,j}$ 的最大值为 $W$。

最后再将 $i$ 滚掉，时间复杂度 $O(nW)$，空间复杂度 $O(W)$。

可以过掉。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
int a[10010][3];
int dp[2][210][210][3];
inline void solve(){
	cin>>n;
	for(int i=1;i<=n;i++) for(int j=0;j<3;j++) cin>>a[i][j];
	memset(dp,0,sizeof dp);
	for(int i=1;i<=n;i++){
		memset(dp[i&1],0,sizeof dp[i&1]);
		for(int lu=0;lu<=min(201ll,i);lu++){
			for(int lv=0;lv<=min(201ll,i);lv++){
				for(int w=0;w<3;w++){
					int u=lu+bool(lu),v=lv+bool(lv);
					dp[i&1][u][v][w]=max(dp[i&1][u][v][w],dp[(i&1)^1][lu][lv][w]+a[i][w]-u-v);
					dp[i&1][v][1][(w+1)%3]=max(dp[i&1][v][1][(w+1)%3],dp[(i&1)^1][lu][lv][w]+a[i][(w+1)%3]-1-v);
					dp[i&1][1][u][(w+2)%3]=max(dp[i&1][1][u][(w+2)%3],dp[(i&1)^1][lu][lv][w]+a[i][(w+2)%3]-u-1);
				}
			}
		}
	}
	int ans=0;
	for(int i=0;i<=201;i++) for(int j=0;j<=201;j++) for(int k=0;k<3;k++) ans=max(ans,dp[n&1][i][j][k]);
	cout<<ans<<"\n";
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```
