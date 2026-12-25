另一种角度的思考。

称只考虑操作串某个前缀的情况下，会操作出的所有字符串组成的集合为当前集合。

显然任何操作都不会让当前集合中的元素消失。考虑一次 $\text{u}$ 操作会让当前集合多出来哪些元素。

手玩或猜测可以知道只会新增一个比当前最短串更短的串（也就是从开头到现在进行且只进行 $\text{u}$ 操作的那个串）。

证明是容易的，假设我们进行一次 $\text{u}$ 操作：

- 对于进行过至少一次加字符操作的串 $A$，必定有一个恰好比它少进行最后一次加字符操作的串 $B$（其余每个操作都相同）。显然 $B$ 是 $A$ 删掉最后一个字符后形成的串，且 $B$ 已经在当前集合中。

- 对于没有进行过加字符操作的串，显然它们是原串的一个前缀，我们只用关心最短的那个。

既然 $\text{u}$ 操作影响不大，考虑没有 $\text{u}$ 操作怎么做。

这是经典问题，即统计操作串有多少个不同的子序列，参见[这个](https://oi-wiki.org/string/seq-automaton/)。

根据上面的推论，只考虑这样的操作序列就可以生成所有串：枚举分界点 $p$，满足第 $p$ 个操作是 $\text{u}$ 操作或 $p=0$。在 $p$ 及其以前进行且只进行所有 $\text{u}$ 操作，在 $p$ 后不进行任何 $\text{u}$ 操作。

将上面的子序列 DP 倒过来做并前缀和优化就可以 $O(m)$ 计算枚举 $p$ 后后缀的方案数。

唯一的小问题是这样会算重，这很容易解决，强制钦定进行的第一次加字符操作加的字符不等于删完后前缀在原串中的下一个字符即可。

:::info[实现]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e6+10,mod=19260817;
int n,m,ps[26],nxt[N],sum[N],dp[N],sm[26],sma,num[N],ans;
string s,t;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>s>>t;
	s=" "+s,t=" "+t;
	for(int i=1;i<=m;i++){
		num[i]=num[i-1];
		if(t[i]=='u') num[i]++;
	}
	for(int i=0;i<26;i++)
		ps[i]=m+1;
	for(int i=m;i>=1;i--)
		if(t[i]!='u') nxt[i]=ps[t[i]-'A'],ps[t[i]-'A']=i;
	dp[m+1]=sum[m+1]=1;
	for(int i=m;i>=0;i--){
		if(t[i]!='u'&&i>0) dp[i]=(sum[i+1]-sum[nxt[i]+1]+mod)%mod,(sm[t[i]-'A']+=dp[i])%=mod,(sma+=dp[i])%=mod;
		else if(n>=num[i]){
			ans+=sma+1,ans%=mod;
			if(num[i]>0) ans-=sm[s[n-num[i]+1]-'A'],ans=(ans%mod+mod)%mod;
		}
		sum[i]=(sum[i+1]+dp[i])%mod;
	}
	cout<<ans;
	return 0;
}
```
:::
