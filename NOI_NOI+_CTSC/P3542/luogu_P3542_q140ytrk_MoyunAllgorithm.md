**题意**

一棵 $N$ 点树，每个点有点权，点权构成 $1 \sim N$ 排列。一些点的点权被隐去了，且已知点权的点构成包含根节点的连通块。父亲的点权高于儿子点权。你需要猜出尽可能多的被隐藏的点权。

**分析**

如果一个点的点权虽然被隐藏但你可以猜出来，说明满足：

- 这个点的点权不能更大；

-  这个点的点权不能更小。

这看起来是废话，因此根据题意进行转化。假如这个点的点权被确定为 $x$，则有：

- 父亲的点权被确认为 $x+1$；

- 有 $x-1$ 个点被确认点权在 $[1,x-1]$ 之间。

不妨从第一个限制入手。定义 $dp(i)$ 为 $i$ 可能的最大点权。根节点的 $dp$ 值为 $N$。

从根到叶子进行递推：

- 若节点 $u$ 的值已经被输入数据给出则直接赋值；

- 否则，$dp(u)$ 为所有 $<dp(\text{fa}(u))$ 的所有没有被输入数据指定为某点点权的正整数中最大的。

这样，第一个限制就能被表示。那如何表示第二个限制呢？将所有 $dp$ 从小到大排序。如果一个数 $x$ 是恰好一个点的 $dp$ 值，且有 $x-1$ 个 $dp$ 值是 $<x$ 的，则这个 $x$ 所对应的点的点权能被确认为  $x$。这其中蕴含了类似于前缀和差分的思想：有 $x$ 个点的 $dp$ 值 $\le x$ 且 $x-1$ 个点的 $dp$ 值 $\le x-1$ 是“$x$ 是恰好一个点的 $dp$ 值”的充要条件。

根据实现不同，时间复杂度为 $O(N)$ 或 $O(N \log N)$。都可以通过。


```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN=1e6+5; 
vector<int>gra[MAXN];
int f[MAXN],M=0;
int N,z[MAXN],rt;
int dp[MAXN],low[MAXN],siz[MAXN],cnt[MAXN],id[MAXN];
bool exi[MAXN];
void dpfs(int u,int fa)
{
	siz[u]=1;
	for(int v:gra[u])
	{
		if(v==fa) continue;
		if(z[v]) dp[v]=z[v];
		else dp[v]=low[dp[u]-1];
		dpfs(v,u);
		siz[u]+=siz[v];
	}
	return;
}
int main()
{
	scanf("%d",&N);
	for(int i=1;i<=N;i++)
	{
		int x;
		scanf("%d %d",&x,&z[i]);
		if(i==x) rt=x;
		else gra[x].push_back(i);
		exi[z[i]]=1;
		low[z[i]]=z[i];
	}
	int mx=0;
	for(int i=1;i<=N;i++)
	{
		if(exi[i]) continue;
		f[++M]=i;
	}
	for(int i=1;i<=N;i++)
	{
	//	if(exi[i]) continue;
		low[i]=f[upper_bound(f+1,f+M+1,i)-f-1];
	}
	dp[rt]=N;
	dpfs(rt,0);
	for(int i=1;i<=N;i++) 
	{
		id[dp[i]]=i;
		cnt[dp[i]]++;
	}
	int S=0;
	for(int i=1;i<=N;i++)
	{
		if(S==i-1&&cnt[i]==1) z[id[i]]=i;
		S+=cnt[i];
	}
	for(int i=1;i<=N;i++) printf("%d\n",z[i]);
	return 0;
}
```
