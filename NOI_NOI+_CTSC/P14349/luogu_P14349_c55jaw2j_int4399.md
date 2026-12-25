做的第一道单调性分治题。

首先在确定选择的蛋糕后，按 $c$ 递增排序显然不劣，调整法可以证明，那么我们先按 $c$ 把所有蛋糕排序。

我们考虑枚举两个端点，然后在中间选出 $v$ 最大的 $m-2$ 个蛋糕。但我们发现必须选左右端点的限制是没用的，假设我们在中间选了 $m$ 个数而没有选左右端点，那它一定更劣，不用管。

我们设 $f_i$ 表示左端点为 $i$ 的答案，那么有 $f_i=\max\limits_{j\ge i+m-1} val(i,j)-2(c_j-c_i)$。其中 $val(i,j)$ 表示在区间 $[i,j]$ 选出前 $m$ 大的和。 

$f$ 是具有决策单调性的，记 $w(l,r)$ 表示区间 $[l,r]$ 的权值，那么有 $w(l,r)+w(l-1,r+1)\le w(l-1,r)+w(l,r+1)$，看看怎么证明。

- 当 $w(l-1,r+1)$ 没有取到 $v_{l-1},v_{r+1}$ 时，两边显然取等。

- 当取到一个的时候，显然右边一个等于 $w(l-1,r+1)$，一个等于 $w(l,r)$，又取等了。

- 当取到两个的时候，左边右边剪掉这两个的贡献相当于 $2w(l,r)-cho(l,r,2)$ 和 $2w(l,r)-2cho(l,r,1)$，其中 $cho(l,r,k)$ 表示在 $[l,r]$ 里前 $m$ 大的前 $k$ 小的和。显然左边减的不少于右边减的，所以这个四边形不等式成立。

总复杂度是 $O(n\log^2 n)$。

```
#include<bits/stdc++.h>
#define mid (l+r>>1)
#define ll long long
using namespace std;
const int N=2e5+5,B=20;
int n,m,b[N],cnt,hsh[N],rt[N],num[N*B],ls[N*B],rs[N*B],tot;
ll sum[N*B],f[N];
struct cake{int v,c;}a[N];
void build(int &u,int l,int r){u=++tot;if(l==r) return;build(ls[u],l,mid),build(rs[u],mid+1,r);}
void insert(int oldu,int &u,int l,int r,int v){
	num[u=++tot]=num[oldu]+1,sum[u]=sum[oldu]+b[v];if(l==r) return;
	if(v<=mid) insert(ls[oldu],ls[u],l,mid,v),rs[u]=rs[oldu];
	else insert(rs[oldu],rs[u],mid+1,r,v),ls[u]=ls[oldu];
}ll query(int oldu,int u,int l,int r,int k){
	if(l==r) return 1ll*b[l]*k;
	if(num[rs[u]]-num[rs[oldu]]>=k) return query(rs[oldu],rs[u],mid+1,r,k);
	ll res=sum[rs[u]]-sum[rs[oldu]];k-=num[rs[u]]-num[rs[oldu]];
	return query(ls[oldu],ls[u],l,mid,k)+res;
}void solve(int l,int r,int pl,int pr){
	ll MID=0,mx=-1e18;
	for(int i=pl;i<=pr;i++)if(i-mid+1>=m){
		ll val=query(rt[mid-1],rt[i],1,cnt,m)-2*(a[i].c-a[mid].c);
		if(val>mx) mx=val,MID=i;
	}f[mid]=mx;
	if(l!=r) solve(l,mid,pl,MID),solve(mid+1,r,MID,pr);
}int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i].v>>a[i].c,b[i]=a[i].v;
	sort(a+1,a+1+n,[](cake x,cake y){return x.c<y.c;});
	sort(b+1,b+1+n),cnt=unique(b+1,b+1+n)-b-1;
	build(rt[0],1,cnt);
	for(int i=1;i<=n;i++) hsh[i]=lower_bound(b+1,b+1+cnt,a[i].v)-b,insert(rt[i-1],rt[i],1,cnt,hsh[i]);
	solve(1,n+1-m,m,n);
	for(int i=1;i<=n+1-m;i++) f[1]=max(f[1],f[i]);
	return cout<<f[1],0;
}
```
