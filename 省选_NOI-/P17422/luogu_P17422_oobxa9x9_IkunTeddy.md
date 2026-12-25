# 题目分析

把 $n,m$ 视作同阶。

我们先考虑把询问点 $y$ 再分成 $y\ge x$ 和 $y<x$ 两类。

先考虑 $y\ge x$ 的情形，我们先考虑找到 $x$ 后面第一个大于它的点 $p$，显然 $[x,p-1]$ 中的点都是合法的，剩下的合法点就是后缀 $[p,n]$ 中的所有非严格前缀最值了。

## 法一

考虑使用兔队线段树维护前缀最值个数，有修改也比较简单，我们在 pushdown 时，对于加标记显然不会修改区间的答案，对于赋值标记整个区间都会成为前缀最值，就直接做完了。

时间复杂度 $O(n\log ^2n)$。

## 法二

考虑分块，我们直接将每个块内都维护出块中的前缀最值。修改时，散块重构，整块打标记。查询时，散块直接暴力枚举，整块直接二分。这样可以做到 $O(n\sqrt{n\log n})$。

非常不优秀，考虑优化，瓶颈在于查询的二分，考虑离线下来逐块处理，由于只会有 $O(m)$ 个散块被重构，所以本质不同的块也只有 $O(m)$ 个，我们把对应查询挂在对应时刻的块上，然后直接跑双指针即可，但是在处理到每个块时需要对询问提前排序，再挂到对应的块上，这个考虑基数排序即可。

时间复杂度 $O(n\sqrt n)$。

# Code

