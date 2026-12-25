首先离散化。操作顺序是没用的，有用的只有每一个段被哪些区间修改。所以只需要选一个修改操作的集合。

这个依然不好处理。这种区间修改操作选集合的一种套路是去掉区间包含的情况，然后按照右端点排序扫描线。

显然在两种情况下从集合中去掉一次修改一定不劣：第一种情况是**这次修改的范围被另外一个修改完全包含**（这样就可以扫描线了），第二种情况是这次修改范围中每一段的贡献都是 $-y$。

那么现在我们在右边拼上一个区间 $(l,r)$ 有三种情况。它和上一个区间 $(l',r')$ 无交的情况用线段树维护一下是简单的。剩下两种情况是它和上一个区间的颜色相同或者不同。

先处理相同的情况，此时相当于答案加上 $x(r-r')$。注意必须限制 $l'\le l$，否则新的区间可能把 $[l,l')$ 中的 $x$ 变成 $-y$。那么把答案增量拆成 $xr$ 和 $-xr'$，然后每种颜色开线段树。在 $[l',r']$ 上区间修改，单点查询 $l$ 即可。

再处理颜色不同的情况。此时我们没必要比较颜色是否真的不同，因为（如果误判）得到的结果一定比最优解更劣。这里就相当于把 $(r',r]$ 变成 $x$，再把 $[l,r']$ 从 $x$ 变成 $-y$。类似地拆一下贡献，线段树单点修改区间查询即可。

注意这里如果存在（我们认为）从 $x$ 变成 $-y$ 的位置本来并不是 $x$，那么这必定推出 $[l',r']$ 被 $-y$ 完全覆盖，或者 $l<l'$。此时这些方案都不可能成为最优解，因此多减一点也无所谓了。

总复杂度 $O(m\log m)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define lson (u<<1)
#define rson (u<<1|1)
const ll N=400007;
ll n,m,A,B,x[N],ans;
struct node{
	ll c,l,r;
}a[N];
namespace SGT{
	ll val1[N<<2],val2[N<<2];
	void build(){
		memset(val1,-0x3f,sizeof(val1));
		memset(val2,-0x3f,sizeof(val2));
	}
	void modify(int u,int l,int r,int x,ll v1,ll v2){
		val1[u]=max(val1[u],v1);val2[u]=max(val2[u],v2);
		if (l==r){
			return;
		}
		int mid=l+r>>1;
		x<=mid?
			modify(lson,l,mid,x,v1,v2):
			modify(rson,mid+1,r,x,v1,v2);
	}
	ll query1(int u,int l,int r,int L,int R){
		if (L<=l&&r<=R){
			return val1[u];
		}
		int mid=l+r>>1;
		return R<=mid?
			query1(lson,l,mid,L,R):
		L>mid?
			query1(rson,mid+1,r,L,R):
			max(query1(lson,l,mid,L,R),query1(rson,mid+1,r,L,R));
	}
	ll query2(int u,int l,int r,int L,int R){
		if (L<=l&&r<=R){
			return val2[u];
		}
		int mid=l+r>>1;
		return R<=mid?
			query2(lson,l,mid,L,R):
		L>mid?
			query2(rson,mid+1,r,L,R):
			max(query2(lson,l,mid,L,R),query2(rson,mid+1,r,L,R));
	}
}
struct seg{
	ll val[N<<2];
	seg(){memset(val,-0x3f,sizeof(val));}
	void modify(int u,int l,int r,int L,int R,ll v){
		if (L<=l&&r<=R){
			val[u]=max(val[u],v);
			return;
		}
		int mid=l+r>>1;
		L<=mid?modify(lson,l,mid,L,R,v):void();
		R>mid?modify(rson,mid+1,r,L,R,v):void();
	}
	ll query(int u,int l,int r,int x){
		if (l==r){
			return val[u];
		}
		int mid=l+r>>1;
		return max(val[u],
			x<=mid?
				query(lson,l,mid,x):
				query(rson,mid+1,r,x)
		);
	}
}T[3];
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	SGT::build();
	cin>>n>>n>>A>>B;m=n+n;
	for (int i=1;i<=n;++i){
		cin>>a[i].c>>a[i].l>>a[i].r;
		x[i]=--a[i].l;x[i+n]=a[i].r;
	}
	sort(x+1,x+1+m);
	m=unique(x+1,x+1+m)-x-1;
	for (int i=1;i<=n;++i){
		a[i].l=lower_bound(x+1,x+1+m,a[i].l)-x;
		a[i].r=lower_bound(x+1,x+1+m,a[i].r)-x;
	}
	sort(a+1,a+1+n,[&](const node& x,const node& y){
		return make_pair(x.r,x.l)<make_pair(y.r,y.l);
	});
	for (int i=1;i<=n;++i){
		ll c=a[i].c-1,l=a[i].l,r=a[i].r,s=(l==1?0:max(0ll,SGT::query1(1,1,m,1,l-1)))+(x[r]-x[l])*A;
		s=max(s,SGT::query2(1,1,m,l,r)+x[l]*(A+B)+x[r]*A);
		s=max(s,T[c].query(1,1,m,l)+x[r]*A);
		ans=max(ans,s);
		SGT::modify(1,1,m,r,s,s-x[r]*(2*A+B));
		T[c].modify(1,1,m,l,r,s-x[r]*A);
	}
	cout<<ans<<endl;
	return 0;
}
```
