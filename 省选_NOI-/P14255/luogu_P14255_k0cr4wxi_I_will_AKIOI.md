考虑维护第 $i$ 个站点能到达的编号最小的**站点位置** $b_i$。那么修改操作就是对于 $j\in[x,y]$，令 $b_j\leftarrow \max(b_j,p_{y+1})$。查询操作就是求 $\min_{j=1}^x \max(b_j,p_y)-p_j$。

注意到 $b$ 是单调不降的。若存在 $b_{j-1}>b_j$，那么造成这一次操作的 $y$ 一定 $\ge j$，因此 $b_j$ 也会被取到 $\max$，故不存在下降情况。

那么我们就可以使用线段树维护 $b$。由于区间取 $\max$ 不利于我们接下来的操作，但是区间赋值是好做的。由于 $b$ 有单调性，因此在线段树上二分出最大的下标 $k$ 使得 $b_k\le p_{y+1},k\in[x,y]$。仅需将区间 $[x,k]$ 赋值为 $p_{y+1}$，$p$ 中 $[k+1,x]$ 的部分都大于 $p_{y+1}$，因此不受影响。

查询操作同理，拆分成 $b_j\le p_y$ 和 $b_j>p_y$ 的情况，同样线段树二分。对于 $b_j\le p_y$ 的情况，$\max$ 会取到 $p_y$，就是求 $\min_{j=1}^x p_y-p_j$，区间查一下 $p_j$ 的最大值。对 $b_j>p_y$，$\max$ 会取到 $b_j$，就是问 $b_j-p_j$ 的最小值，同样可以维护，下传赋值标记的时候用标记减去区间 $p_j$ 的最大值就是 $b_j-p_j$ 的最小值。最终时间复杂度 $O(Tn\log n)$。

代码中注释的部分是暴力，可以参考一下。

```cpp
#include<bits/stdc++.h>
#define N 100005
using namespace std;
int n,m,a[N],b[N];
struct Data{int a,b,c,tag;};
struct SGT
{
	Data t[N*4];
	void pushup(int k)
	{
		t[k].a=max(t[k*2].a,t[k*2+1].a);
		t[k].b=min(t[k*2].b,t[k*2+1].b);
		t[k].c=min(t[k*2].c,t[k*2+1].c);
		return;
	}
	void maketag(int k,int x)
	{
		t[k].b=t[k].tag=x;
		t[k].c=x-t[k].a;
		return;
	}
	void pushdown(int k)
	{
		maketag(k*2,t[k].tag);
		maketag(k*2+1,t[k].tag);
		t[k].tag=-1;
		return;
	}
	void build(int k,int l,int r)
	{
		t[k].tag=-1;
		if(l==r)
		{
			t[k].a=t[k].b=a[l];
			t[k].c=0;
			return;
		}
		int mid=l+r>>1;
		build(k*2,l,mid);
		build(k*2+1,mid+1,r);
		pushup(k);
		return;
	}
	void update(int k,int l,int r,int ql,int qr,int x)//区间推平 b 
	{
		if(ql<=l&&r<=qr) {maketag(k,x);return;}
		int mid=l+r>>1;
		if(t[k].tag!=-1) pushdown(k);
		if(ql<=mid) update(k*2,l,mid,ql,qr,x);
		if(qr>mid) update(k*2+1,mid+1,r,ql,qr,x);
		pushup(k);
		return;
	}
	int search(int k,int l,int r,int ql,int qr,int x)//b最后一个<=x的下标
	{
		if(l==r) return l;
		if(t[k].tag!=-1) pushdown(k);
		int mid=l+r>>1;
		if(qr>mid)
		{
			if(t[k*2+1].b<=x) return search(k*2+1,mid+1,r,ql,qr,x);
		}
		if(ql<=mid)
		{
			if(t[k*2].b<=x) return search(k*2,l,mid,ql,qr,x);
		}
		return 0;
	}
	int query1(int k,int l,int r,int ql,int qr)//min(b-a)
	{
		if(ql<=l&&r<=qr) return t[k].c;
		if(t[k].tag!=-1) pushdown(k);
		int mid=l+r>>1,res=2e9;
		if(ql<=mid) res=min(res,query1(k*2,l,mid,ql,qr));
		if(qr>mid) res=min(res,query1(k*2+1,mid+1,r,ql,qr));
		return res;
	}
	int query2(int k,int l,int r,int ql,int qr)//max(a)
	{
		if(ql<=l&&r<=qr) return t[k].a;
		if(t[k].tag!=-1) pushdown(k);
		int mid=l+r>>1,res=0;
		if(ql<=mid) res=max(res,query2(k*2,l,mid,ql,qr));
		if(qr>mid) res=max(res,query2(k*2+1,mid+1,r,ql,qr));
		return res;
	}
}t;
void solve()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i],b[i]=a[i];
	a[n+1]=2e9;
	t.build(1,1,n);
	while(m--)
	{
		int op,x,y;
		cin>>op>>x>>y;
		if(op==1)
		{
			int p=t.search(1,1,n,x,y,a[y+1]);
			if(x<=p) t.update(1,1,n,x,p,a[y+1]);
//			for(int i=x;i<=y;i++) b[i]=max(b[i],a[y+1]);
			//二分最后一个小于 a[y+1] 的下标，区间赋值 
		}
		else
		{
			int ans=2e9;
			int p=t.search(1,1,n,1,x,a[y]);
//			cout<<p<<" "<<t.query2(1,1,n,1,p)<<endl;
			if(p) ans=min(ans,a[y]-t.query2(1,1,n,1,p));
			if(p+1<=x) ans=min(ans,t.query1(1,1,n,p+1,x));
//			for(int i=1;i<=x;i++) ans=min(ans,max(b[i],a[y])-a[i]);
			//由于 b 递增，二分最后一个 b[i]<=a[y]，查询 b[i]-a[i] 最小值
			//a[y]-区间最大值
			//即支持区间推平 b，查询 a/b 最小值和 b[i]-a[i] 最小值 
			if(ans>=1e9) cout<<-1<<"\n";
			else cout<<ans<<"\n";
		}
	}
	return;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```
