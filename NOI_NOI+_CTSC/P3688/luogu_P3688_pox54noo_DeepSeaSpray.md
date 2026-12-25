# P3688 [ZJOI2017] 树状数组

首先题目中说方向反了，实际上就是前缀和求成了后缀和。

设 $F$ 为前缀，$G$ 为后缀，$S$ 为区间和，程序通过样例当且仅当。

> $\mod 2$ 意义下的加减法可以统一成异或。

$$
F(r) \oplus F(l-1) = G(r) \oplus G(l-1)
$$

转化为区间和，即：

$$
S(l,r) = S(l-1,r-1)
$$

消去公共部分，即：

$$
A(l-1) = A(r)
$$

由此对于每一个询问实际上在询问 $A(l-1)=A(r)$ 的概率。

对于修改操作，变成了区间修改，带上概率。

有点眉目了，先看看概率的部分。

对于每一次修改，对于一个询问，如果该询问原来的正确概率为 $P$，当前修改有 $Q$ 的概率不会影响该询问涉及的位置。

那么修改操作后，询问的正确概率为 $PQ + (1-P)(1-Q)$。

现在我们了解了一个修改操作对于询问的影响。直接暴力不可取，所以我们需要找到一种方法可以快速维护出修改以及快速查询出询问。

我们注意到每一个询问包含两个位置 $(l,r)$，可以考虑使用二维线段树表示每一个询问的答案，这样我们查询就是单点查询。

考虑修改。

对于一个修改 $(l,r)$，其会对二维线段树线段树上区间造成如下影响 $(X,Y)$表示线段树上的点（即询问）。

为了方便，不妨约定 $X < Y$，$Q$ 与上文含义相同。

同时，记 $t = \dfrac{1}{r-l+1}$。

- $X \in [1,l) , Y \in [l,r]$ 时 $Q = 1 - t$。
- $X \in [l,r] , Y \in [l,r]$ 时 $Q = 1 - 2t$。
- $X \in [l,r] , Y \in (r,n]$ 时 $Q = 1 - t$。

当然我们注意到询问中的 $l$ 可能为 $0$（回顾上文）。此时其实查询的是 $F(r) = G(r)$ 的概率。

- $X = 0 , Y \in [1,l)$ 时 $Q = 0$。
- $X = 0 , Y \in [l,r]$ 时 $Q = t$。
- $X = 0 , Y \in (r,n]$ 时 $Q = 0$。

值得注意的是即使 $Q = 0$ 也需要向下修改。

实现上，标记直接用上文的方法合并就可以了，有点卡时空，所以用标记永久化，第二维线段树需要动态开点，不要开太多 `long long`，记得取模即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int maxn=1e5;
const int maxm=maxn*400;
const int mod=998244353;
int n,Q;
int ls[maxm+5],rs[maxm+5],V[maxm+5];
int rt[(maxn<<2)+5],tt;
inline ll Fpow(ll x,ll y){
	ll res=1;
	for(x%=mod;y;y>>=1,x=x*x%mod)
		if(y&1) res=res*x%mod;
	return res;
}
inline ll Getval(ll x,ll y){
	return (x*y+(1-x)*(1-y))%mod;
}
void ModifyY(int &x,int L,int R,int l,int r,ll v){
	if(!x) x=++tt,V[x]=1;
	if(l<=L&&R<=r) V[x]=Getval(V[x],v);
	else{
		int mid=(R-L)/2+L;
		if(l<=mid) ModifyY(ls[x],L,mid,l,r,v);
		if(mid<r) ModifyY(rs[x],mid+1,R,l,r,v);
	}
}
void ModifyX(int x,int L,int R,int lx,int rx,int ly,int ry,ll v){
	if(lx<=L&&R<=rx) ModifyY(rt[x],1,n,ly,ry,v);
	else{
		int mid=(R-L)/2+L;
		if(lx<=mid) ModifyX(x<<1,L,mid,lx,rx,ly,ry,v);
		if(mid<rx) ModifyX(x<<1|1,mid+1,R,lx,rx,ly,ry,v); 
	}
}
int QueryY(int x,int L,int R,int p){
	if(!x) return 1;
	int t=V[x];
	if(L==R) return t;
	else{
		int mid=(R-L)/2+L;
		if(p<=mid)
			return Getval(t,QueryY(ls[x],L,mid,p));
		else return Getval(t,QueryY(rs[x],mid+1,R,p));
	}
}
int QueryX(int x,int L,int R,int px,int py){
	int t=QueryY(rt[x],1,n,py);
	if(L==R) return t;
	else{
		int mid=(R-L)/2+L;
		if(px<=mid)
			return Getval(t,QueryX(x<<1,L,mid,px,py));
		else return Getval(t,QueryX(x<<1|1,mid+1,R,px,py));
	}
}
signed main(){
	int op,l,r;
	ll t;
	scanf("%d%d",&n,&Q);
	while(Q--){
		scanf("%d%d%d",&op,&l,&r);
		if(op==1){
			t=Fpow(r-l+1,mod-2);
			if(1<=l-1){
				ModifyX(1,0,n,1,l-1,l,r,(1-t)%mod);
				ModifyX(1,0,n,0,0,1,l-1,0);
			}
			if(r+1<=n){
				ModifyX(1,0,n,l,r,r+1,n,(1-t)%mod);
				ModifyX(1,0,n,0,0,r+1,n,0);
			}	
			ModifyX(1,0,n,l,r,l,r,(1-2*t)%mod);
			ModifyX(1,0,n,0,0,l,r,t);
		}
		else{
			t=QueryX(1,0,n,l-1,r);
			printf("%lld\n",(t+mod)%mod);
		}
	}
	return 0;
}
```
