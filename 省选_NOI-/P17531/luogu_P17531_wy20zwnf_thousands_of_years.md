## solution
感觉样例给好一点就好了。

考虑直接去算考虑合法的集合，我们发现 $|$ 的情况，在只有 $1$ 个时，是选择删除左右两边的跟它相连的任意区间，如果有多个，推广一下也就知道满足任意删除连续段的一侧必须有 $|$，且 $|$ 的一侧必须有任意删除连续段的情况是成立的。

考虑去写一个 $dp_i$ 设为考虑到了 $i$ 个点，第 $i$ 点必须保留下来的方案数。再考虑维护两个变量 $sum,res$，分别为总方案数和左侧是 $|$ 的方案数，然后转移就是如果当前点是 $|$ 的右侧，那么就是可以任意往左删除，用 $sum-dp_i$ 转移给即可，减去 $dp_i$ 是因为必须删除左侧节点，否则是 $res+dp_i$ 转移。

写出来发现不对，搓一个 hack 数据。
```cpp
3
||
```
答案是 $3$ 啊，发现我们多算了 $[1,3]$，在往左删除时的转移中需要加入条件区间内不能够全部为 $|$，原理也是很简单，每次会 $|$ 操作会至少删除 $1$ 个点，全部为 $|$ 会导致数量不够给它删。

那么我们多记一个 $suf$ 变量，维护当前所在 $|$ 连续段中的转移的 $dp$ 值，转移变成 $sum-suf$ 即可。
::::info[code]
```cpp
#include<bits/stdc++.h>
#define endl "\n"
#define int long long
using namespace std;
const int N=1e6+9,inf=1e9,mod1=1e9+7,mod2=1e9+9,mod=998244353;
int n,dp[N];
char ch[N];
void solve()
{
	cin>>n;
	for(int i=1;i<n;i++)
		cin>>ch[i];
	int res=0,sum=1,suf=0;
	dp[0]=1;
	dp[1]=1;
	sum+=1;
	if(ch[1]=='|')
		res+=1,suf+=1;
	for(int i=1;i<n;i++)
	{
		if(ch[i]=='|'){
			dp[i+1]=(sum-suf)%mod;/*往左删*/
		}
		else
		{
			dp[i+1]=(res+dp[i])%mod;/*往右删*/
		}
		sum+=dp[i+1];
		if(ch[i+1]=='|')
			(res+=dp[i+1])%=mod,(suf+=dp[i+1])%=mod;
		else
			suf=0;
	}
	dp[n+1]=(res+dp[n])%mod;
	cout<<dp[n+1];
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int T=1;
	while(T--)
	{
		solve();
	}
	return 0;
}
```

::::
