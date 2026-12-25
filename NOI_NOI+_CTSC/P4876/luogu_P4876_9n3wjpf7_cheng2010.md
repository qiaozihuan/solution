首先有经典结论，在曼哈顿距离下距离某个的点不超过 $k$ 的所有点 $(x,y)$ 可以变成 $(x-y,x+y)$ 从而转化为在切比雪夫距离下距离某个的点不超过 $k$，证明简单。

那转化后有什么用呢？发现原本是斜着的矩形，但是现在正过来了，于是问题友好了起来，题目转化为求带权矩形的交的最大值了。

（以下设矩形 $i$ 横坐标范围为 $xl_i\sim xr_i$，纵坐标为 $yl_i\sim yr_i$）

那怎么做？首先考虑怎么才能相交，先看横坐标，当且仅当横坐标相交，矩形才有可能相交（还有纵坐标），所以我们可以把 $xl,xr$ 当成一条条线段，先按 $xl$ 排序，用小根堆堆维护目前的所有线段的右端点（即 $xr$），每次加进来一条线段时与堆顶比较，看看是否大于堆顶，是则弹出堆顶，删除堆顶代表的线段，继续判断，否则退出，在线段树中在该线段**纵坐标**代表的范围内加上该线段的权值，这样做完了。

时间复杂度看似 $O(n \log^2 n)$ 实则 $O(n \log n)$，因为每条线段只会插入、删除一次。

```cpp
#include<bits/stdc++.h>
#define LL p<<1
#define RR p<<1|1
using namespace std;
const int N=1e5+7;
const int MAXN=4e6;
const int M=2e7+1;
int tree[M],lazy[M];
int n,k;
inline void cg(int &x,int &y)
{
	int xx=x;
	int yy=y;
	x=xx-yy;
	y=xx+yy;
	x+=2e6;
	y+=2e6;
}
int ans;
struct ID{int l,r;};
struct Node
{
	int l,r,val;
	ID x;
}a[N];
inline bool cmp(Node A,Node B)
{
	return A.l==B.l?A.r<B.r:A.l<B.l; 
}
priority_queue<pair<int,int> > q;
inline void pushdown(int p)
{
	tree[LL]+=lazy[p];
	tree[RR]+=lazy[p];
	lazy[LL]+=lazy[p];
	lazy[RR]+=lazy[p];
	lazy[p]=0;
}
inline void pushup(int p)
{
	tree[p]=max(tree[LL],tree[RR]);
}
inline void update(int p,int l,int r,int L,int R,int w)
{
	if(L<=l&&r<=R)
	{
		tree[p]+=w;
		lazy[p]+=w;
		return;
	}
	pushdown(p);
	int mid=l+r>>1;
	if(mid>=L) update(LL,l,mid,L,R,w);
	if(mid<R) update(RR,mid+1,r,L,R,w);
	pushup(p); 
}
int main()
{
	cin>>n>>k;
	for(int i=1;i<=n;i++)
	{
		int x,y,w;
		cin>>w>>x>>y;
		int x1=x,y1=y+k,x2=x,y2=y-k,x3=x+k,y3=y,x4=x-k,y4=y;
		cg(x,y),cg(x1,y1),cg(x2,y2),cg(x3,y3),cg(x4,y4);
		a[i].l=x1;
		a[i].r=x2;
		a[i].x.l=y2;
		a[i].x.r=y1;
		a[i].val=w;
	}
	sort(a+1,a+1+n,cmp);
	for(int i=1;i<=n;i++)
	{
		while(1)
		{
			if(q.empty()) break;
			int v=-q.top().first;
			if(v<a[i].l)
			{
				int id=q.top().second;
				update(1,1,MAXN,a[id].x.l,a[id].x.r,-a[id].val);
				q.pop();
			}
			else break;
		}
		q.push({-a[i].r,i});
		update(1,1,MAXN,a[i].x.l,a[i].x.r,a[i].val);
		ans=max(ans,tree[1]);
	}
	cout<<ans;
}
```
