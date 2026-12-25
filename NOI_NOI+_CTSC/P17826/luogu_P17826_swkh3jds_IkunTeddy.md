简单题。

考虑哪些柱子不会被淹没，当且仅当这个点是前缀最大值或后缀最大值。因为如果都不是，那么左边和右边一定都存在一个比他更高的柱子，这样水流不出去就一定会淹没他。

把区间 $[l,r]$ 最大值的位置拿出来，设为 $p$，就把区间分成了两段，前缀最大值一定在左边，后缀最大值一定在右边，两个就独立了。

考虑不带修的情况，我们考虑兔队线段树，4 操作就直接维护这个区间的前缀最值个数即可。

5 操作的话，每个人水的高度也是简单的，找到它左边的最大值和右边的最大值，那么水的高度就是两个中更小的一个。由于我们把区间按 $p$ 分开了，那么在左边点 $x$ 的答案就是 $(\max\limits_{i=l}^{x}h_i)-h_x$，右边同理，我们就是需要维护这个的和即可，这个也是可以兔队线段树简单维护的。

考虑修改，这个也是简单的，只要我们能够 pushdown 也是可以维护的，加操作不会影响修改线段树区间的前缀最值位置，区间覆盖操作会使整个区间变成前缀最值，所以 pushdown 时的信息可以快速维护正确。

由于我们还需要维护后缀最值，为了避免再写一棵线段树，我们把原序列翻转过来就可以维护前缀最值了。

时间复杂度 $O(n\log^2 n)$。

就是稍微难写了一点。

