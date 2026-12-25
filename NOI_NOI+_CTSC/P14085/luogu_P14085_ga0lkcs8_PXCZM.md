# P14085 [ICPC 2023 Seoul R] Apricot Seeds

## 分析

考虑冒泡排序的本质是什么：对于一个任意的序列，进行一轮的冒泡排序以后，序列中最大值一定会在末尾。同样的，如果进行两轮，那么序列最后一定是最大值和次大值。

那么回到题干，令 $l=l+s-1,r=r+s-1$ ，那么先考虑执行完 $m$ 次冒泡排序后，$r+1$ 到 $e$ 这些位置上的数，目的是将他们从 $s$ 到 $e$ 的区间和中减去。

考虑两种情况：

一种是 $e-r \le m$，那么直接可以直接视作只进行了 $e-r$ 次冒泡排序进行处理，设 $m1 = e-r$，那么 $r+1$ 到 $e$ 这些位置上的数就是 $s$ 到 $e$ 中最大的 $m1$ 个数。

那么第二种情况就是 $e-r > m$，考虑冒泡排序的时候，一个数字每一轮至多往前移动一格的位置，那么 $r+m+1$ 到 $e$ 这些位置上的数字是没有作用的，那么可以直接将 $e$ 视作 $r+m$ ，转化为第一种情况。

至于 $s$ 到 $l-1$ 的位置的处理大致相同。

## 实现

实现部分主要考虑两部分：

一部分是区间和，前缀和预处理即可。

另一部分是求区间最大的 $k$ 个数的和，用可持久化线段树维护。

## 代码
```
#include <bits/stdc++.h>
#define ll long long
using namespace std;
int n,q,UL;
int a[1000010],b[1000010];
ll sum[1000010];
void discretization()
{
	vector<int>dis;
	for(int i=1;i<=n;i++) dis.push_back(a[i]);
	sort(dis.begin(),dis.end());
	UL=unique(dis.begin(),dis.end())-dis.begin();
	for(int i=1;i<=n;i++) b[i]=lower_bound(dis.begin(),dis.begin()+UL,a[i])-dis.begin()+1;
}
struct SegmentTree
{
	int ls,rs,siz;
	ll val;
}tree[21000000];
int cnt,root[1000010];
int build(ll val)
{
	tree[++cnt].val=val;
	tree[cnt].ls=tree[cnt].rs=0;
	tree[cnt].siz=1;
	return cnt;
}
void update(int rt)
{
	int ls=tree[rt].ls,rs=tree[rt].rs;
	tree[rt].val=tree[ls].val+tree[rs].val;
	tree[rt].siz=tree[ls].siz+tree[rs].siz;
}
int insert(int rt,int l,int r,int pos,int val)
{
	int now;
	if(l==r)
	{
		if(!rt) return build(val);
		now=++cnt; tree[now]=tree[rt];
		tree[now].val+=val;
		++tree[now].siz;
		return now;
	}
	now=++cnt; tree[now]=tree[rt];
	int mid=(l+r)>>1;
	if(pos<=mid) tree[now].ls=insert(tree[rt].ls,l,mid,pos,val);
	else tree[now].rs=insert(tree[rt].rs,mid+1,r,pos,val);
	update(now);
	return now;
}
ll query(int rt1,int rt2,int k,int l,int r)
{
	if(tree[rt2].siz-tree[rt1].siz==k) return tree[rt2].val-tree[rt1].val;
	if(l==r) return (tree[rt2].val-tree[rt1].val)/(tree[rt2].siz-tree[rt1].siz)*k;
	int mid=(l+r)>>1;
	int ls1=tree[rt1].ls,rs1=tree[rt1].rs;
	int ls2=tree[rt2].ls,rs2=tree[rt2].rs;
	if(tree[rs2].siz-tree[rs1].siz>=k) return query(rs1,rs2,k,mid+1,r);
	return tree[rs2].val-tree[rs1].val+query(ls1,ls2,k-(tree[rs2].siz-tree[rs1].siz),l,mid);
}
int main()
{
	ios::sync_with_stdio(false);cin.tie(nullptr);cout.tie(nullptr);
	cin>>n>>q;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		sum[i]=sum[i-1]+a[i];
	}
	discretization();
	for(int i=1;i<=n;i++) root[i]=insert(root[i-1],1,UL,b[i],a[i]);
	while(q--)
	{
		int s,e,m,l,r,m1,m2; cin>>s>>e>>m>>l>>r;
		ll ans;
		l+=s-1; r+=s-1;
		m1=min(m,e-r); m2=min(m,e-l+1);
		ans=sum[r+m1]-sum[s-1];
		ans-=query(root[s-1],root[r+m1],m1,1,UL);
		ans-=sum[l+m2-1]-sum[s-1];
		ans+=query(root[s-1],root[l+m2-1],m2,1,UL);
		cout<<ans<<'\n';
	}
	return 0;
}
```
