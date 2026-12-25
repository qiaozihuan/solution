这题有那么难吗？

题目给出了一组前缀最小值和后缀最小值，要求求出满足这个条件的数列的区间的 $\text{mex}$ 之和。

## 思路

我们注意到一定会有一个地方等于 $0$，并且在这个位置之前，所有的后缀最小值等于 $0$，在这个位置之后，所有的前缀最小值等于 $0$。

那么我们就能通过这种方法找到这个排列中 $0$ 所在的位置。

同理，我们就应该能够找出所有位置固定的数的位置（为前缀最小值第一次出现这个数的位置，或后缀最小值最后一次出现这个数的位置）。

因为我们找的是一个排列，因此我们可以考虑从小到大依次把数“放进” 这个序列里面。而且我们发现，当我们往这个序列里面放数的时候，我们的 $\text{mex}$ 是递增的。

我们先来考虑一个序列怎么统计，设我们接下来放的数为 $i$（$< i$ 的均被放完，其中所有的值均被放在 $[l,r]$ 以内），分为两种情况：

1. 当这个数的位置被固定时（即有位置需要让它当最小值时），我们发现，我们最小值的区间向外扩张了一段 (设为 $l'$, 右端点同理)。此时所有包含 $[l',r]$ 的区间，它的 $\text{mex}$ 都 $\geq i+1$, 因为它包含了 $[0,i]$ 中的所有数。![](https://cdn.luogu.com.cn/upload/image_hosting/xu3ctkn2.png)
2. 当这个数位置没有被固定时，这个数应该被放置在 $[l,r]$ 之间，因为如果超出这个区间当前数将成为最小值。所以我们发现所有包含 $[l,r]$ 的区间的 $\text{mex}$ 将大于 $i+1$ 而非 $i$。![](https://cdn.luogu.com.cn/upload/image_hosting/di6wf7e5.png)

此外，我们可以注意到若我们将上面包含 $[l,r]$ 的区间个数直接统计出来，每个区间被重复统计的次数**恰好**就是这个区间的 $\text{mex}$。

因此我们就有了对于一个排列的方法。

考虑其他排列：

1. 显然当这个数固定时是不能再移动了，因此它若是固定的，对排列个数不会造成影响。
2. 当这个数不被固定时，它依旧需要放置在 $[l,r]$ 之间，而这中间一共有 $r-l+1-i$ 个空位，而对于每一种空位，因为区间 $[l,r]$ 没有变，因此它的贡献没有变，直接乘起来即可。![](https://cdn.luogu.com.cn/upload/image_hosting/q243ehsc.png)

最终我们维护两个值：每一个排列的贡献与合法排列的个数，最终答案就是两者之积。

## code

```cpp line-numbers
#include <bits/stdc++.h>
#define _F(x,y,z) for(int x=y;x<=z;x++)
#define F_(x,z,y) for(int x=z;x>=y;x--)
#define TF(x,y,z) for(int x=head[y],z;x;x=nex[x])
#define GF(x,y,z) for(int x:z[y])

using namespace std;

typedef long long ll;
typedef double dou;
typedef const int ci;
typedef pair<int,int> pii;

ci maxn=2e6+10,p=998244353;

int n,a[maxn],b[maxn],pre[maxn],suf[maxn];
void work()
{
	int l,r;
	ll ans=0;//ans为单个排列的贡献
	ll mul=1;//mul为合法排列个数
	scanf("%d",&n);
	memset(pre,-1,4*(n+10));
	memset(suf,-1,4*(n+10));
	_F(i,1,n)
		scanf("%d",&a[i]),pre[a[i]]=pre[a[i]]==-1?i:pre[a[i]];
	_F(i,1,n)
		scanf("%d",&b[i]),suf[b[i]]=i;
	l=r=pre[0];
	ans=1ll*l*(n-r+1)%p;//处理0的贡献
	_F(i,1,n-1)
	{ 
		if(pre[i]==-1&&suf[i]==-1)
		{
			ans=(ans+1ll*l*(n-r+1)%p)%p;
			mul=mul*(r-l+1-i)%p;
		}
		else
		{
			if(pre[i]==-1)
				r=suf[i];
			else
				l=pre[i];
			ans=(ans+1ll*l*(n-r+1)%p)%p;
		}
	}
	printf("%lld\n",ans*mul%p);
}
int main()
{
	int t;
	scanf("%d",&t);
	while(t--)
	{
		work();
	}
	return 0;
}
```

~~这么看好像还挺难的？~~
