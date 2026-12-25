最大团 $O(2^{\frac{n}{2}})=O(1.41421^n)$ 算法。

将每个点的所有边直接有连边的点二进制压位，设与 $u$ 有连边的点集为 $E_u$。

最大独立集可以看作反图的最大团。

对于最大团问题我们可以尝试双向搜索。

可以尝试求出前半部分每个子集的子集的最大团数量。

然后搜后半部分就可以直接询问了。

解决这个问题之后，计数就是很简单的了。

  可以通过每次加入一个状态的 lowbit，进行 $O(2^n)$ 对于前半部分和后半部分都求出每个子集是否构成最大团。

于是发现第一个部分很难做，因为处理这种问题的一般方法是 $O(2^nn)$ 的高维前缀和。

但我们也可以用 lowbit 来做，可以分为两种转移来递推：

1. 没有含有 lowbit 的最大团。

2. 含有 lowbit 的最大团。

对于第一种，$S$ 可以直接从 $S-\operatorname{lowbit}$ 递推。

对于第二种，可以通过 $S-\operatorname{lowbit}$ 与 $E_{\operatorname{lowbit}}$ 的交集转移。

于是就可以 $O(2^{\frac{n}{2}})$。

注意集合大小为 50，有些数组要开 `long long`，但绝对不能全开。

```cpp
#include<bits/stdc++.h>
using namespace std;
int dp[1<<25],num[1<<25],f[1<<25],lg[1<<25];
int g[1<<25],t[1<<25];
#define int long long
int n,m,mid;
int e[60];
inline void solve(){
	memset(dp,0,sizeof dp),memset(f,0,sizeof f),memset(g,0,sizeof g),memset(t,0,sizeof t),memset(num,0,sizeof num);
	mid=n>>1;
	for(int s=2;s<(1ll<<mid);s++) lg[s]=lg[s>>1]+1;
	f[0]=1,num[0]=1;
	for(long long s=1;s<(1ll<<mid);s++){
		int lb=lg[s&-s];
		if((e[lb]&(s^(1ll<<lb)))==(s^(1ll<<lb))) f[s]=f[s^(1ll<<lb)];
		dp[s]=(f[s] ? s : 0);
		int SIZ1=__builtin_popcountll(dp[s^(1ll<<lb)]),SIZ2=__builtin_popcountll(dp[e[lb]&(s^(1ll<<lb))]|(1ll<<lb));
		if(SIZ1>__builtin_popcountll(dp[s])) dp[s]=dp[s^(1ll<<lb)],num[s]=num[s^(1ll<<lb)];
		else if(SIZ1==__builtin_popcountll(dp[s])) num[s]+=num[s^(1ll<<lb)];
		if(SIZ2>__builtin_popcountll(dp[s])) dp[s]=dp[e[lb]&(s^(1ll<<lb))]|(1ll<<lb),num[s]=num[e[lb]&(s^(1ll<<lb))];
		else if(SIZ2==__builtin_popcountll(dp[s])) num[s]+=num[e[lb]&(s^(1ll<<lb))];
	}
	int tmid=n-mid;
	for(int s=2;s<(1ll<<tmid);s++) lg[s]=lg[s>>1]+1;
	g[0]=1,t[0]=(1ll<<mid)-1;
	int S=0,cnt=0;
	for(long long s=0;s<(1ll<<tmid);s++){
		int lb=lg[s&-s];
		if(((e[lb+mid]>>mid)&(s^(1ll<<lb)))==(s^(1ll<<lb))) g[s]=g[s^(1ll<<lb)];
		t[s]=(((e[lb+mid]>>mid)<<mid)^e[lb+mid])&t[s^(1ll<<lb)];
		if(s==0) g[s]=1,t[s]=(1ll<<mid)-1;
		if(g[s]){
			int p=dp[t[s]];
			if(__builtin_popcountll(S)<__builtin_popcountll(p)+__builtin_popcountll(s)) S=p+(s<<mid),cnt=num[t[s]];
			else if(__builtin_popcountll(S)==__builtin_popcountll(p)+__builtin_popcountll(s)) cnt+=num[t[s]];
		}
	}
	cout<<__builtin_popcountll(S)<<" "<<cnt<<"\n";
	for(int i=0;i<n;i++) if(S&(1ll<<i)) cout<<i+1<<" ";
	cout<<"\n";
}
signed main() {
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		u--,v--;
		e[u]|=(1ll<<v),e[v]|=(1ll<<u);
	}
	solve();
	for(int i=0;i<n;i++) e[i]=((1ll<<n)-1)^e[i];
	solve();
	return 0;
}
```
