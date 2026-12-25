先进行一些观察：假设 $B_x,B_y,B_z$ 中没有任何一个全局最大值，那么设 $B_p$ 为全局最大值，若 $p<y$ 则将 $x$ 调整为 $p$，若 $p>y$ 则将 $z$ 调整为 $p$ 一定不劣。所以 $x$ 与 $z$ 必然有一个为全局最大值。不妨设 $x$ 为全局最大值。那么我们现在只考虑 $[x,m]$ 这一段数。我们先取出前三大值，不妨设分别为 $B_x,B_y,B_z$。如果 $B_y$ 为三个中的最小值那么一定满足条件，如果 $B_z$ 为最小值，那么不满足条件当且仅当 $B_x-B_y<B_y-B_z$。此时我们取出第四小值。如果它所在的位置 $\in[x,z]$ 那么我们显然能在这四个位置中选出三个位置满足条件，这是十分优秀的。所以再假设这个位置 $>z$，不妨设为 $w$，那么它们四个无法选出三个位置当且仅当 $B_x-B_z<B_z-B_w$。后面的我们进行类似的操作，那么这样的过程显然不会超过 $\mathcal O(\log V)$ 次，也就是说 $B_z$ 必然是 $[x,m]$ 中前 $\mathcal O(\log V)$ 大的数。

那么对于原问题，我们使用线段树维护 $A$ 序列，然后直接枚举 $z$ 选哪个数即可。中间的 $y$ 需要满足 $2A_y\le A_x+A_z$，也可以使用线段树求出。时间复杂度 $\mathcal O(n+q\log V(\log n+\log V))$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,q,a[1000005],op,l,r,x,B=32;
class Segment_Tree{public:
	struct tree{
		int l,r,mx,p1,p2,flag;
		friend tree operator+(const tree&a,const tree&b){
			if(a.l==-1)return b;tree c;c.l=a.l,c.r=b.r,c.flag=0;
			c.mx=max(a.mx,b.mx);
			if(c.mx==a.mx)c.p1=a.p1;else c.p1=b.p2;if(c.mx==b.mx)c.p2=b.p2;else c.p2=a.p2;return c;
		}
	}tr[4000005];
	void pushtag(int u,int k){tr[u].mx+=k,tr[u].flag+=k;}
	void pushdown(int u){
		if(!tr[u].flag)return;
		pushtag(u<<1,tr[u].flag),pushtag(u<<1|1,tr[u].flag);
		tr[u].flag=0;
	}
	void build(int u,int l,int r){
		tr[u]={l,r,0,0,0,0};
		if(l==r){tr[u].mx=a[l],tr[u].p1=tr[u].p2=l;return;}
		int mid=l+r>>1;build(u<<1,l,mid),build(u<<1|1,mid+1,r);
		tr[u]=tr[u<<1]+tr[u<<1|1];
	}
	void change(int u,int l,int r,int k){
		if(tr[u].l>=l&&tr[u].r<=r){pushtag(u,k);return;}
		int mid=tr[u].l+tr[u].r>>1;pushdown(u);
		if(l<=mid)change(u<<1,l,r,k);
		if(r>mid)change(u<<1|1,l,r,k);tr[u]=tr[u<<1]+tr[u<<1|1];
	}
	tree query(int u,int l,int r){
		if(tr[u].l>=l&&tr[u].r<=r)return tr[u];
		int mid=tr[u].l+tr[u].r>>1;tree res;res.l=res.r=-1;
		pushdown(u);
		if(l<=mid)res=res+query(u<<1,l,r);
		if(r>mid)res=res+query(u<<1|1,l,r);
		return res;
	}
}t;
int query1(int l,int r){
	auto p=t.query(1,l,r);int o=p.p1;
	if(o+2>r)return -1e18;
	vector<pair<int,int>>v;int ans=-1e18;
	for(int i=1;i<=B;i++){
		auto xx=t.query(1,o+1,r);
		if(xx.mx<-1e10)break;
		v.emplace_back(xx.p2,xx.mx),t.change(1,xx.p2,xx.p2,-1e18);
	}
	for(auto x:v)for(auto y:v)if(x.first<y.first)if(x.second*2<=p.mx+y.second)ans=max(ans,x.second+y.second+p.mx);
	for(auto x:v)if(x.first>o+1){
		auto xx=t.query(1,o+1,x.first-1);
		ans=max(ans,x.second+p.mx+xx.mx);
	}
	for(auto x:v)t.change(1,x.first,x.first,1e18);
	return ans;
}
int query2(int l,int r){
	auto p=t.query(1,l,r);int o=p.p2;
	if(o-2<l)return -1e18;
	vector<pair<int,int>>v;int ans=-1e18;
	for(int i=1;i<=B;i++){
		auto xx=t.query(1,l,o-1);
		if(xx.mx<-1e10)break;
		v.emplace_back(xx.p2,xx.mx),t.change(1,xx.p2,xx.p2,-1e18);
	}
	for(auto x:v)for(auto y:v)if(x.first>y.first)if(x.second*2<=p.mx+y.second)ans=max(ans,x.second+y.second+p.mx);
	for(auto x:v)if(x.first<o-1){
		auto xx=t.query(1,x.first+1,o-1);
		ans=max(ans,x.second+p.mx+xx.mx);
	}
	for(auto x:v)t.change(1,x.first,x.first,1e18);
	return ans;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	t.build(1,1,n);
	while(q--){
		cin>>op;
		if(op==2)cin>>l>>r>>x,t.change(1,l,r,x);
		else{
			cin>>l>>r;int ans=max(query1(l,r),query2(l,r));
			if(ans<=-1e10)cout<<"No\n";else cout<<ans<<"\n";
		}
	}
}
```
