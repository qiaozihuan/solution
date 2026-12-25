## Analysis

考虑当 $S=\varnothing$ 的时候怎么做。合成 $k$ 需要合成 $0\sim k-1$ 各一个，这个过程要合成 $k-1$，外加合成 $0\sim k-2$ 再加上最终的一步，则步数 $f_k=2f_{k-1}$。合成 $0$ 需要 $1$ 步，故 $f_k=2^k$。

但是现在 $S$ 不一定是 $\varnothing$，所以中间一些步骤是可以省略的。比如 $k=4,S=\{2\}$，此时我们在合成 $4$ 的过程中可以省掉一次合成 $2$，则答案为 $2^4-2^2$。但是由于合成 $4$ 的时候需要的 $2$ 的数量总是有限的，如果 $S$ 中 $2$ 太多了肯定不能全部减掉，于是我们要求出有多少是有用的。对于合成 $k$ 的过程，我们需要 $1$ 个 $k-1$，$2$ 个 $k-2$。而 $k-3$ 我们可以把 $k-1$ 视作新的 $k'$，把 $k-2$ 视作新的 $k''$ 去计算，再加上最后一步拼出 $k$，可以得到递推式 $g_x=(\sum_{y=x+1}^{k-1}g_y)+1$，且 $g_{k-1}=1$。归纳一下不难发现 $g_x=2^{k-x-1}$，且其中 $2^{k-x-2}$ 个是用来合成 $x+1$ 的。

然后我们就顺便推出了当一个大的数被使用后小的数的使用上限会减小多少，答案就是大数用掉的数量的一半（每次数减少容量都会至少乘二，上限的减小量就少乘一个二，不会出现不整除的情况）。每次我们数的使用数量就是容量和出现次数的 $\min$，将这个数乘上 $2^x$，其中 $x$ 为当前的数，就是我们可以少用掉的步数。

实现上的几个细节：

- 特判 $n=1,S={k}$。
- 如果 $0\sim k-1$ 都有出现，再看如果 $k$ 也出现了，花一次消掉；如果没有，直接整个集合合一次。
- 如果使用 map，查找某数是否存在的时候一定**不要**直接拿下标访问，否则会多出来很多 iterator。
- 处理容量的时候是指数量级的，所以一旦容量超过一个 $\infty$ 的阈值（为了避免容量减少的时候小过 $n$，建议不小于 $4n$），之后都将容量设为 $\infty$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
map<int,int> cnt;
int qpow(int b,int p)
{
	int ret=1;
	while(p)
	{
		if(p&1) ret=ret*b%mod;
		b=b*b%mod;
		p>>=1;
	}
	return ret;
}
void solve()
{
	map<int,int> ().swap(cnt);
	int n,k;
	cin>>n>>k;
	for(int i=1;i<=n;i++)
	{
		int x;
		cin>>x;
		if(x<=k) cnt[x]++;
	}
	if(n==1&&cnt.find(k)!=cnt.end())
	{
		cout<<"0\n";
		return;
	}
	if(!cnt.size())
	{
		cout<<qpow(2,k)<<'\n';
		return;
	}
	for(int i=0;i<=k;i++)
	{
		if(i==k)
		{
			if(cnt.find(k)!=cnt.end())
			{
				cout<<"2\n";
				return;
			}
			else
			{
				cout<<"1\n";
				return;
			}
		}
		if(cnt.find(i)==cnt.end()) break;
	}
	auto it=prev(cnt.end());
	int lst=k-1,nd=1,ans=qpow(2,k),lc=0;
	while(1)
	{
		auto [num,c]=*it;
		if(num==k) goto E;
		if(nd!=1e9)
		nd=min((int)1e9,(nd<<min(lst-num,21ll))-(lst==num?0:(lc<<min(lst-num-1,20ll))));
		c=min(c,nd);
		lc=c;
		ans-=c*qpow(2,num)%mod;
		(ans+=mod)%=mod;
		lst=num;
		E:;
		if(it==cnt.begin()) break;
		it--;
	}
	cout<<ans<<'\n';
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int t;
	cin>>t;
	while(t--) solve();
}
