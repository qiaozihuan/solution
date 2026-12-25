把树状数组 lowbit 变化倒过来，就是查后缀和。因此询问即 $a_{l-1}=a_r$ 的概率。

看起来可以显然地维护 $a_i=1$ 的概率，修改即区间每个数都有 $\frac1{r-l+1}$ 概率发生变化。**但这是错的，每次修改有且仅有一个位置改变，改变的概率并不是分别对于每个位置而言，它是不可拆分的。**

于是只能对一次 $a_x=a_y$ 的询问，考虑修改 $[l,r]$ 的贡献。

+ $x,y$ 都在 $[l,r]$：此时有 $\frac{r-l-1}{r-l+1}$ 概率不改变 $[a_x=a_y]$。
+ $x,y$ 仅有一个在 $[l,r]$：此时有 $\frac{r-l}{r-l+1}$ 概率改变 $[a_x=a_y]$。
+ $x,y$ 都不在 $[l,r]$：操作不会改变 $[a_x=a_y]$。

设 $P$ 为原来 $a_x=a_y$ 概率，$Q$ 为 $[l,r]$ 操作让 $a_x,a_y$ 不变的概率，那么 $P'=PQ+(1-P)(1-Q)$。

这个信息满足交换律结合律，直接线段树套线段树矩形修改单点查维护。操作即对矩形 $[l,r][l,r]$ 修改 $\frac{r-l-1}{r-l+1}$，对矩形 $[l,r](r,n]$ 和 $[1,l)[l,r]$ 修改 $\frac{r-l}{r-l+1}$。

特判 $l=1$ 时，原问题相当于 $a_1+\cdots a_r=a_r+\cdots+a_n$ 概率。考虑修改 $[l,r]$ 对于询问 $[1,p]$ 的贡献。

+ $p\in[l,r]$，此时仅在 $a_p$ 被修改时答案不变，概率 $\frac1{r-l+1}$。
+ 否则答案必须改变。

这部分另开一棵线段树维护即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

using ll = long long;

const int N = 2e5 + 5;
const ll mod = 998244353;

ll fpw(ll x,ll p,ll s = 1){
	for(;p;p >>= 1,(x *= x) %= mod)
		if(p & 1) (s *= x) %= mod;
	return s; 
}

void mrg(int &x,int y){ x = (1ll * x * y + 1ll * (1 - x) * (1 - y)) % mod; }

int n,m,cnt,RT,rt[N * 4];
struct{ int lc,rc,v; } T[N * 400];

#define mid ((L + R) / 2)

void upd0(int l,int r,int x,int &i,int L = 1,int R = n){
	if(l > r) return;
	if(!i) T[i = ++cnt].v = 1;
	if(l <= L && R <= r) return mrg(T[i].v,x);
	if(l <= mid) upd0(l,r,x,T[i].lc,L,mid);
	if(r > mid) upd0(l,r,x,T[i].rc,mid + 1,R);
}

void qry0(int p,int &s,int i,int L = 1,int R = n){
	if(!i) return;
	mrg(s,T[i].v);
	if(L < R) p <= mid ? qry0(p,s,T[i].lc,L,mid) : qry0(p,s,T[i].rc,mid + 1,R);
}

void upd1(int l,int r,int l0,int r0,int x,int i = 1,int L = 1,int R = n){
	if(l > r) return;
	if(l <= L && R <= r) return upd0(l0,r0,x,rt[i]);
	if(l <= mid) upd1(l,r,l0,r0,x,i * 2,L,mid);
	if(r > mid) upd1(l,r,l0,r0,x,i * 2 + 1,mid + 1,R);
}

void qry1(int p,int p0,int &s,int i = 1,int L = 1,int R = n){
	qry0(p0,s,rt[i]);
	if(L < R) p <= mid ? qry1(p,p0,s,i * 2,L,mid) : qry1(p,p0,s,i * 2 + 1,mid + 1,R);
}

int main(){
	scanf("%d%d",&n,&m);
	for(int o,l,r;m--;){
		scanf("%d%d%d",&o,&l,&r);
		if(o == 1){
			ll x = r - l + 1,y = fpw(x,mod - 2);
			upd1(l,r,l,r,(x - 2) * y % mod);
			upd1(l,r,r + 1,n,(x - 1) * y % mod);
			upd1(1,l - 1,l,r,(x - 1) * y % mod);
			upd0(l,r,y,RT);
			upd0(1,l - 1,0,RT);
			upd0(r + 1,n,0,RT);
		} else o = 1,l == 1 ? qry0(r,o,RT) : qry1(l - 1,r,o),printf("%d\n",(o + mod) % mod);
	}
	return 0;
}
```
