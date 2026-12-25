首先将最大流转化为最小割，暴力是枚举源点是否可以到达每个点。观察数据发现：$v-u\in[0,k]$ 且 $2\leq k\leq 7$，这说明一个点是否可达只与它前面的几个点有关，状压枚举它前面的点是否可达再计算代价即可。
##### AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=8e4+5;
ll n,m,k,dp[N][1<<8],e[N][10],ans=LONG_LONG_MAX;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m>>k;
	for(ll i=0;i<m;i++){
		ll x,y,w;
		cin>>x>>y>>w;
		e[y][y-x]+=w;
	}
	memset(dp,0x7f,sizeof(dp));
	dp[1][1]=0;
	for(ll i=2;i<=n;i++){
		for(ll j=0;j<(1<<k);j++){
			if(dp[i-1][j]==0x7f7f7f7f7f7f7f7f)continue;
			ll tmp=(j<<1)&((1<<k)-1),s=0;
			for(ll a=1;a<=k;a++){
				if((j>>(a-1))&1){
					s+=e[i][a];
				}
			}
			dp[i][tmp+1]=min(dp[i][tmp+1],dp[i-1][j]);
			dp[i][tmp]=min(dp[i][tmp],dp[i-1][j]+s);
			if(i==n){
				ans=min(ans,dp[i][tmp]);
			}
		}
	}
	cout<<ans;
	return 0;
}
```
