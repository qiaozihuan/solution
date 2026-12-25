首先，若一个区间的贡献大于等于 $4$，则一定可以被拆成两个贡献大于等于 $2$ 的区间，且一定不劣。所以我们可以处理出两个数组，代表对于每个 $R$，贡献分别为二或三的最大的 $L$，然后 dp 即可。

在预处理的过程中，我们可以使用双指针去处理 $l_i$ 和 $r_i$，里面套一个 set，用来存储当前区间的值。若当前右端点小于 $l_i$，则直接清空，否则把小于 $l_i$ 的元素直接删除，把小于 $r_i$ 但不在 set 内的元素加入。对于每个元素，我们判断是否有小于它的数，和是否有小于小于它的数。当加入一个元素时，其所影响的数是 $\Theta(1)$ 级别的，可直接处理。预处理时间复杂度 $\Theta(n \log n)$

在 dp 的过程中，我们会发现模意义下无法比较大小，但是不模数字会很大。发现质因数只会有 $2$ 和 $3$，可存储这两个数的指数即可。

时间复杂度 $\Theta(n \log n)$。


```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/rope>
#define rep(i,l,r) for(int i=(l),i##end=(r);i<=i##end;++i)
#define per(i,r,l) for(int i=(r),i##end=(l);i>=i##end;--i)
// #define int long long
#define double long double
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define rbtree(way) tree<way,null_type,less<way>,rb_tree_tag,tree_order_statistics_node_update>
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
const int maxn=1e6+10,maxm=1e6+10,mod=998244353,inf=1e9;
inline int ksm(int x,int k,int mod=mod){
	int ans=1;
	for(;k;k>>=1,x=1ll*x*x%mod) if(k&1) ans=1ll*ans*x%mod;
	return ans;
}

int n,m,lq=1,rq,a[maxn],p2[maxn],p3[maxn];
pii rp[maxn],f[maxn];
set<int> t;
pii pmax(pii a,pii b){return a.fi+1.58496250072*a.se<b.fi+1.58496250072*b.se?b:a;}
pii add2(pii &a){return {a.fi+1,a.se};}
pii add3(pii &a){return {a.fi,a.se+1};}

signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	rep(i,1,n) cin>>a[i],p2[i]=p3[i]=-1;
	rep(i,1,m) cin>>rp[i].fi>>rp[i].se;
	sort(rp+1,rp+n+1,[&](pii a,pii b){return a<b;});
	rep(i,1,n) if(rp[i].se>rq){
		if(rq<rp[i].fi) t.clear(),lq=rp[i].fi,rq=lq-1;
		else for(;lq<rp[i].fi;t.erase(a[lq]),++lq);
		for(;rq<rp[i].se;){
			++rq,t.insert(a[rq]);
			auto it=t.find(a[rq]);
			if(it!=t.begin()){
				p2[a[rq]]=max(*prev(it)-1,p2[a[rq]]);
				if(prev(it)!=t.begin()) p3[a[rq]]=max(*prev(prev(it))-1,p3[a[rq]]);
			}
			if(next(it)!=t.end()){
				p2[*next(it)]=max(a[rq]-1,p2[*next(it)]);
				if(it!=t.begin()) p3[*next(it)]=max(*prev(it)-1,p3[*next(it)]);
				if(next(next(it))!=t.end()) p3[*next(next(it))]=max(a[rq]-1,p3[*next(next(it))]);
			}
		}
	}
	rep(i,1,n) f[i]=pmax(f[i-1],pmax(~p2[i]?add2(f[p2[i]]):f[0],~p3[i]?add3(f[p3[i]]):f[0]));
	cout<<1ll*ksm(2,f[n].fi)*ksm(3,f[n].se)%mod;
	return 0;
}
```
