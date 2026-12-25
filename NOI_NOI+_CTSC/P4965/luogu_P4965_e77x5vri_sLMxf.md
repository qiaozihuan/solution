> 给定一个字符串 $s$ 和一个操作序列 $t$，其中只会有退格操作 `u` 或者添加字母（一个大写字母）。如果每次操作都有概率失效，最后可能得到的字符串数量。答案对 $19260817$ 取模。

考虑使用 DP 解决这个问题，不难得到记 $dp_i$ 表示完成前 $i$ 个操作，
### 添加字母
考虑前 $i-1$ 个生成的所有字符串再加一个字母都是一个新的方案，加上没打出来的方案数，所以 $dp_i=2dp_{i-1}$。

但是这样子会有重复，比如操作 `AA`，可能第一个 `A` 没打出来，第二个 `A` 打出来了最后生成的字符串是 `A`；也有可能第一个打出来第二个没打出来，也生成了 `A`。

所以需要减去上一次出现字母时的方案数。记 $lst_i$ 表示上一次出现字母 $i$ 的位置，则 $dp_i=2dp_{i-1}-dp_{lst_i}$。
### 退格操作
如果前面打出来一个字符，退格，相当于没有打出来字符，也没有退格。所以退格有效当且仅当减去了初始的字符串，贡献了一个新的字符串。

也就是 $dp_i=dp_{i-1}+1$。需要特别判断字符串被删完的情况。
### 优化
其实吧根本不需要建立 $dp$ 数组，只需要记录每个字母最后一次出现的位置的答案即可。

而对于退格操作，其相当于被删掉的位置上的字母。

时间复杂度 $O(n+m)$，空间复杂度 $O(|\Sigma|)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=35,mod=19260817;
int dp[N];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,m,ans=1,cnt=0;string s,t;
	cin>>n>>m>>s>>t;cnt=n;
	s=" "+s,t=" "+t;
	for(int i=1;i<=m;i++)
		if('A'<=t[i]&&t[i]<='Z')
		{
			int res=dp[t[i]-'A'];
			dp[t[i]-'A']=ans;
			ans=(2*ans-res+mod)%mod;
		}
		else
		{
			if(!cnt) continue;
			dp[s[cnt]-'A']=(dp[s[cnt]-'A']+1)%mod;
			ans=(ans+1)%mod;
			cnt--;
		}
	cout<<ans<<'\n';
	return 0;
}
```
