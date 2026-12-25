我声称 Math + Girl 是 **Math + G**uess **i**t **r**etrieve **l**ook-up-table。

既然这样说，肯定是要打表的，不过还是要进行一点思考：考虑最短最长回文子串的长度。

对于 $m=1$ 显然 $f(S)$ 是 $1$，答案是 $1$。对于 $m\ge3$ 答案是能构造出来 $\texttt{abc..abc..}$ 的，这样 $f(S)$ 是 $1$。我们不可以构造出来长度大于 $1$ 的回文子串显然等价于没有长度为 $2$ 或 $3$ 的回文子串，那么一个等价的条件是：对于任意字符 $s_i$ 满足 $s_i\neq s_{i-1},s_i\neq s_{i-2}$。不难发现，满足条件的字符串个数是 $m\cdot(m-1)\cdot(m-2)^{n-2}$ 的。

考虑 $m=2$ 的情况，我们先打一个表吧：

```
2,2,4,2,12,8,4,2,32,34,36,34,32,32,32,34,36,34,32,32,32,34,36
```

咦，后面怎么循环了？于是你写出代码，交上去，发现：你 AC 了这道题！

我们既然有了结论，那么就好证明了：

对于 $n\ge9$，我们可以构造出来一个循环节：$\texttt{abbaab}$。对于任意长度的 $S$ 这样构造出来的，$f(S)=4$，而 6 个一循环也对应着这个字符串长度，所以后面的循环是必然的，也是正确的。

考虑一些证明：对于 $n\ge 9$，如果存在长度为 $2$ 的回文串，必然存在长度为 $2$ 的连续段，不存在长度为 $3,4$ 的连续段，但连续段两边的一定是相同的字符，形成长度为 $4$ 的回文串，矛盾，对于长度为 $3$ 同理，不存在长度大于 $1$ 的连续段，那么一定是 $\texttt{ababa}$ 的情形，还是矛盾。

对于 $n<9$ 你已经打出来表了，直接套用表即可。证明？你懂大力枚举出来了，管证明干啥？

:::success[code]
```cpp
/**
 * @file A.cpp
 * @author: zifeiwoye
 * @date: 2026-10-05 07:06:00
 * 
 **/
#include<bits/stdc++.h>
using namespace std;

#ifdef ONLINE_JUDGE
#define inline __attribute__((always_inline)) inline
#define debug(x)
#else
#define debug(x) cerr<<#x<<" = "<<(x)<<"\n";
#endif
#define ll long long
#define PII pair<int,int>
#define PLL pair<ll,ll>
#define vct vector
#define pb push_back 
#define int long long

const int MOD=1e9+7;

int n,m,ans[]={2,2,4,2,12,8,4,2,32,34,36,34,32,32,32,34,36,34,32,32,32,34,36};

int qpow(int a,int b)
{
	int res=1;
	while(b)
	{
		if(b&1)
		{
			res=res*a%MOD;
		}
		a=a*a%MOD;
		b>>=1;
	}
	return res;
}

void solve()
{
	cin>>n>>m;
	if(m==1)
	{
		cout<<1<<'\n';
		return;
	}
	if(m>=3)
	{
		if(n==1)
		{
			cout<<m<<'\n';
			return;
		}
		cout<<m*(m-1)%MOD*qpow(m-2,n-2)%MOD<<'\n';
		return;
	}
	if(n>=9)
	{
		n=(n-9)%6+9;
	}
	cout<<ans[n-1]<<'\n';
}

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int T=1;
	cin>>T;
	while(T--)
	{
		solve();
	}
	return 0;
}
/*
2,2,4,2,12,8,4,2,32,34,36,34,32,32,32,34,36,34,32,32,32,34,36
*/
```
:::
