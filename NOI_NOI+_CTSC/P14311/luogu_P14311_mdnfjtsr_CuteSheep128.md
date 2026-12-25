条件转换为 $2B_y \le B_x+B_y$

考虑这样一个暴力：

枚举 $y$，那么 $x,z$ 分别一定是 $[l,y),(y,r]$ 的最大值。

我们得到了 $O(nq)$ 做法。

考虑 $x,z$ 分别一定是 $[l,y),(y,r]$ 的最大值。

那么自然 $x,y,z$ 中自然有一个是区间最大值。

显然 $y$ 是最大值是不合法的。

另外两种对称现在考虑 $x$ 为最大值。

考虑分讨（天哪这是怎么想到的！）。

我们现在又有个 $z$ 为 $(x,r]$ 的最大值位置 $id$。

$y$ 自然取 $(x,z)$ 最大值，有 $A_y\le \max(A_x,A_z)$，这是合法的。

我们再讨论 $y$ 为 $id$，发现 $z$ 为 $(y,r]$ 的最大值，如果合法的话，可以证明最优解就在这二者之中。证明如下：

$y\in [x,id]$ 的情况已经被全部考虑到，若 $y\in (id,r]$，$A_y$ 一定不比 $A_{id}$ 大，$A_z$ 是向右区间的最大值自然不会比原来大。所以不存在了。

那么这组解不合法怎么办呢？

我们继续使用上面的方法：分类讨论 $y,z$ 为 $(id,r]$ 的最大值，容易发现这是个递归的过程。

现在递归是 $O(\log V)$ 层的。

考虑到这个解不合法 $(x,id,z)$，$z$ 又会成为下一个 $id$。

那么我们有 $2A_{id}>A_x+A_z$，故 $A_z<2A_{id}-A_x$，接着递归得到：

$2A_{z}>A_x+A_{z'}$ 所以有 $4A_{id}-3A_x>A_{z'}$。

容易发现 $A_{id}-A_x\le 0$ 且这个递归 $i$ 次的上界差不多为 $A_{id}+2^i(A_{id}-A_x)$，且若 $A_{id}=A_x$ 两次我们就有合法解，从而发现最多递归 $O(\log V)$ 次。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define inf 0x3f3f3f3f3f3f3f3fll
struct node{
	int l,r;
	int tag;
	pair<int,int> S;
}v[4000005];
#define id first
#define maxn second
pair<int,int> merge(pair<int,int> u,pair<int,int> v){
	if(u.maxn>v.maxn)return u;
	if(u.maxn<v.maxn)return v;
	if(u.id<v.id)return u;
	return v;
}
void pushtag(int rt,int k){
	v[rt].tag+=k;
	v[rt].S.maxn+=k;
}
void pushdown(int rt){
	int tag=v[rt].tag;v[rt].tag=0;
	pushtag(rt<<1,tag);pushtag(rt<<1|1,tag);
}
void build(int rt,int l,int r){
	v[rt].l=l;v[rt].r=r;
	if(l==r){
		v[rt].S.id=l;
		cin>>v[rt].S.maxn;
		return;
	}
	int mid=(l+r)>>1;
	build(rt<<1,l,mid);build(rt<<1|1,mid+1,r);
	v[rt].S=merge(v[rt<<1].S,v[rt<<1|1].S);
}
void add(int rt,int l,int r,int k){
	if(l<=v[rt].l&&v[rt].r<=r){
		pushtag(rt,k);
		return;
	}
	pushdown(rt);
	int mid=(v[rt].l+v[rt].r)>>1;
	if(l<=mid)add(rt<<1,l,r,k);
	if(r>=mid+1)add(rt<<1|1,l,r,k);
	v[rt].S=merge(v[rt<<1].S,v[rt<<1|1].S);
}
pair<int,int> G;
void query(int rt,int l,int r){
	if(rt==1)G={0,-inf};
	if(l<=v[rt].l&&v[rt].r<=r){
		G=merge(G,v[rt].S);
		return;
	}
	pushdown(rt);
	int mid=(v[rt].l+v[rt].r)>>1;
	if(l<=mid)query(rt<<1,l,r);
	if(r>=mid+1)query(rt<<1|1,l,r);
}

long long solver(int a,int l,int r){
	if(r-l<2)return -inf;
	query(1,l+1,r);
	long long ans=-inf;
	pair<int,int> y=G;
	if(y.id>l+1){
		query(1,l+1,y.id-1);
		pair<int,int>a0=G;
		ans=max(ans,(long long)a0.maxn+y.maxn+a);
	}
	if(y.id<r){
		query(1,y.id+1,r);
		pair<int,int>a1=G;
		if(1ll*a1.maxn+a>=2*y.maxn)ans=max((long long)a1.maxn+y.maxn+a,ans);
		else ans=max(ans,solver(a,y.id,r));
	}
	return ans;
}
long long solvel(int a,int l,int r){
	// cout<<"solvel"<<a<<" "<<l<<" "<<r<<'\n';
	if(r-l<2)return -inf;

	query(1,l,r-1);
	long long ans=-inf;
	pair<int,int> y=G;
	// cout<<y.id<<" "<<y.maxn<<'\n';
	if(y.id<r-1){
		query(1,y.id+1,r-1);
		pair<int,int>a0=G;
		ans=max(ans,(long long)a0.maxn+y.maxn+a);
	}
	if(y.id>l){
		query(1,l,y.id-1);
		pair<int,int>a1=G;
		// cout<<a1.first<<" "<<a1.second<<'\n';
		if(1ll*a1.maxn+a>=2*y.maxn)ans=max((long long)a1.maxn+y.maxn+a,ans);
		else ans=max(ans,solvel(a,l,y.id));
	}
	return ans;
}
void getans(int l,int r){
	query(1,l,r);
	pair<int,int> a=G;
	long long ans1=solver(a.maxn,a.id,r);
	long long ans2=solvel(a.maxn,l,a.id);
	// cout<<ans1<<" "<<ans2<<'\n';
	ans1=max(ans1,ans2);
	if(ans1<=-inf/2)cout<<"No\n";
	else cout<<ans1<<'\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,q;
	cin>>n>>q;
	build(1,1,n);
	while(q--){
		int l,r,opt;
		cin>>opt>>l>>r;
		if(opt==1)getans(l,r);
		else {cin>>opt;add(1,l,r,opt);}
	}
	return 0;
}
```
