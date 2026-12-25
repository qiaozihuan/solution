辣鸡贪心做法。
## Solution：
前一半的处理与一般做法相同，考虑最后会走出的路径，应当是从 $m$ 走向 $m$ 到 $t$ 链上的某个子树，再直接走向 $t$。用 DP 求出 $f_p$ 表示进入 $p$ 的子树时子树内所需代价。

考虑确定进入哪一棵子树，进入 $v$ 子树的答案为 $f_v+s_{[fa_v,t)}$，其中 $s{[fa_v,t)}$ 表示 $[fa_v,t)$ 链上的点不在链上的儿子数量，因为从 $v$ 出来前要将剩余可走到的子树全部堵住。

贪心地将答案尽可能大的子树堵住，一次移动之前只能进行一次操作，相当于 $m\to t$ 的链上与 $m$ 距离 $<d$ 的点只能进行 $d$ 次堵住某个儿子的操作。

为满足这一条件，可考虑维护 $g$ 数组表示剩余操作次数的后缀和，初始状态下 $m\to t$ 的值为 $1\to dep_m-dep_t+1$ 的等差数列，一次操作等价于后缀 $-1$，任何时刻都需要满足 $g$ 均 $\ge0$，可以用线段树维护。

有了 $g$ 限制选取合法，接下来考虑如何找答案最大的子树。考虑动态维护 $f_v+s_{[fa_v,t)}$，每次删去一个子树，都会令深度不小于它的子树 $-1$，也可以用线段树维护。

综上，用两颗线段树即可维护贪心，复杂度为 $O(n\log n)$。

## Code：
```cpp
#include<bits/stdc++.h>
#define inl inline
#define pb push_back
using namespace std;
const int N=1e6+5;
struct A {int d,v; }a[N];
int n,T,S,tc,sc,ac,an=INT_MAX,at,f[N],tf[N],g[N],fa[N],so[N],s[N]; vector<int> e[N];
inl int Read()
{
	int s=0; char c; while(!isdigit(c=getchar()));
	for(;isdigit(c);c=getchar()) s=s*10+c-'0'; return s;
}
inl bool DP(int p)
{
	int fi=0,se=0; for(int v:e[p]) v!=fa[p]&&(fa[v]=p,DP(v))&&(so[p]=v);
	tc=0; for(int v:e[p]) v!=fa[p]&&(f[v]>fi?(se=fi,fi=f[v]):f[v]>se&&(se=f[v]));
	f[p]=se+e[p].size()-1; return (so[p]||p==S)&&p!=T?(s[++sc]=p,true):false;
}
#define L (p<<1)
#define R (L|1)
namespace T1
{
	struct TR {int mi,ad; }tr[N*4];
	inl void PU(int p) {tr[p].mi=min(tr[L].mi,tr[R].mi); }
	inl void PO(int p,int v) {tr[p].mi+=v; tr[p].ad+=v; }
	inl void PD(int p) {if(int &t=tr[p].ad) PO(L,t), PO(R,t), t=0; }
	inl void BD(int p,int l,int r)
	{
		if(l==r) return tr[p].mi=l, void();
		int md=(l+r)>>1; BD(L,l,md); BD(R,md+1,r); PU(p);
	}
	inl int MD(int p,int l,int r,int la)
	{
		if(r<la) return 0; if(l>=la) return tr[p].mi?(PO(p,-1),0):1; int md=(l+r)>>1;
		PD(p); int t=MD(R,md+1,r,la)||MD(L,l,md,la); PU(p); return t;
	}
}
namespace T2
{
	struct TR {int ma,mp,dl,dr,ad; }tr[N*4];
	inl void PU(int p)
	{
		tr[p]=tr[L].ma>tr[R].ma?tr[L]:tr[R];
		tr[p].dl=tr[L].dl; tr[p].dr=tr[R].dr; tr[p].ad=0;
	}
	inl void PO(int p,int v) {tr[p].ma+=v; tr[p].ad+=v; }
	inl void PD(int p) {if(int &t=tr[p].ad) PO(L,t), PO(R,t), t=0; }
	inl void BD(int p,int l,int r)
	{
		if(l==r) return tr[p]={a[l].v,l,a[l].d,a[l].d,0}, void();
		int md=(l+r)>>1; BD(L,l,md); BD(R,md+1,r); PU(p);
	}
	inl void MD(int p,int l,int r,int d)
	{
		if(tr[p].dr>d) return; if(tr[p].dl<=d) return PO(p,-1);
		int md=(l+r)>>1; PD(p); MD(L,l,md,d); MD(R,md+1,r,d); PU(p);
	}
	inl void CG(int p,int l,int r,int po)
	{
		if(l==r) return tr[p]={-1,0,a[l].d,a[l].d}, void(); int md=(l+r)>>1;
		PD(p); po<=md?CG(L,l,md,po):CG(R,md+1,r,po); PU(p);
	}
	inl int QR(int p,int l,int r,int po)
	{
		if(l==r) return tr[p].ma; int md=(l+r)>>1; PD(p);
		return po<=md?QR(L,l,md,po):QR(R,md+1,r,po);
	}
}
#undef L
#undef R
int main()
{
	n=Read(); T=Read(); S=Read();
	for(int x,y,i=1;i<n;++i) e[x=Read()].pb(y=Read()), e[y].pb(x);
	DP(T); for(int i=sc;i>=1;--i)
	{
 		int t=s[i]; g[i]=g[i+1]+e[t].size()-(bool)fa[t]-(bool)so[t];
		for(int v:e[t]) v!=fa[t]&&v!=so[t]&&(a[++ac]={i,f[v]+g[i]},0);
	}
	if(!ac) return puts("0"), 0; T1::BD(1,1,sc); T2::BD(1,1,ac);
	for(int i=1;i<=ac;++i)
	{
		int u=T2::tr[1].mp; an=min(an,at+max(T2::QR(1,1,ac,u),0));
		if(!u||T1::MD(1,1,sc,a[u].d)) break;
		++at; T2::MD(1,1,ac,a[u].d); T2::CG(1,1,ac,u);
	}
	printf("%d\n",min(an,at+max(T2::tr[1].ma,0))); return 0;
}
```
