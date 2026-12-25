为什么大家都写的是 dp 啊。

考虑记忆化搜索，我们显然必须得知道最大独立集的大小，问题问的是求正确率，因为要同时知道两个，所以开个 `pair` 记忆化。

然后的话这里我陷入了一个误区，我最先用的状态 $state$ 表示的是加入排列的状态，然后发现我不知道那些是在独立集里面的，导致复杂度退化到了 $O(n^23^n)$。

其实本质上不加入独立集的点是无用的，我们只需要知道加入独立集中的点，所以 $state$ 表示的是加入独立集中的点。

然后暴力枚举每个点就行了，注意只需要统计可以加入独立集的点，注意直接计数的时候，如果独立集加入不了，变成 $\dfrac{0}{0}$，此时其实概率应该是 $1$，特判一下即可。

另外，由于我太菜了，我只会写 $O(n^22^n)$ 的时间复杂度的代码，不过空间复杂度是 $O(2^n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
inline int qpow(int a,int b){
	int s=1;
	while(b){
		if(b&1) s=s*a%mod;
		a=a*a%mod,b>>=1;
	}
	return s;
}
pair<int,int> dp[1<<20];
int n,m;
bool f[25][25],vis[1<<20];
pair<int,int> dfs(int state){
	if(vis[state]) return dp[state];
	int cnt1=0,cnt2=0,mx=0;
	vis[state]=1;
	for(int i=1;i<=n;++i) if(!(state&(1<<i-1))){
		bool flg=1;
		for(int j=1;j<=n;++j) if((state&(1<<j-1))&&f[i][j]){
			flg=0;
			break;
		}
		if(flg){
			++cnt1;
			pair<int,int> p=dfs(state|(1<<i-1));
			++p.second;
			if(p.second>mx) cnt2=0,mx=p.second;
			if(p.second==mx) cnt2=(cnt2+p.first)%mod;
		}
	}
	if(!cnt1) return dp[state]=make_pair(1,0);
	return dp[state]=make_pair(cnt2*qpow(cnt1,mod-2)%mod,mx);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	while(m--){
		int u,v;
		cin>>u>>v;
		f[u][v]=f[v][u]=1;
	}
	cout<<dfs(0).first<<endl;
	return 0;
}
```
