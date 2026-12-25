题意：给出 $n,a_{1...n}$，每次操作选择 $a$ 中的最大值 $a_x$（如果有多个则选择位置最小的），然后令 $a_{x-1},a_x,a_{x+1}$ 都减去一。多次询问，每次单点修改，求出最少需要多少次操作满足 $\forall i\in [1,n],a_i\le 0$。

$1\le n\le 10^5,\space 1\le a_i\le 10^9$

---

观察性质，首先对于一个数 $a_i$，如果比 $a_{i-1},a_{i+1}$ 都要大，那么我们一定会操作 $a_i$。

考虑操作 $a_i$ 多少次，容易发现如果某一次选择了 $a_i$ 操作，那么整个操作过程中一定不会操作 $a_{i-1},a_{i+1}$，可以感性证明。

因此，我们可以给操作过的 $a_i$ 填上 $1$，给没有操作过的 $a_i$ 填上 $0$，我们得到了一个 $01$ 序列。

观察这个 $01$ 序列，合法的条件是：

+ 任意两个 $1$ 不相邻。

+ 连续若干个 $0$ 的长度不超过 $2$。

+ 对于每个 $0$，存在一个相邻的 $1$ 满足在 $a$ 中 $1$ 对应的值比 $0$ 对应的值大。

我们还可以猜一个结论：一个确定的 $a$ 序列对应唯一一个合法的 $01$ 序列！而且，通过手玩我们无法推翻这个结论。

所以我们不难产生一种新的思路：尝试填写这个 $01$ 序列，并保证合法，最后 $01$ 序列中所以 $1$ 在 $a$ 中对应的值的总和就是答案。我们不需要在意这个总和是大是小，因为只有唯一的一种填写方案。

考虑 dp，设 $f[i,0/1/2]$ 表示填写了 $01$ 序列中前 $i$ 个位置的对应数值总和最大值，并分三种情况：

+ 第 $i$ 个位置为 $1$。

+ 第 $i$ 个位置为 $0$，第 $i-1$ 个位置是 $1$，并且 $a_{i-1}>a_i$。

+ 第 $i$ 个位置为 $0$，但是第 $i-1$ 个位置不满足第二种情况的条件。

第三种情况需要下一个位置填 $1$，并且数值大于 $a_i$。

其实就是个简单的动态 dp，容易用线段树 + 矩阵乘法优化。

时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned ll
#define pir pair<ll,ll>
#define pil pair<line,ll>
#define fi first
#define se second
#define mkp make_pair
#define max(a,b) ((a)>(b)? (a):(b))
#define min(a,b) ((a)<(b)? (a):(b))
#define pb push_back
#define ls(p) a[p].lc
#define rs(p) a[p].rc
#define ad(a,b) ((a)+(b)>=mod? (a)+(b)-mod:(a)+(b))
using namespace std;
const ll maxn=1e5+10, inf=1e17;
ll n,a[maxn],m,x,y;
struct mat{
	ll dat[3][3];
	const mat operator* (const mat t) const{
		mat res; memset(res.dat,0xcf,sizeof res.dat);
		for(ll i=0;i<3;i++)
			for(ll k=0;k<3;k++)
				for(ll j=0;j<3;j++)
					res.dat[i][j]=max(dat[i][k]+t.dat[k][j],res.dat[i][j]);
		return res;
	}
};
mat I(ll i){
	if(a[i-1]<a[i]){
		return (mat){{
		{-inf,-inf,0},
		{a[i],-inf,0},
		{a[i],-inf,-inf}
		}};
	} else{
		return {{
		{-inf,0,-inf},
		{a[i],-inf,0},
		{-inf,-inf,-inf}
		}};
	}
}
struct SGT{
	mat a[maxn<<2];
	void modify(ll p,ll l,ll r,ll x){
		if(l==r){
			a[p]=I(x); return;
		} ll mid=l+r>>1;
		if(x<=mid) modify(p<<1,l,mid,x);
		else modify(p<<1|1,mid+1,r,x);
		a[p]=a[p<<1]*a[p<<1|1];
	}
}T;
int main()
{
	scanf("%lld",&n);
	for(ll i=1;i<=n;i++){
		scanf("%lld",a+i);
	}
	for(ll i=2;i<=n;i++) T.modify(1,2,n,i);
	scanf("%lld",&m);
	while(m--){
		scanf("%lld%lld",&x,&y);
		a[x]=y;
		if(x>1) T.modify(1,2,n,x);
		if(x<n) T.modify(1,2,n,x+1);
		ll res=0;
		res=max(res,T.a[1].dat[0][0]+a[1]);
		res=max(res,T.a[1].dat[0][1]+a[1]);
		res=max(res,T.a[1].dat[2][0]);
		res=max(res,T.a[1].dat[2][1]);
		printf("%lld\n",res);
	}
	return 0;
}
```
