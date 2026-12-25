[PA2024 题解全集](https://www.luogu.com.cn/article/gi139pd4)

注意到这个对 $2$ 取模很不常规，所以从这里入手解决问题。先考虑第一步操作，我们发现若 $s_{a_1}$ 和 $s_{b_1}$ 在初始状态中不同，那么无论如何操作完之后都是 $s_{a_1}=0,s_{b_1}=1$，所以这两种情况被抵消了。那么我们只需要考虑 $s_{a_1}=s_{b_1}$ 的情况。但这样在后面的操作中可能会出现有一个是前面出现过的位置，而另一个是未出现过的位置的情况，所以不能直接按照这个方法做。但这个思想是好的，所以我们考虑分析一下操作过程中的状态是什么样的。

具体来说，我们认为初始时所有位置都是未知，然后在逐步执行操作时，我们可能会钦定一些位置的值，那么这些位置就被认为是已知的了。注意这里未知的含义指的是它等于某个初始的 $s_x$，但由于我们还没有钦定这个值，所以是未知的。我们并不需要维护 $x$ 具体是什么，因为我们所有的操作都是交换，这意味着任意时刻未知的每个未知对应回原序列中都是一个不同的位置。同时这也意味着我们在钦定一个位置的值时，本质上是在钦定原序列中 $s_x$ 的值，但同样由于我们不关心 $x$，所以可以直接看作钦定这一时刻的值。

假如我们操作的是两个已知的位置，那么直接执行这步操作即可。假如是两个未知的位置，那么和一开始的情况类似，这两个位置的值不等的两种情况在操作完之后是相同的，所以被抵消了。剩下的情况是一个已知，一个未知。例如 $s_a=1$，而 $s_b$ 未知。此时如果 $s_b=1$，则结束后 $s_a=1,s_b=1$，否则结束后 $s_a=0,s_b=1$。所以相当于就是直接将 $s_a,s_b$ 交换，那么这种情况下可以将 $s_a$ 改为未知，将 $s_b$ 改为 $1$ 即可。类似地，其它情况也可以讨论出来发现直接做交换或保持不变即可完成对应情况的操作。这样一直执行操作直到结束，判定是否合法即可。注意这里可能仍然有一些位置未知，那么可以将它们任意复制，不过这个方案数是容易计算的。

考虑一下这么做的复杂度是什么，由于每次钦定会确定两个位置的值，且有两种情况，所以复杂度为 $O(2^{\frac n2}m)$。

``` c++
#include <bits/stdc++.h>
#define INF 1000000000
#define LINF 1000000000000000000
#define MOD 1000000007
#define mod 998244353
#define F first
#define S second
#define ll int
#define N 1010
using namespace std;
ll n,m,a[N],b[N],ans[N];
void upd(vector<ll> v)
{
	ll i,j,mx=-1;
	for(i=0;i<n;i++)
	{
		if(v[i]==1)
		{
			mx=i;
		}
	}
	for(i=0;i<n;i++)
	{
		for(j=i;j<n;j++)
		{
			if(v[j]==0)
			{
				break;
			}
			if(mx!=-1&&j<mx)
			{
				continue;
			}
			ans[j-i+1]^=1;
		}
		if(v[i]==1)
		{
			break;
		}
	}
	return;
}
void dfs(vector<ll> cur,ll x)
{
	while(x<m)
	{
		if(cur[a[x]]==-1&&cur[b[x]]==-1)
		{
			break;
		}
		if(cur[a[x]]==-1)
		{
			if(cur[b[x]]==0)
			{
				swap(cur[a[x]],cur[b[x]]);
			}
		}
		else if(cur[b[x]]==-1)
		{
			if(cur[a[x]]==1)
			{
				swap(cur[a[x]],cur[b[x]]);
			}
		}
		else if(cur[a[x]]==1&&cur[b[x]]==0)
		{
			swap(cur[a[x]],cur[b[x]]);
		}
		x++;
	}
	if(x==m)
	{
		upd(cur);
		return;
	}
	cur[a[x]]=cur[b[x]]=0;
	dfs(cur,x);
	cur[a[x]]=cur[b[x]]=1;
	dfs(cur,x);
	return;
}
int main(){
	ll i;
	cin>>n>>m;
	for(i=0;i<m;i++)
	{
		cin>>a[i]>>b[i];
		a[i]--,b[i]--;
	}
	vector<ll> qwq(n,-1);
	dfs(qwq,0);
	for(i=1;i<=n;i++)
	{
		cout<<ans[i]<<" ";
	}
	puts("");
	return 0;
}
```
