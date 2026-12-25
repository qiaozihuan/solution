首先发现一个性质，答案只可能是 $x,y,a_i$ 中的其中一个。

于是我们考虑将所有的 $a_i$ 和叶子当作关键点。

我们发现，由于每一层都只有一个分叉，所以说由关键点所分割出来的直链的个数是 $O(n)$ 级别的。

我们考虑将每一条直链都缩成一个点来处理。

考虑怎么处理某个点在哪一条链。

用一颗主席树维护每层的**直链的底端节点**的编号，初始存储最底层的 $n+1$ 个节点的编号。

然后对于每一层，找出 $a_i$ 所截断的两条链，将其分别赋值成 $a_i,0$，分别表示新的链和删除某条链。

查位置用线段树二分。

这样我们就维护出了每条链的链底，用链底代表整条链。

查询的话用倍增或树剖就行。

复杂度 $O(n \log n)$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
int const maxn=400000;
int const maxk=17;
int n,q,t;
ll a[maxn+1];
ll sum[maxn+1];
ll c[maxn+1];
int fa[maxk+1][maxn+1];
unordered_map<ll,int>gp;
ll cp[maxn+1];
int knt;
int dep[maxn+1];
namespace Tr{
	ll tr[maxn*20+1];
	int su[maxn*20+1];
	int ls[maxn*20+1];
	int rs[maxn*20+1];
	int rt[maxn+1];
	int cnt=1;
	void build(int &p,int l,int r){
		p=++cnt;
		if(l==r){
			tr[p]=c[l];
			su[p]=tr[p]>0;
			return;
		}
		int mid=(l+r)>>1;
		build(ls[p],l,mid);
		build(rs[p],mid+1,r);
		su[p]=su[ls[p]]+su[rs[p]];
	}
	int xx;
	ll cc;
	void change(int &p,int l,int r){
		cnt++;
		tr[cnt]=tr[p];
		ls[cnt]=ls[p];
		rs[cnt]=rs[p];
		su[cnt]=su[p];
		p=cnt;
		if(l==r){
			tr[p]=cc;
			su[p]=tr[p]>0;
			return;
		}
		int mid=(l+r)>>1;
		if(xx<=mid){
			change(ls[p],l,mid);
		}
		else{
			change(rs[p],mid+1,r);
		}
		su[p]=su[ls[p]]+su[rs[p]];
	}
	pair<ll,int>find(int p,int l,int r,int k){
		if(l==r){
			return {tr[p],l};
		}
		int mid=(l+r)>>1;
		if(su[ls[p]]>=k){
			return find(ls[p],l,mid,k);
		}
		else{
			return find(rs[p],mid+1,r,k-su[ls[p]]);
		}
	}
}
using namespace Tr;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>q>>t;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=n+1;i++){
		sum[i]=sum[i-1]+i;
	}
	for(int i=1;i<=n+1;i++){
		c[i]=i+sum[n];
	}
	for(int i=1;i<=n;i++){
		gp[a[i]]=++knt;
		cp[knt]=a[i];
	}
	for(int i=1;i<=n+1;i++){
		gp[c[i]]=++knt;
		cp[knt]=i;
	}
	build(rt[n+1],1,n+1);
	for(int i=n;i>=1;i--){
		int g=a[i]-sum[i-1];
		auto [k1,p1]=find(rt[i+1],1,n+1,g);
		auto [k2,p2]=find(rt[i+1],1,n+1,g+1);
		fa[0][gp[k1]]=gp[a[i]];
		fa[0][gp[k2]]=gp[a[i]];
		rt[i]=rt[i+1];
		xx=p1,cc=a[i];
		change(rt[i],1,n+1);
		xx=p2,cc=0;
		change(rt[i],1,n+1);
	}
	for(int i=1;i<=knt;i++){
		int p=fa[0][i];
		dep[i]=dep[p]+1;
	}
	for(int j=1;j<=maxk;j++){
		for(int i=1;i<=knt;i++){
			fa[j][i]=fa[j-1][fa[j-1][i]];
		}
	}
	ll lstans=0;
	ll const nw=1ll*(n+1)*(n+2)/2;
	while(q--){
		ll x,y;
		cin>>x>>y;
		x=((x-1+t*lstans)%nw)+1;
		y=((y-1+t*lstans)%nw)+1;
		int lx=lower_bound(sum+1,sum+n+1,x)-sum;
		int ly=lower_bound(sum+1,sum+n+1,y)-sum;
		auto [k1,p1]=find(rt[lx],1,n+1,x-sum[lx-1]);
		auto [k2,p2]=find(rt[ly],1,n+1,y-sum[ly-1]);
		if(k1==k2){
			lstans=min(x,y);
			cout<<lstans<<"\n";
			continue;
		}
		int ax=gp[k1],ay=gp[k2];
		if(dep[ax]<dep[ay]){
			swap(ax,ay);
			swap(x,y);
		}
		for(int j=maxk;j>=0;j--){
			if(dep[ax]-(1<<j)<dep[ay]){
				continue;
			}
			ax=fa[j][ax];
		}
		if(ax==ay){
			lstans=y;
			cout<<lstans<<"\n";
			continue;
		}
		for(int j=maxk;j>=0;j--){
			if(fa[j][ax]==fa[j][ay]){
				continue;
			}
			ax=fa[j][ax];
			ay=fa[j][ay];
		}
		lstans=cp[fa[0][ax]];
		cout<<lstans<<"\n";
	}
	
	
	
	return 0;
}
```
:::
