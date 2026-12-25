平衡树做法
## Solution：
考虑猫的移动轨迹，是类似点分治的路径，只不过把当前块内最高的点视为重心。每次移动即从当前重心选定一个子树，移动到子树内最高的点。

考虑直接在点分树上 DP，唯一要解决的就是点分树的形态，即查询一个联通块内的最高点。容易发现，当从重心把联通块划分为更小的联通块时，可以按点的 dfs 序直接分裂成小区间，父亲方向的点则是将左右两端的区间合并，因此可使用平衡树按 dfs 序维护所有联通块。

## Code：
```cpp
#include<bits/stdc++.h>
#define inl inline
using namespace std;
typedef long long ll;
const int N=2e5+5;
struct TR {int lc,rc,ke,mp; }tr[N]; vector<int> e[N];
int n,a[N],dp[N],sz[N],st[N],ed[N],df[N],fa[N],so[N],tp[N]; bool vs[N];
inl int Read()
{
	int s=0; char c; while(!isdigit(c=getchar()));
	for(;isdigit(c);c=getchar()) s=s*10+c-'0'; return s;
}
inl void DFS1(int p,int f)
{
	sz[p]=1; dp[p]=dp[fa[p]=f]+1; df[st[p]=++n]=p;
	for(int v:e[p]) v!=f&&(DFS1(v,p),sz[p]+=sz[v],sz[v]>sz[so[p]]&&(so[p]=v));
	ed[p]=n;
}
inl void DFS2(int p,int t)
{
	tp[p]=t; for(int v:e[p]) v!=fa[p]&&(DFS2(v,v==so[p]?t:v),0);
}
inl int LCA(int x,int y)
{
	while(tp[x]!=tp[y]) dp[tp[x]]>dp[tp[y]]?x=fa[tp[x]]:y=fa[tp[y]];
	return dp[x]>dp[y]?y:x;
}
inl int Dis(int x,int y) {return dp[x]+dp[y]-dp[LCA(x,y)]*2; }
#define L (tr[p].lc)
#define R (tr[p].rc)
inl void Pushup(int p)
{
	tr[p].mp=p; a[tr[L].mp]>a[tr[p].mp]&&(tr[p].mp=tr[L].mp);
	a[tr[R].mp]>a[tr[p].mp]&&(tr[p].mp=tr[R].mp);
}
inl int Build()
{
	int rt=0,tp=0,st[N]; for(int i=1,t;i<=n;++i)
	{
		 for(t=df[i];tp>1&&tr[st[tp-1]].ke>tr[t].ke;) tr[st[tp-1]].rc=st[tp], Pushup(st[--tp]);
		tp&&tr[st[tp]].ke>tr[t].ke&&(tr[t].lc=st[tp--],Pushup(t),0); !tp&&(rt=t); st[++tp]=t;
	}
	while(tp>1) tr[st[tp-1]].rc=st[tp], Pushup(st[--tp]); return rt;
}
inl int Merge(int p,int t)
{
	if(!p||!t) return p|t;
	if(tr[p].ke<tr[t].ke) return R=Merge(R,t), Pushup(p), p;
	else return tr[t].lc=Merge(p,tr[t].lc), Pushup(t), t;
}
inl void Split(int p,int k,int &lp,int &rp)
{
	if(!p) return lp=rp=0, void();
	st[p]<=k?(lp=p,Split(R,k,R,rp)):(rp=p,Split(L,k,lp,L)); Pushup(p);
}
#undef L
#undef R
inl ll DP(int rt,int la)
{
	ll an=0; int p=tr[rt].mp,lp,rp; vs[p]=true;
	for(int v:e[p]) if(!vs[v]&&v==fa[p])
		Split(rt,st[p]-1,lp,rt), Split(rt,ed[p],rt,rp), an=max(an,DP(Merge(lp,rp),p));
	else if(!vs[v])
		Split(rt,st[v]-1,lp,rt), Split(rt,ed[v],rt,rp), an=max(an,DP(rt,p)), rt=Merge(lp,rp);
	return an+(la?Dis(p,la):0);
}
int main()
{
	n=Read(); for(int i=1;i<=n;++i) a[i]=Read(), tr[i]={0,0,rand(),i};
	for(int i=1,x,y;i<n;++i) e[x=Read()].push_back(y=Read()), e[y].push_back(x);
	n=0; DFS1(1,0); DFS2(1,1); printf("%lld\n",DP(Build(),0)); return 0;
}
```
