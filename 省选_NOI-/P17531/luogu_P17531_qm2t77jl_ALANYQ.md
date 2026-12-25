~~题面不像人写的。~~  
首先想到线性 dp。  
发现两个数在最终序列里的顺序不会改变，因此考虑 $dp_i$ 表示到第 $i$ 个元素时以 $i$ 结尾的序列数量。  
这个时候我们只需要知道 $i$ 前面可以是哪个数就好了。  
凭借惊人的观察力发现总共仅 4 种情况（$o$ 代表数，$…$ 表示随便放）：  
+ $o+o$  
+ $o|(…)+o$  
+ $o+(…)|o$  
+ $o|(…)+(…)|o$  

根据当前位置的运算符递推 $i$ 前面可以放的 $j$。  
记 $s_i$ 为 $i-1$ 与 $i$ 之间的运算符。  
当 $s_i$ 为 $|$ 时，$j$ 满足 $s_{j+1}=+$ 或 $j<lst$（其中 $lst$ 为最大的满足 $s_k=+$ 且 $k<i$ 的 $k$）。  
当 $s_i$ 为 $+$ 时，$j$ 满足 $s_{j+1}=|$ 或 $j=i-1$。  
可以轻松做到 $O(n)$。  
::::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define mpi make_pair
#define fi first
#define se second
#define lb(x) (x&-x)
using namespace std;
const double eps=1e-4;
const int maxn=1e6+10;
const int maxm=1e6+10;
const int INF=1e18;
const int mod=998244353;
int n,dp[maxn],sum[maxn],lst,ans;
string s;
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n >> s;
	s="  "+s;
	int t1=0,t2=0;
	for (int i=1;i<=n;i++)
	{
		if (i==1||s[i]=='|') dp[i]=1;
		if (s[i]=='+') lst=i;
		if (s[i]=='|'&&lst) dp[i]=(dp[i]+sum[lst-1])%mod;
		if (s[i]=='|') dp[i]=(dp[i]+t1)%mod;
		if (s[i]=='+') dp[i]=(dp[i]+t2+dp[i-1])%mod;
		sum[i]=(sum[i-1]+dp[i]*(s[i+1]=='|'))%mod;
		if (i==n||s[i+1]=='|') ans=(ans+dp[i])%mod;
		if (s[i+1]=='|') t2=(dp[i]+t2)%mod;
		if (s[i+1]=='+') t1=(dp[i]+t1)%mod;
	}
	cout << ans;
	return 0;
}
```
::::
