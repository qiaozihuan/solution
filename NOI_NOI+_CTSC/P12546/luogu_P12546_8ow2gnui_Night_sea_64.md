感觉是典题。

题目条件等价于序列下凸，即差分不下降。

下凸的前提是单谷，所以直接将原数组 $a$ 小到大排序，然后每次按顺序在左边或者右边加数。

这样我们就能暴力 dp 了。dp 时需要知道的东西有：已经插入的元素个数 $i$，左边两个分别是第几个数，右边两个分别是第几个数，这样加入新数的时候可以直接判断是否满足条件。

然后马上能发现，$a_i$ 和 $a_{i-1}$ 一定在这四个数中出现，于是还剩下两个数不知道是多少。题目不要求计数，所以知道这两个数的其中一个，只需要记录最优情况的另一个数即可。

开始分讨 $a_i$ 和 $a_{i-1}$ 的位置。不妨 $a_i$ 在左侧第一个。

1. $a_{i-1}$ 在右侧第一个，则 $a_{i-2}$ 一定出现在剩下两个数中。设 $f_{i,0/1}$ 表示填了 $i$ 个数，$a_{i-2}$ 在左/右侧时，另一侧的最小差值。
2. $a_{i-1}$ 在左侧第二个，则右侧两个数的信息都很重要，于是只能设计二维的状态 $g_{i,j}$ 表示填了 $i$ 个数，右侧第一个数是 $j$ 时，右侧的最小差值。只能设计出二维的状态，肯定希望它能直接用数据结构维护。

考虑转移。

$f$ 的转移：

- $f_{i-1,0/1}\rarr f_{i,0}$，表示 $i,i-2$ 在左侧，$i-1$ 在右侧。直接转移即可。
- $g_{i-1,j}\rarr f_{i,1}$，表示 $i,j$ 在左侧，$i-1,i-2$ 在右侧。转移的值是 $a_i-a_j$，它要尽可能小，于是找最大的 $j$ 满足 $a_i-a_j\ge g_{i-1,j}$。如果 $g$ 可以用线段树维护，在上面线段树二分即可求出这个值。

$g$ 的转移：

- $f_{i-1,0/1}\rarr g_{i,i-2}$，表示 $i,i-1$ 在左侧，$i-2$ 在右侧。由于转移到的是 $g$ 中的单点，所以直接转移即可。
- $g_{i-1,j}\rarr g_{i,j}$，表示 $i,i-1,i-2$ 在左侧，$j$ 在右侧第一个。判断转移条件，如果成立则什么也不做，否则全局设置为 $+\inf$ 即可。

这里的 $g$ 显然可以线段树。于是做完了，时间复杂度为 $O(n\log n)$。

```cpp
#include<iostream>
#include<algorithm>
#define int long long
using namespace std;
int T,n;
const int nr=3e5+10,inf=1e18;
int a[nr];
int f[nr][2];
struct segtree
{
	int minn[nr<<2],lazy[nr<<2];
	void pushup(int x)
	{
		minn[x]=min(minn[x<<1],minn[x<<1|1]);
	}
	void addtag(int x,int k)
	{
		minn[x]=lazy[x]=k;
	}
	void pushdown(int x)
	{
		if(lazy[x]>=0)
		{
			addtag(x<<1,lazy[x]);
			addtag(x<<1|1,lazy[x]);
			lazy[x]=-1;
		}
	}
	void build(int x,int l,int r)
	{
		lazy[x]=-1;
		if(l==r)
		{
			minn[x]=inf;
			return;
		}
		int mid=l+r>>1;
		build(x<<1,l,mid);build(x<<1|1,mid+1,r);
		pushup(x);
	}
	void modify(int x,int l,int r,int L,int R,int k)
	{
		if(L<=l&&R>=r)
		{
			addtag(x,k);
			return;
		}
		pushdown(x);
		int mid=l+r>>1;
		if(L<=mid)modify(x<<1,l,mid,L,R,k);
		if(R>mid)modify(x<<1|1,mid+1,r,L,R,k);
		pushup(x);
	}
	int find(int x,int l,int r,int k)
	{
		if(minn[x]>k)return 0;
		if(l==r)return l;
		pushdown(x);
		int mid=l+r>>1;
		if(minn[x<<1|1]<=k)return find(x<<1|1,mid+1,r,k);
		return find(x<<1,l,mid,k);
	}
	int query(int x,int l,int r,int p)
	{
		if(l==r)return minn[x];
		pushdown(x);
		int mid=l+r>>1;
		if(p<=mid)return query(x<<1,l,mid,p);
		return query(x<<1|1,mid+1,r,p);
	}
}tr;
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--)
	{
		cin>>n;
		int minn=inf;
		for(int i=1;i<=n;i++)cin>>a[i],minn=min(minn,a[i]); 
		a[++n]=minn,a[++n]=minn;
		sort(a+1,a+n+1);
		tr.build(1,1,n);
		for(int i=1;i<=n;i++)f[i][0]=f[i][1]=inf;
		f[3][0]=f[3][1]=0;
		for(int i=4;i<=n;i++)
		{
			//f
			if(a[i]-a[i-2]>=f[i-1][0])f[i][0]=min(f[i][0],a[i-1]-a[i-3]);
			if(a[i]-a[i-2]>=a[i-2]-a[i-3])f[i][0]=min(f[i][0],f[i-1][1]);
			int j=tr.find(1,1,n,a[i]);
			if(j)f[i][1]=a[i]-a[j];
			//g
			if(a[i]-a[i-1]<a[i-1]-a[i-2])tr.modify(1,1,n,1,n,inf);
			if(a[i]-a[i-1]>=a[i-1]-a[i-3])
			{
				int now=tr.query(1,1,n,i-2);
				if(f[i-1][0]<now)tr.modify(1,1,n,i-2,i-2,f[i-1][0]+a[i-2]);
			}
			if(a[i]-a[i-1]>=f[i-1][1])
			{
				int now=tr.query(1,1,n,i-2);
				if(a[i-2]-a[i-3]<now)tr.modify(1,1,n,i-2,i-2,a[i-2]-a[i-3]+a[i-2]);
			}
		}
		cout<<(min(min(f[n][0],f[n][1]),tr.minn[1])<inf?"YES\n":"NO\n"); 
	}
	return 0;
}
```
