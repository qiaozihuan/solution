写篇题解庆祝我做出第一道黑题。（虽然感觉这题根本没有黑）
# 题目大意
给定一个坐标系，对于每一个 $(x,y)(y\le 0)$，都有一条权值为 $-y$ 的线段两端点分别位于 $(x,y),(x-1,y)$（下文都用一个坐标表示对应线段）。$q$ 次修改，每次选一条斜率为 $1$ 或 $-1$ 且过点 $(X,0)$ 的斜线，将斜线上方的所有线段都沿斜线向上平移正整数 $L$ 格距离，然后将位于 $x$ 轴上方的线段全部消掉，求最后 $(1,0)$ 到 $(n,0)$ 所对应的线段的权值。

# 解题思路
发现这个题目看着就像是区间加，那么想到线段树维护。注意到最后求出的这些线段在初始时相聚非常远，显然不能将这中间的所有线段都维护出来。那么考虑只维护最后要求的 $n$ 个线段。然后我们发现我们只知道这些线段做完全部修改时在什么位置，容易想到倒着做。

现在考虑一次修改会对这 $n$ 条线段造成什么影响。如果这条线段在修改范围内，那么它所在的坐标会向下然后向左或右平移若干格，否则它就不会动。一条斜率为 $1$ 的斜线会让左边的线段向左平移，一条斜率为 $-1$ 的线段会让右边的线段向右平移，可以发现这不会改变线段之间的相对位置关系，所以每次修改的必然是一段连续的区间。

考虑如何判断哪些线段在修改范围内。对于一条斜率为 $1$ 的斜线，被修改当且仅当这条线段满足 $x-y\le X$，同理，斜率为 $-1$ 的线段需满足 $x+y>X$。这两个东西也不会应为修改改变相对大小关系。我们维护这两个东西，在线段树上二分即可。

时间复杂度 $O(q\log n)$。

# AC Code
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
struct xxx{int x,d,l;}Q[200005];
int n,q,a[200005],L,R;//L,R 分别对应线段树上储存[1,1]和[n,n]的节点编号。
struct SGT
{
	#define l(p) (p<<1)
	#define r(p) (p<<1|1)
	struct Tree{int l,r,addx,addd;}tr[800005];
	void merge(Tree &x,Tree y)
	{
		int X=y.addx,D=y.addd;
		x.l+=X+D;x.r+=X-D;x.addx+=X;x.addd+=D;//注意这里d=-y，所以斜率为1对应x+d，斜率为-1对应x-d
	}
	void psd(int p)
	{
		merge(tr[l(p)],tr[p]);merge(tr[r(p)],tr[p]);
		tr[p].addx=0;tr[p].addd=0;
	}
	void upd(int p)
	{
		tr[p].l=min(tr[l(p)].l,tr[r(p)].l);
		tr[p].r=max(tr[l(p)].r,tr[r(p)].r);
	}
	void build(int p,int l,int r)
	{
		if(l==1&&r==1)L=p;if(l==n&&r==n)R=p;
		if(l==r){tr[p]={l,l,0,0};return ;}
		int mid=l+r>>1;
		build(l(p),l,mid);build(r(p),mid+1,r);
		upd(p);
	}
	void change(int p,int l,int r,int lx,int rx,Tree x)
	{
		if(l==lx&&r==rx){merge(tr[p],x);return ;}
		int mid=l+r>>1;psd(p);
		if(rx<=mid)change(l(p),l,mid,lx,rx,x);
		else if(lx>mid)change(r(p),mid+1,r,lx,rx,x);
		else change(l(p),l,mid,lx,mid,x),change(r(p),mid+1,r,mid+1,rx,x);
		upd(p);
	}
	int findl(int p,int l,int r,int x)
	{
		if(l==r)return l;int mid=l+r>>1;psd(p);
		if(tr[l(p)].r>=x)return findl(l(p),l,mid,x);
		return findl(r(p),mid+1,r,x);
	}
	int findr(int p,int l,int r,int x)
	{
		if(l==r)return r;int mid=l+r>>1;psd(p);
		if(tr[r(p)].l<=x)return findr(r(p),mid+1,r,x);
		return findr(l(p),l,mid,x);
	}
	void getans(int p,int l,int r)//结束查询前记得下传所有懒标记
	{
		if(l==r){a[l]=tr[p].addd;return ;}
		int mid=l+r>>1;psd(p);
		getans(l(p),l,mid);getans(r(p),mid+1,r);
	}
}T;
signed main()
{
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin>>n>>q;T.build(1,1,n);
    for(int i=1;i<=q;i++){cin>>Q[i].x>>Q[i].d>>Q[i].l;}//储存询问
    for(int i=q;i>=1;i--)
    {
    	int x=Q[i].x,d=Q[i].d,l=Q[i].l;
    	if(d==1)//斜率为1
    	{
    		int p=T.findr(1,1,n,x);
			if(T.tr[L].l>x)continue;//特判边界
    		T.change(1,1,n,1,p,{0,0,-l,l});
		}
		else//斜率为-1
		{
			int p=T.findl(1,1,n,x+1);
			if(T.tr[R].r<x+1)continue;//特判边界
			T.change(1,1,n,p,n,{0,0,l,l});
		}
	}
	T.getans(1,1,n);
	for(int i=1;i<=n;i++)cout<<a[i]<<"\n";
    return 0;
}
```
感谢 [@ganqihao](https://www.luogu.com.cn/user/834895) [@Liliangxi](https://www.luogu.com.cn/user/876122) 两位同学在写题解时的捣乱，已经采纳你们的建议了。~~（~~
