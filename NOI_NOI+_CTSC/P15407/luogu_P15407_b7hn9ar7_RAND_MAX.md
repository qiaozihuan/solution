好题。

以下记 $dfn_i$ 为 $i$ 的 dfs 序，$id_{dfn_i}=i$，$sum$ 为权值总和，$siz_i$ 为子树大小。

首先有一个显然的结论，带权重心是最深的满足子树内权值和不小于总和一半的点，相等则其父亲也是重心。证明可以考虑这个点再深再浅均不满足条件。

但是这还不够，我们需要观察一个更容易维护的结论。

我们设 $u$ 为 $dfn_u$ 最小的满足 $\sum\limits_{i=1}^{dfn_u}a_{id_i}\ge\frac{sum}{2}$ 的点，我们注意到 $u$ 一定在带权重心的子树内。证明是如果在重心 $w$ 子树外，那么要么有 $dfn_u<dfn_w$ 要么 $dfn_u>dfn_w+siz_w-1$。而无论是前者还是后者都无法满足 $w$ 子树内权值和，证毕。

于是我们就有一个简单的做法。具体地，每次查询第一个前缀和过半的 $dfn_u$ 对应的 $u$，此时重心一定是它的祖先。只需倍增找到最深的满足条件的祖先即可。修改使用重链剖分套线段树，查询前缀和过半的点时在线段树上二分即可。注意判有双重心的情况。

时间复杂度 $O(n\log^2n)$，瓶颈在于倍增同时查询子树权值和与树剖维护链加。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define int long long
#define gc getchar
//char buf[1<<20],*p1,*p2;
//#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
#define R read()
using namespace std;
int read()
{
	int x=0,f=1;
	char c=gc();
	while(c>'9'||c<'0'){if(c=='-') f=-1;c=gc();}
	while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+c-48,c=gc();
	return x*f;
}
void write(int x,char xx)
{
	static int st[35],top=0;
	if(x<0){x=-x;putchar('-');}
	do
	{
		st[top++]=x%10,x/=10;
	}while(x);
	while(top) putchar(st[--top]+48);
	putchar(xx);
}
#define N 100010
int n,Q,a[N],fa[N],dep[N],top[N],gs[N],siz[N],dfn[N],id[N],tot,st[22][N];
#define ls (u<<1)
#define rs (u<<1|1)
#define mid (tr[u].l+tr[u].r>>1)
struct node{int l,r,su,lz;}tr[N<<2];
void upd(int u){tr[u].su=tr[ls].su+tr[rs].su;}
void c(int u,int x){tr[u].su+=x*(tr[u].r-tr[u].l+1),tr[u].lz+=x;}
void pd(int u){c(ls,tr[u].lz),c(rs,tr[u].lz),tr[u].lz=0;}
void build(int u,int l,int r)
{
    tr[u]={l,r,0,0};
    if(l==r) return tr[u].su=a[id[l]],void(0);
    build(ls,l,mid),build(rs,mid+1,r),upd(u);
}
void add(int u,int l,int r,int x)
{
    if(l<=tr[u].l&&tr[u].r<=r) return c(u,x);
    pd(u),(l<=mid&&(add(ls,l,r,x),1)),(r>mid&&(add(rs,l,r,x),1)),upd(u);
}
int que(int u,int l,int r)
{
    if(l<=tr[u].l&&tr[u].r<=r) return tr[u].su;
    return pd(u),(l<=mid?que(ls,l,r):0ll)+(r>mid?que(rs,l,r):0ll);
}
int Qu(int u,int k)
{
    if(tr[u].l==tr[u].r) return tr[u].l;
    return pd(u),(2*tr[ls].su>k)?Qu(ls,k):Qu(rs,k-2*tr[ls].su);
}
#undef ls 
#undef rs
#undef mid
vector<int>g[N];
void dfs(int x,int F)
{
    fa[x]=F,dep[x]=dep[fa[x]]+1,siz[x]=1,gs[x]=0;
    for(auto i:g[x]) if(i!=fa[x]) dfs(i,x),siz[x]+=siz[i],(siz[i]>=siz[gs[x]]&&(gs[x]=i,1));
}
void fzs(int x,int tp)
{
    dfn[x]=++tot,id[tot]=x,top[x]=tp;
    if(gs[x]) fzs(gs[x],tp);
    for(auto i:g[x]) if(i!=fa[x]&&i!=gs[x]) fzs(i,i);
}
void Add(int u,int v,int w)
{
    while(top[u]!=top[v])
    {
        if(dep[top[u]]<dep[top[v]]) swap(u,v);
        add(1,dfn[top[u]],dfn[u],w),u=fa[top[u]];
    }
    if(dep[u]>dep[v]) swap(u,v);
    add(1,dfn[u],dfn[v],w);
}
int qu(int x){return que(1,dfn[x],dfn[x]+siz[x]-1);}
void Que()
{
    int us=tr[1].su,u=id[Qu(1,us)];
    if(qu(u)*2<us)
    {
        for(int i=20,k;i>=0;i--) k=st[i][u],((k&&2*qu(k)<us)&&(u=k,1));
        u=fa[u];
    }
    if(qu(u)*2==us) fa[u]<u?(write(fa[u],' '),write(u,'\n')):(write(u,' '),write(fa[u],'\n'));
    else write(u,'\n');
}
void solve()
{
    n=R,Q=R,tot=0;
    for(int i=1;i<=n;i++) a[i]=R,g[i].clear();
    for(int i=1,x,y;i<n;i++) x=R,y=R,g[x].pb(y),g[y].pb(x);
    dfs(1,0),fzs(1,1),build(1,1,n);
    for(int i=1;i<=n;i++) st[0][i]=fa[i];
    for(int j=1;j<=20;j++) for(int i=1;i<=n;i++) st[j][i]=st[j-1][st[j-1][i]];
    while(Q--)
    {
        int op=R,u=R,v=R,w;
        if(op&1) w=R,Add(u,v,w);
        else add(1,dfn[u],dfn[u]+siz[u]-1,v);
        Que();
    }
}
int T=1;
signed main()
{
	// freopen(".in","r",stdin);
	// freopen(".out","w",stdout);
	T=R;
	while(T--) solve();
	return 0;
}
```
