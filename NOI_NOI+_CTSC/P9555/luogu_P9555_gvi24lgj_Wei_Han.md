疑似获得全场最唐写法。

简单分析发现，我们需要用线段树维护每个区间在某一起始条件下最终能够的得到的剩余鱼的个数和阴阳鱼的个数，这个起始条件就是当前有几条阴鱼，几条阳鱼。

考虑把这个问题下放到每一个区间，因为有篮子里最多只能有 $2$ 条同种鱼的限制，我们的起始状态数就很小，只有五个子状态，直接枚举分类讨论就好了。

有了序列上的区间做法，拓展到树上的链查询就很简单了，可是发现树剖是从两端同时开始维护答案的，而我们在区间上维护的答案是有方向的，所以需要同时维护从左到右和从右到左的两棵线段树，合并答案时可以画出图来仔细分析一下。

代码实现太困难了。

```cpp
#include<bits/stdc++.h>
#define INF 0x3f3f3f3f3f3f3f3f
#define inf 0x3f3f3f3f
#define pr putchar('\n')
#define fi first
#define se second
#define pp putchar(' ')
#define pii pair<ll,ll>
#define pdi pair<ll,ll>
#define mem(aa,bb) memset(aa,bb,sizeof(aa))
#define fo(a,i,b) for(register ll i = a ; i <= b ; ++ i )
#define Fo(a,i,b) for(register ll i = a ; i >= b ; -- i )
#define pb push_back
//#define pis pair<ll,char >
//#pragma GCC optimize(2)
using namespace std;
typedef int ll;
//typedef long long ll;
//typedef __int128 ll;
typedef double db;
inline void read(ll &opp){ll x=0,t=1;char ch;ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-'){t=-1;}ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}opp=x*t;return; }
inline void wr(ll x){if(x<0){putchar('-');x=-x;}if(x>9){wr(x/10);}putchar(x%10+'0');}
const ll N=2e6+5,M=5e6,mod=998244353;
ll n,q,a[N],top[N],id[N],w[N],fa[N],dep[N],son[N],siz[N],cnt;
vector<ll> g[N];
inline void dfs1(ll x,ll fat,ll depth){dep[x]=depth,siz[x]=1,fa[x]=fat;for(ll y:g[x]){if(y==fa[x]) continue;dfs1(y,x,depth+1);siz[x]+=siz[y];if(siz[y]>siz[son[x]]) son[x]=y;}}
inline void dfs2(ll x,ll nowtop){top[x]=nowtop,id[x]=++cnt,w[cnt]=x;if(!son[x]) return;dfs2(son[x],nowtop);for(ll y:g[x]) if(y!=fa[x]&&y!=son[x]) dfs2(y,y);}
struct SGT{ll l,r,ans[5],sum[5];}tree[N<<2],tr[N<<2];
SGT null={0,0,{0,0,0,0,0},{0,0,0,0,0}};
inline void merge(SGT &rt,SGT ls,SGT rs)
{
	fo(0,i,4) 
		rt.ans[i]=ls.ans[i]+rs.ans[ls.sum[i]+2],
		rt.sum[i]=rs.sum[ls.sum[i]+2];
}
#define rt tree[root]
#define ls tree[root<<1]
#define rs tree[root<<1|1]
inline void build(ll root,ll l,ll r)
{
	rt.l=l,rt.r=r;
	if(l==r)
	{
		if(a[w[l]]==1) 
			rt.ans[0]=1,rt.sum[0]=-1,tr[root].ans[0]=1,tr[root].sum[0]=-1,
			rt.ans[1]=1,rt.sum[1]=0,tr[root].ans[1]=1,tr[root].sum[1]=0,
			rt.ans[2]=0,rt.sum[2]=1,tr[root].ans[2]=0,tr[root].sum[2]=1,
			rt.ans[3]=0,rt.sum[3]=2,tr[root].ans[3]=0,tr[root].sum[3]=2,
			rt.ans[4]=0,rt.sum[4]=2,tr[root].ans[4]=0,tr[root].sum[4]=2;
		if(a[w[l]]==-1)
			rt.ans[0]=0,rt.sum[0]=-2,tr[root].ans[0]=0,tr[root].sum[0]=-2,
			rt.ans[1]=0,rt.sum[1]=-2,tr[root].ans[1]=0,tr[root].sum[1]=-2,
			rt.ans[2]=0,rt.sum[2]=-1,tr[root].ans[2]=0,tr[root].sum[2]=-1,
			rt.ans[3]=1,rt.sum[3]=0,tr[root].ans[3]=1,tr[root].sum[3]=0,
			rt.ans[4]=1,rt.sum[4]=1,tr[root].ans[4]=1,tr[root].sum[4]=1;
		return;			
	}
	ll mid=l+r>>1;build(root<<1,l,mid),build(root<<1|1,mid+1,r);merge(rt,ls,rs);merge(tr[root],tr[root<<1|1],tr[root<<1]);
}
inline void upd(ll root,ll x)
{
	ll l=rt.l,r=rt.r;
	if(l==r)
	{
		if(a[w[l]]==1) 
			rt.ans[0]=1,rt.sum[0]=-1,tr[root].ans[0]=1,tr[root].sum[0]=-1,
			rt.ans[1]=1,rt.sum[1]=0,tr[root].ans[1]=1,tr[root].sum[1]=0,
			rt.ans[2]=0,rt.sum[2]=1,tr[root].ans[2]=0,tr[root].sum[2]=1,
			rt.ans[3]=0,rt.sum[3]=2,tr[root].ans[3]=0,tr[root].sum[3]=2,
			rt.ans[4]=0,rt.sum[4]=2,tr[root].ans[4]=0,tr[root].sum[4]=2;
		if(a[w[l]]==-1)
			rt.ans[0]=0,rt.sum[0]=-2,tr[root].ans[0]=0,tr[root].sum[0]=-2,
			rt.ans[1]=0,rt.sum[1]=-2,tr[root].ans[1]=0,tr[root].sum[1]=-2,
			rt.ans[2]=0,rt.sum[2]=-1,tr[root].ans[2]=0,tr[root].sum[2]=-1,
			rt.ans[3]=1,rt.sum[3]=0,tr[root].ans[3]=1,tr[root].sum[3]=0,
			rt.ans[4]=1,rt.sum[4]=1,tr[root].ans[4]=1,tr[root].sum[4]=1;
		return;			
	}
	ll mid=l+r>>1;if(x<=mid) upd(root<<1,x);else upd(root<<1|1,x);merge(rt,ls,rs);merge(tr[root],tr[root<<1|1],tr[root<<1]);
}
inline SGT ask1(ll root,ll x,ll y)
{
	ll l=rt.l,r=rt.r;if(x<=l&&y>=r) return rt;
	ll mid=l+r>>1;if(x>mid) return ask1(root<<1|1,x,y);if(y<=mid) return ask1(root<<1,x,y);
	SGT a=ask1(root<<1,x,y),b=ask1(root<<1|1,x,y),c=null;
	merge(c,a,b);return c;
}
inline SGT ask2(ll root,ll x,ll y)
{
	ll l=rt.l,r=rt.r;if(x<=l&&y>=r) return tr[root];
	ll mid=l+r>>1;if(x>mid) return ask2(root<<1|1,x,y);if(y<=mid) return ask2(root<<1,x,y);
	SGT a=ask2(root<<1,x,y),b=ask2(root<<1|1,x,y),c=null;
	merge(c,b,a);return c;
}
inline ll ask_chain(ll x,ll y)
{
	SGT now1=null,now2=null;ll fl1=0,fl2=0;
	while(top[x]^top[y])
	{
		if(dep[top[x]]<dep[top[y]])
		{
			if(!fl2) now2=ask1(1,id[top[y]],id[y]),fl2=1;
			else merge(now2,ask1(1,id[top[y]],id[y]),now2);
			y=fa[top[y]];
		}
		else
		{
			if(!fl1) now1=ask2(1,id[top[x]],id[x]),fl1=1;
			else merge(now1,now1,ask2(1,id[top[x]],id[x]));
			x=fa[top[x]];
		}
	}
	if(dep[x]<dep[y])
	{
		if(!fl1) now1=ask1(1,id[x],id[y]),fl1=1;
		else merge(now1,now1,ask1(1,id[x],id[y]));
		if(!fl2) return now1.ans[2];
		merge(now1,now1,now2);
	}	
	else
	{
		if(!fl2) now2=ask2(1,id[y],id[x]),fl2=1;
		else merge(now2,ask2(1,id[y],id[x]),now2);
		if(!fl1) return now2.ans[2];
		merge(now1,now1,now2);
	}
	return now1.ans[2];
}
signed main(){
	read(n),read(q);fo(1,i,n) read(a[i]),a[i]=(!a[i]?-1:a[i]);
	ll u,v;fo(1,i,n-1) read(u),read(v),g[u].pb(v),g[v].pb(u);
	dfs1(1,0,1),dfs2(1,1),build(1,1,n);
	fo(1,i,q)
	{
		ll opt,u,v;read(opt),read(u);
		if(opt==1) a[u]=(a[u]==1?-1:1),upd(1,id[u]);
		if(opt==2) read(v),wr(ask_chain(u,v)),pr;
	}
	return 0;
}
``````