# Code

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
//
const int maxn=2e5+10;
int n,q;
int a[maxn];
struct Segment{
	struct node{
		int ls,rs;
		pair<int,int>mx;
		ll sum;
		ll ans1,ans2;
		int taga,tagm;
	}tree[maxn<<1];
	int rt,nodecnt;
	inline void modify(int v,int l,int r,int k){
		tree[v].mx.first=k;
		tree[v].sum=1ll*(r-l+1)*k;
		tree[v].ans1=r-l+1,tree[v].ans2=1ll*(r-l+1)*k;
		tree[v].taga=0,tree[v].tagm=k;
	}
	inline void add(int v,int l,int r,int k){
		tree[v].mx.first+=k;
		tree[v].sum+=1ll*(r-l+1)*k;
		tree[v].ans2+=1ll*(r-l+1)*k;
		tree[v].taga+=k;
	}
	inline void pushdown(int v,int l,int r){
		int mid=(l+r)>>1;
		if(~tree[v].tagm){
			modify(tree[v].ls,l,mid,tree[v].tagm);
			modify(tree[v].rs,mid+1,r,tree[v].tagm);
			tree[v].tagm=-1;
		}
		if(tree[v].taga){
			add(tree[v].ls,l,mid,tree[v].taga);
			add(tree[v].rs,mid+1,r,tree[v].taga);
			tree[v].taga=0;
		}
	}
	inline ll calc1(int v,int l,int r,int mx){
		if(l==r)return tree[v].mx.first>=mx;
		pushdown(v,l,r);
		int mid=(l+r)>>1;
		if(tree[tree[v].ls].mx.first>=mx)return calc1(tree[v].ls,l,mid,mx)+tree[v].ans1-tree[tree[v].ls].ans1;
		else return calc1(tree[v].rs,mid+1,r,mx);
	}
	inline ll calc2(int v,int l,int r,int mx){
		if(l==r)return max(tree[v].mx.first,mx);
		pushdown(v,l,r);
		int mid=(l+r)>>1;
		if(tree[tree[v].ls].mx.first>=mx)return calc2(tree[v].ls,l,mid,mx)+tree[v].ans2-tree[tree[v].ls].ans2;
		else return 1ll*(mid-l+1)*mx+calc2(tree[v].rs,mid+1,r,mx);
	}
	inline void pushup(int v,int l,int r){
		int mid=(l+r)>>1;
		tree[v].mx=max(tree[tree[v].ls].mx,tree[tree[v].rs].mx);
		tree[v].sum=tree[tree[v].ls].sum+tree[tree[v].rs].sum;
		tree[v].ans1=tree[tree[v].ls].ans1+calc1(tree[v].rs,mid+1,r,tree[tree[v].ls].mx.first);
		tree[v].ans2=tree[tree[v].ls].ans2+calc2(tree[v].rs,mid+1,r,tree[tree[v].ls].mx.first);
	}
	int build(int l,int r){
		int v=++nodecnt;
		tree[v].taga=0,tree[v].tagm=-1;
		if(l==r){
			tree[v].mx={a[l],l};
			tree[v].sum=a[l];
			tree[v].ans1=1,tree[v].ans2=a[l];
			return v;
		}
		int mid=(l+r)>>1;
		tree[v].ls=build(l,mid),tree[v].rs=build(mid+1,r);
		pushup(v,l,r);
		return v;
	}
	void updatea(int v,int l,int r,int L,int R,int k){
		if(l>=L&&r<=R)return add(v,l,r,k),void();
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
	pair<int,int> askmax(int v,int l,int r,int L,int R){
		if(l>=L&&r<=R)return tree[v].mx;
		pushdown(v,l,r);
		int mid=(l+r)>>1;pair<int,int>ans={-1,0};
		if(L<=mid)ans=max(ans,askmax(tree[v].ls,l,mid,L,R));
		if(R>mid)ans=max(ans,askmax(tree[v].rs,mid+1,r,L,R));
		return ans;
	}
	ll asksum(int v,int l,int r,int L,int R){
		if(l>=L&&r<=R)return tree[v].sum;
		pushdown(v,l,r);
		int mid=(l+r)>>1;ll ans=0;
		if(L<=mid)ans+=asksum(tree[v].ls,l,mid,L,R);
		if(R>mid)ans+=asksum(tree[v].rs,mid+1,r,L,R);
		return ans;
	}
	int mx;
	ll ask1(int v,int l,int r,int L,int R){
		if(l>=L&&r<=R){
			ll ans=calc1(v,l,r,mx);
			mx=max(mx,tree[v].mx.first);
			return ans;
		}
		pushdown(v,l,r);
		int mid=(l+r)>>1;ll ans=0;
		if(L<=mid)ans+=ask1(tree[v].ls,l,mid,L,R);
		if(R>mid)ans+=ask1(tree[v].rs,mid+1,r,L,R);
		return ans;
	}
	ll ask2(int v,int l,int r,int L,int R){
		if(l>=L&&r<=R){
			ll ans=calc2(v,l,r,mx);
			mx=max(mx,tree[v].mx.first);
			return ans;
		}
		pushdown(v,l,r);
		int mid=(l+r)>>1;ll ans=0;
		if(L<=mid)ans+=ask2(tree[v].ls,l,mid,L,R);
		if(R>mid)ans+=ask2(tree[v].rs,mid+1,r,L,R);
		return ans;
	}
	ll ask1(int l,int r){
		mx=0;
		return ask1(rt,1,n,l,r);
	}
	ll ask2(int l,int r){
		mx=0;
		return ask2(rt,1,n,l,r);
	}
}t1,t2;
int main(){
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	t1.rt=t1.build(1,n);
	reverse(a+1,a+n+1);
	t2.rt=t2.build(1,n);
	reverse(a+1,a+n+1);
	while(q--){
		int op,l,r,k;
		cin>>op;
		if(op==1){
			cin>>l>>k;
			t1.updatem(t1.rt,1,n,l,l,k),t2.updatem(t2.rt,1,n,n-l+1,n-l+1,k);
		}else if(op==2){
			cin>>l>>r>>k;
			t1.updatem(t1.rt,1,n,l,r,k),t2.updatem(t2.rt,1,n,n-r+1,n-l+1,k);
		}else if(op==3){
			cin>>l>>r>>k;
			t1.updatea(t1.rt,1,n,l,r,k),t2.updatea(t2.rt,1,n,n-r+1,n-l+1,k);
		}else if(op==4){
			cin>>l>>r;
			int p=t1.askmax(t1.rt,1,n,l,r).second;
			ll ans=t1.ask1(l,p)+t2.ask1(n-r+1,n-p+1)-1;
			cout<<ans<<'\n';
		}else{
			cin>>l>>r;
			int p=t1.askmax(t1.rt,1,n,l,r).second;
			ll ans=t1.ask2(l,p)-t1.asksum(t1.rt,1,n,l,p)+t2.ask2(n-r+1,n-p+1)-t2.asksum(t2.rt,1,n,n-r+1,n-p+1);
			cout<<ans<<'\n';
		}
	}
	
	return 0;
}
```
