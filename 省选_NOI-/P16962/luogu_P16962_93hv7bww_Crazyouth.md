## Analysis

若存在前缀 $\gcd$ 等于后缀 $\gcd$，显然它们应该都等于全局 $\gcd$，那么不妨先给所有数除掉全局 $\gcd$，题目变为没有位置的前后缀 $\gcd$ 均为 $1$。

把上面的描述换个说法。对于重排后的序列，如果前缀 $\gcd$ 在某处首次掉到 $1$，之后的数必须 $\gcd$ 不为 $1$。我们刻画一个最宽松的条件，就是这个后缀的所有数必须同时整除某个质数 $q$。再看前缀，掉到 $1$ 之前，整个前缀肯定也要同时整除某个质数 $p$。如果 $p=q$ 我们直接把整个序列乱排都行，不用管这个情况，下有 $p\ne q$。

我们考虑枚举这个 $p$ 或者 $q$。由上述讨论不难发现只有掉到 $1$ 的位置那个数是可能不整除 $p$ 或 $q$ 的，所以我们至多枚举两个数的质因数就一定能找到 $p,q$ 中的一个。不妨设找到了 $p$，找到后我们把不整除 $p$ 的数都拿出来，中间至多有一个数不整除 $q$。我们再枚举这些数哪个不整除，如果把它踢掉全局（指所有不整除 $p$ 的）$\gcd$ 不是 $1$，就说明找到了 $q$（或者它的倍数），此时就一定有解。否则如果枚举了两个数的质因数都没有发现合法的，那么就是无解。

时间复杂度单测 $O(\sqrt V+\omega(V)n\log V)$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int a[200010],n;
bool np[1000010];
vector<int> pri;
int check(int p)
{
	vector<int> v,s,b;
	v.push_back(0);
	s.push_back(0);
	int g=0;
	for(int i=1;i<=n;i++) if(a[i]%p) v.push_back(a[i]),g=gcd(g,a[i]),s.push_back(g);
	if(v.size()<=2) return 1;
	g=0;
	for(int i=v.size()-1;~i;i--) g=gcd(g,v[i]),b.push_back(g);
	reverse(b.begin(),b.end());
	s.push_back(0);b.push_back(0);
	for(int i=1;i<s.size()-1;i++) if(gcd(s[i-1],b[i+1])!=1) return 1;
	return 0;
}
void solve()
{
	int g=0;
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i],g=gcd(g,a[i]);
	int cnt=0;
	for(int i=1;i<=n;i++) a[i]/=g,cnt+=(a[i]==1);
	if(cnt>1)
	{
		cout<<"No\n";
		return;
	}
	int x=a[1];
	for(auto p:pri)
	{
		if(p>x) break;
		if(x%p==0&&check(p))
		{
			cout<<"Yes\n";
			return;
		}
		while(x%p==0) x/=p;
	}
	if(x>1&&check(x))
	{
		cout<<"Yes\n";
		return;
	}
	x=a[2];
	for(auto p:pri)
	{
		if(p>x) break;
		if(x%p==0&&check(p))
		{
			cout<<"Yes\n";
			return;
		}
		while(x%p==0) x/=p;
	}
	if(x>1&&check(x))
	{
		cout<<"Yes\n";
		return;
	}
	cout<<"No\n";
}
signed main()
{
	np[0]=np[1]=1;
	for(int i=2;i<=1e6;i++)
	{
		if(!np[i]) pri.push_back(i);
		for(auto p:pri)
		{
			if(i*p>1e6) break;
			np[i*p]=1;
			if(i%p==0) break;
		}
	}
	int t;
	cin>>t;
	while(t--) solve();
}
