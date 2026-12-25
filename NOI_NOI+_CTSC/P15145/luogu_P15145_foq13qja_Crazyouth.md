## 分析

为方便叙述，将题中单峰改为单谷。

由于需要单谷，排列数不可能超过 $O(2^n)$ 个，每个排列的置换环数可以 $O(n)$ check，故可以写出一个 $O(n2^n)$ 的暴力搜出一对较小的 $(n,m)$ 的答案。

然后我们发现对于 $n=19,m\le 9$ 的排列数全是大于 $2000$ 个的，所以这一部分和 $n>19$ 的部分都只需要 $2000$ 个。不难想到，我们可以尝试用已知的 $n<19$ 的排列生成 $n\ge 19$ 的排列，使得置换环数符合条件。我们有两种从 $n$ 拓展答案至 $n+1$ 的方法：

1. $(n,m)\rightarrow(n+1,m+1)$：直接在排列后添加 $n+1$。
2. $(n,m)\rightarrow(n+1,m)$：先在排列后添加 $p_1$，再令 $p_1$ 变为 $n+1$。

我们的第二种方法比较繁琐，考虑将多次第二种操作变为快速方法：

- $(n,m)\rightarrow(n+k,m)$：先在排列后依次添加 $p_1,n+1,n+2,n+3,\cdots,n+k-1$，再令 $p_1$ 变为 $n+k$。

这个操作本质上是往 $1$ 所在的置换环添加了 $k$ 个数进去。

然后考虑做一个小分讨再通过执行操作拓展答案（以下默认 $n>18$）：

:::info[$n-m\ge 19$]
我们先生成 $(19,1)$ 的答案，然后使用快速方法将生成的排列补至 $n-m+1$ 个数，此时共有一个环。

然后使用方法 $1$ 添加 $m-1$ 个自环到排列末尾，排列被补至 $n$ 个数。

实际实现可以看作先用自环补全，然后把原先那 $n-m+1$ 个数除最初 $19$ 个之外的减一，然后再改一下 $p_1$（可以这么做的原因看一下快速方法的实现就知道了）。
:::
:::info[$10\le n-m\le 18$]
我们直接生成 $(19,19-(n-m))$ 的答案，然后用方法 $1$ 一直加自环就行了。
:::
:::info[$n-m\le 9$]
不难发现这样的排列至少需要 $n-2(n-m)$ 个自环，由于排列单谷，所以大于某个值之后的位置必定全是自环。我们不妨在构造方案时令大于 $p_1$ 的**位置**都变成自环，那么 $p_{1\sim p_1}$ 的位置一共需要 $m-(n-p_1)$ 个环，所以我们生成 $(p_1,m-(n-p_1))$ 的答案即可。

现在我们需要确定 $p_1$ 来生成答案。我们观察到在 $1\sim p_1$ 的位置中至多会有 $1$ 个自环。如果自环数大过 $1$，自环的位置和数值同时递增，谷会在第一个自环左边，所以 $1\sim t$（$t$ 是第一个自环）的数必须填到 $2\sim t$ 的位置上（排列单谷，$1$ 需要更大的数来填，至少 $t+1$），位置不够了，矛盾。

所以 $p_{p_1+1\sim n}$ 的位置中至少需要 $m-1$ 个自环，或者说，恰好就是 $m-1$ 个自环（由上面的定义），于是 $p_1=2(n-m)+1\le 19$，刚好是可以生成的。
:::

:::warning[警示后人]

在我们生成排列的时候，我们可以二进制表示一个状态，$0$ 表示这个数在谷前，$1$ 表示在谷后。此时由于 $1$ 是谷，需要令 $1$ 一定在谷前或一定在谷后，否则一个排列会生成两次。

:::

## AC Code
（由于使用二进制生成排列，此处排列为 0-index）

```cpp
#include <bits/stdc++.h>
using namespace std;
vector<vector<int>> perms;
int vis[20];
void getp(int n,int m)
{
	for(int sta=0;sta<(1<<n);sta+=2)
	{
		vector<int> v;
		memset(vis,0,sizeof vis);
		for(int i=n-1;~i;i--) if(sta>>i&1) v.push_back(i);
		for(int i=0;i<n;i++) if(!(sta>>i&1)) v.push_back(i);
		int cnt=0;
		for(int i=0;i<n;i++)
		{
			if(vis[i]) continue;
			cnt++;
			int x=v[i];
			while(x!=i) vis[x]=1,x=v[x];
		}
		if(cnt==m)
		{
			perms.push_back(v);
			if(perms.size()==2000) return;
		}
	}
}
int main()
{
	int n,m;
	cin>>n>>m;
	if(n<=18) getp(n,m);
	else if(n-m>=10)
	{
		if(n-m<=18) getp(19,19-(n-m));
		else getp(19,1);
		for(auto &v:perms) while(v.size()<n) v.push_back(v.size());
		if(n-m>18)
		{
			for(auto &v:perms)
			{
				v[0]=n-m;
				for(int i=19;i<=n-m;i++) v[i]--;
			}
		}
	}
	else
	{
		getp(2*(n-m)+1,n-m+1);
		for(auto &v:perms) while(v.size()<n) v.push_back(v.size());
	}
	cout<<perms.size()<<'\n';
	for(auto &v:perms)
	{
		reverse(v.begin(),v.end());
		for(auto p:v) cout<<n-p<<' ';
		cout<<'\n';
	}
}
