## 题目大意
维护一个序列的正序和逆序单调栈，支持单点增和查询两单调栈面积交。

## 思路

由于只需支持单点加，显然可用两棵线段树维护单调栈，修改第 $x$ 个数时，查询 $\le a_x$ 的位置 $t$，将 $x$ 到 $t$ 覆盖成 $a_x$ 就行了。

查询时求出两个单调栈交点即可。

使用线段树二分，总时间复杂度 $O(n\log n)$。

Code：

```cpp
/*

		2025.9.4

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pb push_back
#define RG register
using namespace std;
typedef pair<int,int>P;
const int MAXN=100005;
struct ST{
	struct node{
		int l,r,w,d,mx,mn;
	}tree[MAXN*4];
	void build(int x,int l,int r){
		tree[x].w=tree[x].d=tree[x].mx=tree[x].mn=0;
		tree[x].l=l,tree[x].r=r;
		if(l==r)return ;
		int mid=(l+r)>>1;
		build(x*2,l,mid);
		build(x*2+1,mid+1,r);
	}
	void down(int x){
		tree[x*2].d=tree[x*2+1].d=tree[x].d;
		tree[x*2].mx=tree[x*2].mn=tree[x].d;
		tree[x*2+1].mx=tree[x*2+1].mn=tree[x].d;
		tree[x*2].w=tree[x].d*(tree[x*2].r-tree[x*2].l+1);
		tree[x*2+1].w=tree[x].d*(tree[x*2+1].r-tree[x*2+1].l+1);
		tree[x].d=0;
	}
	void add(int x,int l,int r,int t){
		if(r<l)return ;
		if(tree[x].l>=l&&tree[x].r<=r){
			tree[x].d=tree[x].mx=tree[x].mn=t;
			tree[x].w=t*(tree[x].r-tree[x].l+1);
			return ;
		}
		if(tree[x].d)down(x);
		int mid=(tree[x].l+tree[x].r)>>1;
		if(l<=mid)add(x*2,l,r,t);
		if(r>mid)add(x*2+1,l,r,t);
		tree[x].w=tree[x*2].w+tree[x*2+1].w;
		tree[x].mx=max(tree[x*2].mx,tree[x*2+1].mx);
		tree[x].mn=min(tree[x*2].mn,tree[x*2+1].mn);
	}
	int gt(int x,int l){
		if(tree[x].l==tree[x].r)return tree[x].w;
		if(tree[x].d)down(x);
		int mid=(tree[x].l+tree[x].r)>>1;
		if(l<=mid)return gt(x*2,l);
		return gt(x*2+1,l);
	}
	int gtl(int x,int t){
		if(tree[x].l==tree[x].r)return tree[x].l;
		if(tree[x].d)down(x);
		if(tree[x*2+1].mn>=t)return gtl(x*2,t);
		return gtl(x*2+1,t);
	}
	int gtr(int x,int t){
		if(tree[x].l==tree[x].r)return tree[x].l;
		if(tree[x].d)down(x);
		if(tree[x*2].mn<t)return gtr(x*2,t);
		return gtr(x*2+1,t);
	}
	int ask(int x,int l,int r){
		if(r<l)return 0;
		if(tree[x].l>=l&&tree[x].r<=r)return tree[x].w;
		if(tree[x].d)down(x);
		int mid=(tree[x].l+tree[x].r)>>1,ans=0;
		if(l<=mid)ans=ask(x*2,l,r);
		if(r>mid)ans+=ask(x*2+1,l,r);
		return ans;
	}
}sl,sr;
int gt(int x){
	if(sl.tree[x].l==sl.tree[x].r)return sl.tree[x].l;
	if(sl.tree[x].d)sl.down(x);
	if(sr.tree[x].d)sr.down(x);
	if(sl.tree[x*2].mx>=sr.tree[x*2].mn)return gt(x*2);
	return gt(x*2+1);
}
int n,m,S,a[MAXN];
void add(int x,int y){
	a[x]+=y;S+=y;
	int l=x,r=n;
	l=sl.gtl(1,a[x]);
	if(l<x||sl.gt(1,l)<a[x])sl.add(1,x,l,a[x]);
	l=sr.gtr(1,a[x]);
	if(l<x||sr.gt(1,l)<a[x])sr.add(1,l,x,a[x]);
}
void solve(){
	cin>>n;for(int i=1;i<=n;i++)a[i]=0;
	if(n==1){
		cin>>m;cin>>m;
		for(int i=1,x,y;i<=m;i++)cin>>x>>y,cout<<"0\n";
		return;
	}
	S=0;sl.build(1,1,n);sr.build(1,1,n);
	for(int i=1,x;i<=n;i++)cin>>x,add(i,x);
	cin>>m;
	while(m--){
		int x,y;cin>>x>>y;
		add(x,y);
		int l=1,r=n;
		l=gt(1);
		cout<<max(0ll,sl.ask(1,1,l-1)+sr.ask(1,l,n)-S)<<"\n";
	}
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	int T;cin>>T;
	while(T--)solve();
	return 0;
}
```
