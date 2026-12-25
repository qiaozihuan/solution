模拟赛依旧暴砍 $0$ 分。

---

定义 $pre_i=\sum\limits_{j=1}^{i}b_j$ 一次查询 $[l,r]$ 相当于是查询 $pre_r-pre_{l-1}$，我们把 $l-1$ 和 $r$ 连边。那么多次查询能解出所有 $b$ 当且仅当 $[0,n]$ 连通。那么代价最小值就是在边集中找出一个最小生成树。

定义 $lst_i=\gcd\limits_{j=1}^{i}b_j$，$suf_i=\gcd\limits_{j=i+1}^{n}b_j$。考虑 $\gcd$ 的性质，当数变多时，$\gcd$ 单调不升，所以 $i$ 连向的点一定是 $0$ 或 $n$，而 $n$ 一定连向 $0$，且 $lst$ 单调不升，$suf$ 单调不降。所以一定是一段前缀连向 $n$，剩下的后缀连向 $0$。设那个分界点为 $p$，则答案为 $\sum\limits_{i=0}^{p-1}suf_i+\sum\limits_{i=p}^{n}lst_i-\gcd([1,n])$ 因为 $suf$ 和 $lst$ 都计算了 $1$ 到 $n$ 的 $\gcd$, 所以需要减去一个），这可以在线段树上二分求解，具体看代码。复杂度：$O(q\log^2 n)$。

```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+7;
int n,q,a[N];
struct seg{
#define mid ((l+r)>>1)
#define ls (rt<<1)
#define rs (rt<<1|1)
#define lson ls,l,mid
#define rson rs,mid+1,r
	int tr[N<<2];
	inline void build(int rt,int l,int r){
		if(l==r){tr[rt]=a[l];return ;}
		build(lson);build(rson);
		tr[rt]=__gcd(tr[ls],tr[rs]);
	}
	inline void add(int rt,int l,int r,int p,int x){
		if(l==r){tr[rt]=x;return ;}
		if(p<=mid)add(lson,p,x);
		else add(rson,p,x);
		tr[rt]=__gcd(tr[ls],tr[rs]);
	}
	inline int ask(int rt,int l,int r,int x,int y){
		if(l==r)return l;
		int L=__gcd(x,tr[ls]),R=__gcd(tr[rs],y);
		if(L<=R)return ask(lson,x,R);
		else return ask(rson,L,y);
	}
	inline ll ask1(int rt,int l,int r,int p,int val){
		if(l==r)return __gcd(tr[rt],val);
		int x=__gcd(tr[rs],val),y=__gcd(tr[ls],x);
		return (p<=mid?ask1(lson,p,x):(x==y?1ll*(mid-l+1)*x:ask1(lson,p,x))+ask1(rson,p,val));
	}
	inline ll ask2(int rt,int l,int r,int p,int val){
		if(l==r)return __gcd(tr[rt],val);
		int x=__gcd(tr[ls],val),y=__gcd(tr[rs],x);
		return (p>mid?ask2(rson,p,x):(x==y?1ll*(r-mid)*x:ask2(rson,p,x))+ask2(lson,p,val));
	}
} T;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	T.build(1,1,n);
	int p=T.ask(1,1,n,0,0),x;
	cout<<T.ask1(1,1,n,p,0)+T.ask2(1,1,n,p,0)-T.tr[1]<<'\n';
	while(q--){
		cin>>p>>x;T.add(1,1,n,p,x);
		p=T.ask(1,1,n,0,0);
		cout<<T.ask1(1,1,n,p,0)+T.ask2(1,1,n,p,0)-T.tr[1]<<'\n';
	}
	return 0;
}
```
