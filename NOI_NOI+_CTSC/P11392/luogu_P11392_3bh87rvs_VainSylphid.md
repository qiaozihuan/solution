看到要找一个三元组，容易想到的事情是去分析支配对。如果直接分析三元组的性质会很困难，但是如果我们把目光集中在 $a,b$ 上，会得到一个很重要的观察：若存在 $i$ 使得 $a<i<b$ 且 $A_a,A_b\leq A_i$，那么把 $a$ 换成 $i$，和没有变小，能贡献的询问区间却变多了。

因此，我们只需要关注满足 $a,b$ 之间的所有数都小于 $\min(A_a,A_b)$ 的 $a,b$ 对。进一步观察发现实际上只有每个数和它左侧或右侧第一个大于等于它的数满足这样的条件。所以这样的 $a,b$ 对的数量是 $O(N)$ 的，可以用单调栈求出。

找出所有 $a,b$ 对后，考虑能和 $a,b$ 对产生贡献的 $c$ 的形式，应当满足 $c-b\geq b-a$ 也就是 $c\geq 2b-a$。那么容易想到的一个事情是从左到右扫描线，对于每个 $a,b$ 对，在 $2b-a$ 的位置加入它的贡献，同时用线段树维护 $A_c$ 的区间最大值以及 $A_a+A_b+A_c$ 的区间最大值（维护前者是为了在修改时快速维护后者）。为了进行查询，在建立线段树前需要将 $a,b$ 对按照 $A_a$ 从小到大排序（注意排序的顺序和插入线段树的顺序是不同的），这样查询的就是线段树上一段连续区间的 $A_a+A_b+A_c$ 的最大值。

然后就做完了，时间复杂度 $O((N+Q)\log N)$。不过这真的是蓝题么？


```cpp
#include<bits/stdc++.h>
#define ll long long
#define inf 0x3f3f3f3f
using namespace std;
struct sgt{
	int v[4000005],w[4000005],d[4000005];
	void pushdown(int p)
	{
		if(!w[p])
			return;
		d[p << 1] = max(d[p << 1],v[p << 1] + w[p]);
		w[p << 1] = max(w[p << 1],w[p]);
		d[p << 1 | 1] = max(d[p << 1 | 1],v[p << 1 | 1] + w[p]);
		w[p << 1 | 1] = max(w[p << 1 | 1],w[p]);
		w[p] = 0;
	}
	void pushup(int p)
	{
		v[p] = max(v[p << 1],v[p << 1 | 1]);
		d[p] = max(d[p << 1],d[p << 1 | 1]);
	}
	void build(int p,int l,int r)
	{
		if(l == r)
		{
			v[p] = -inf,w[p] = 0,d[p] = -inf;
			return;
		}
		int mid = l + r >> 1;
		build(p << 1,l,mid);
		build(p << 1 | 1,mid + 1,r);
		pushup(p);
	}
	void insert(int p,int l,int r,int x,int k)
	{
		if(l == r)
		{
			v[p] = k;
			w[p] = 0;
			d[p] = k + w[p];
			return;
		}
		pushdown(p);
		int mid = l + r >> 1;
		if(x <= mid)
			insert(p << 1,l,mid,x,k);
		else
			insert(p << 1 | 1,mid + 1,r,x,k);
		pushup(p);
	}
	void modify(int p,int l,int r,int x,int y,int k)
	{
		if(x <= l && r <= y)
		{
			w[p] = max(w[p],k);
			d[p] = max(d[p],v[p] + k);
			return;
		}
		pushdown(p);
		int mid = l + r >> 1;
		if(x <= mid)
			modify(p << 1,l,mid,x,y,k);
		if(y > mid)
			modify(p << 1 | 1,mid + 1,r,x,y,k);
		pushup(p);
	}
	int query(int p,int l,int r,int x,int y)
	{
		if(x <= l && r <= y)
			return d[p];
		pushdown(p);
		int mid = l + r >> 1;
		if(x <= mid && y > mid)
			return max(query(p << 1,l,mid,x,y),query(p << 1 | 1,mid + 1,r,x,y));
		else if(x <= mid)
			return query(p << 1,l,mid,x,y);
		return query(p << 1 | 1,mid + 1,r,x,y);
	}
}tr;
int n,m,a[500005],stk[500005],tp,pre[500005],nxt[500005];
struct node{
	int pa,pb,s;
}t[1000005];
int pos;
vector<int> v[500005];
bool cmp(node A,node B)
{
	return A.pa < B.pa;
}
int ql[500005],qr[500005],ans[500005];
vector<int> q[500005];
int main()
{
	scanf("%d",&n);
	for(int i = 1;i <= n;i++)
		scanf("%d",&a[i]);
	for(int i = 1;i <= n;i++)
	{
		pre[i] = 0;
		while(tp && a[stk[tp]] < a[i])
			tp--;
		if(tp)
			pre[i] = stk[tp];
		stk[++tp] = i;
	}
	tp = 0;
	for(int i = n;i;i--)
	{
		nxt[i] = n + 1;
		while(tp && a[stk[tp]] < a[i])
			tp--;
		if(tp)
			nxt[i] = stk[tp];
		stk[++tp] = i;
	}
	for(int i = 1;i <= n;i++)
	{
		if(pre[i] > 0)
			t[++pos] = {pre[i],i,a[pre[i]] + a[i]};
		if(nxt[i] <= n)
			t[++pos] = {i,nxt[i],a[i] + a[nxt[i]]};
	}
	sort(t + 1,t + 1 + pos,cmp);
	for(int i = 1;i <= pos;i++)
		if(2 * t[i].pb - t[i].pa <= n)
			v[2 * t[i].pb - t[i].pa].push_back(i);
	scanf("%d",&m);
	for(int i = 1;i <= m;i++)
		scanf("%d%d",&ql[i],&qr[i]),q[qr[i]].push_back(i);
	tr.build(1,1,pos);
	for(int i = 1;i <= n;i++)
	{
		for(auto j : v[i])
			tr.insert(1,1,pos,j,t[j].s);
		tr.modify(1,1,pos,1,pos,a[i]);
		for(auto j : q[i])
		{
			int pl = 1,pr = pos;
			while(pl <= pr)
			{
				int mid = pl + pr >> 1;
				if(t[mid].pa < ql[j])
					pl = mid + 1;
				else
					pr = mid - 1;
			}
			ans[j] = tr.query(1,1,pos,pl,pos);
		}
	}
	for(int i = 1;i <= m;i++)
		printf("%d\n",ans[i]);
	return 0;
}
```