重现赛上只写了兔队做法。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
//
const int maxn=1e5+10;
int T,n,q;
int a[maxn];
struct Segment{
	struct node{
		int ls,rs;
		ll taga,tagm;
		ll mx;
		int cnt;
		node(){ls=rs=taga=tagm=mx=cnt=0;}
	}tree[maxn<<1];
	int rt,nodecnt;
	void clear(){
		for(int i=0;i<=nodecnt;i++)tree[i]=node();
		rt=nodecnt=0;
	}
	inline void add(int v,ll k){tree[v].mx+=k,tree[v].taga+=k;}
	inline void modify(int v,int l,int r,ll k){tree[v].mx=k,tree[v].cnt=r-l+1,tree[v].taga=0,tree[v].tagm=k;}
	inline void pushdown(int v,int l,int r){
		int mid=(l+r)>>1;
		if(tree[v].tagm){
			modify(tree[v].ls,l,mid,tree[v].tagm),modify(tree[v].rs,mid+1,r,tree[v].tagm);
			tree[v].tagm=0;
		}
		if(tree[v].taga){
			add(tree[v].ls,tree[v].taga),add(tree[v].rs,tree[v].taga);
			tree[v].taga=0;
		}
	}
	inline int calc(int v,int l,int r,ll k){
		if(l==r)return tree[v].mx>=k;
		pushdown(v,l,r);
		int mid=(l+r)>>1;
		if(tree[tree[v].ls].mx>=k)return calc(tree[v].ls,l,mid,k)+tree[v].cnt-tree[tree[v].ls].cnt;
		else return calc(tree[v].rs,mid+1,r,k);
	}
	inline void pushup(int v,int l,int r){
		int mid=(l+r)>>1;
		tree[v].mx=max(tree[tree[v].ls].mx,tree[tree[v].rs].mx);
		tree[v].cnt=tree[tree[v].ls].cnt+calc(tree[v].rs,mid+1,r,tree[tree[v].ls].mx);
	}
	int build(int l,int r){
		int v=++nodecnt;
		if(l==r){
			tree[v].mx=a[l],tree[v].cnt=1;
			return v;
		}
		int mid=(l+r)>>1;
		tree[v].ls=build(l,mid),tree[v].rs=build(mid+1,r);
		pushup(v,l,r);
		return v;
	}
	void updatea(int v,int l,int r,int L,int R,int k){
		if(l>=L&&r<=R)return add(v,k),void();
		pushdown(v,l,r);
		int mid=(l+r)>>1;
		if(L<=mid)updatea(tree[v].ls,l,mid,L,R,k);
		if(R>mid)updatea(tree[v].rs,mid+1,r,L,R,k);
		pushup(v,l,r);
	}
	void updatem(int v,int l,int r,int L,int R,int k){
		if(l>=L&&r<=R)return modify(v,l,r,k),void();
		pushdown(v,l,r);
		int mid=(l+r)>>1;
		if(L<=mid)updatem(tree[v].ls,l,mid,L,R,k);
		if(R>mid)updatem(tree[v].rs,mid+1,r,L,R,k);
		pushup(v,l,r);
	}
	ll askmax(int v,int l,int r,int L,int R){
		if(l>=L&&r<=R)return tree[v].mx;
		pushdown(v,l,r);
		int mid=(l+r)>>1;ll ans=0;
		if(L<=mid)ans=max(ans,askmax(tree[v].ls,l,mid,L,R));
		if(R>mid)ans=max(ans,askmax(tree[v].rs,mid+1,r,L,R));
		return ans;
	}
	int find(int v,int l,int r,int L,int R,ll k){
		if(l==r)return tree[v].mx>k?l:0;
		pushdown(v,l,r);
		int mid=(l+r)>>1;
		if(l>=L&&r<=R){
			if(tree[tree[v].ls].mx>k)return find(tree[v].ls,l,mid,L,R,k);
			if(tree[tree[v].rs].mx>k)return find(tree[v].rs,mid+1,r,L,R,k);
			return 0;
		}
		int ans=0;
		if(L<=mid)ans=find(tree[v].ls,l,mid,L,R,k);
		if(ans)return ans;
		if(R>mid)ans=find(tree[v].rs,mid+1,r,L,R,k);
		return ans;
	}
	ll mx;
	int ask(int v,int l,int r,int L,int R){
		if(l>=L&&r<=R){
			int ans=calc(v,l,r,mx);
			mx=max(mx,tree[v].mx);
			return ans;
		}
		pushdown(v,l,r);
		int mid=(l+r)>>1,ans=0;
		if(L<=mid)ans+=ask(tree[v].ls,l,mid,L,R);
		if(R>mid)ans+=ask(tree[v].rs,mid+1,r,L,R);
		return ans;
	}
	inline int ask(int l,int r,ll k){
		mx=k;
		return ask(rt,1,n,l,r);
	}
}t1,t2;
inline int askr(int x,int l,int r){
	if(l>r)return 0;
	int p=t1.find(t1.rt,1,n,x+1,r,t1.askmax(t1.rt,1,n,x,x));
	if(!p)return r-l+1;
	if(p<l)return t1.ask(l,r,t1.askmax(t1.rt,1,n,x,l-1));
	else return p-l+t1.ask(p,r,0);
}
inline int askl(int x,int l,int r){
	if(l>r)return 0;
	int p=t2.find(t2.rt,1,n,n-(x-1)+1,n-l+1,t2.askmax(t2.rt,1,n,n-x+1,n-x+1));
	if(!p)return r-l+1;
	if(p<n-r+1)return t2.ask(n-r+1,n-l+1,t2.askmax(t2.rt,1,n,n-x+1,n-(r+1)+1));
	else return p-(n-r+1)+t2.ask(p,n-l+1,0);
}
int main(){
	cin>>T;
	while(T--){
		t1.clear(),t2.clear();
		cin>>n>>q;
		for(int i=1;i<=n;i++)cin>>a[i];
		t1.rt=t1.build(1,n);
		reverse(a+1,a+n+1);
		t2.rt=t2.build(1,n);
		reverse(a+1,a+n+1);
		while(q--){
			int op,l,r,k;
			cin>>op>>l>>r>>k;
			if(op==1)t1.updatea(t1.rt,1,n,l,r,k),t2.updatea(t2.rt,1,n,n-r+1,n-l+1,k);
			else if(op==2)t1.updatem(t1.rt,1,n,l,r,k),t2.updatem(t2.rt,1,n,n-r+1,n-l+1,k);
			else{
				if(k<l)cout<<askr(k,l,r)<<'\n';
				else if(k>r)cout<<askl(k,l,r)<<'\n';
				else cout<<askl(k,l,k-1)+askr(k,k+1,r)+1<<'\n';
			}
		}
	}
	
	return 0;
}
```
