首先无论如何按什么顺序删除只要最后没有成对的就是最优的。

其次对于一个已经消除完成的序列，不论是想要在原序列中加入一个数还是撤销加入的最后一个数，都只需要将对应的数加入然后尽量消除即可。

那么设 $f(r)$ 代表将 $l\sim r$ 不断消去最后剩下的序列。

此时我们发现 $l\sim r$ 的答案为从 $f(r)$ 中将 $f(l-1)$ 的影响撤销掉的结果，即将 $f(l-1)$ 反转后拼接到 $f(r)$ 的前方然后不断消去得到的序列。

又由于 $f$ 都是不断消去后的结果，所以只会有 $f(l−1)$ 的反转序列的一个后缀和 $f(r)$ 的一个前缀会被删掉，于是我们只需要求出 $f(l−1)$ 和 $f(r)$ 的最长相同前缀即可求出答案。

然后就有很多种求最长公共前缀的方法了。

你可以从左往右扫描维护 $f$，每次加入一个新数只会变化一位，使用可持久化线段树维护哈希值，二分出最长公共前缀求出答案。

你也可以建棵 trie，然后答案即为 $f(r)$ 与 $f(l-1)$ 的树上距离。

代码为后者：

```cpp
#include<iostream>
#include<unordered_map>
#include<stdio.h>
#include<math.h>
#include<string.h>
#define lowbit(x) ((x)&(-(x)))
using namespace std;
struct node
{
	unordered_map<long long,long long> s;
}tr[1100000];
long long idx;
long long n,q;
long long c[1100000],w[1100000];
long long lo[2100000];
long long dep[1100000],dfn[1100000],ow[2100000],kkk;
long long st[2100000][30];
void read(long long &x)
{
	x=0;
	char c=getchar();
	long long f=1;
	while(c<'0'||c>'9') f=(c=='-'? -f:f),c=getchar();
	while(c>='0'&&c<='9') x=x*10+c-'0',c=getchar();
	x*=f;
}
void dfs(long long t,long long fa)
{
	dfn[t]=++kkk;
	dep[t]=dep[fa]+1;
	ow[kkk]=t;
	for(auto it:tr[t].s)
	{
		if(it.second!=fa)
		{
			dfs(it.second,t);
			ow[++kkk]=t;
		}
	}
}
void init()
{
	lo[0]=-1;
	for(int i=1;i<=kkk;i++)
	{
		st[i][0]=ow[i];
		lo[i]=lo[i/2]+1;
	}
	for(int i=1;i<=25;i++)
	{
		for(int j=1;j+(1<<i)-1<=kkk;j++)
		{
			if(dep[st[j][i-1]]<dep[st[j+(1<<i-1)][i-1]]) st[j][i]=st[j][i-1];
			else st[j][i]=st[j+(1<<i-1)][i-1];
		}
	}
}
long long query(long long l,long long r)
{
	if(l>r) swap(l,r);
	long long len=r-l+1;
	return dep[st[l][lo[len]]]<dep[st[r-(1<<lo[len])+1][lo[len]]]? st[l][lo[len]]:st[r-(1<<lo[len])+1][lo[len]];
}
int main()
{
	read(n),read(q);
	long long p=0;
	for(int i=1;i<=n;i++)
	{
		read(c[i]);
		if(!tr[p].s.count(c[i]))
		{
			tr[p].s[c[i]]=++idx;
			tr[idx].s[c[i]]=p; //将消去末尾的转移边设为父亲，方便转移。
		}
		w[i]=p=tr[p].s[c[i]];
	}
	dfs(0,0);
	init();
	for(int i=1;i<=q;i++)
	{
		long long l,r;
		read(l),read(r);
		long long t=query(dfn[w[l-1]],dfn[w[r]]); //此处为 st 表求 lca。
		printf("%lld\n",dep[w[l-1]]+dep[w[r]]-2*dep[t]);
	}
	return 0;
}
```
