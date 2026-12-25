首先有一个 trick，取自 P6623，对于一个用 trie 树维护的集合，实现全局 $+1$ ，具体的，我们倒着建 trie，从最低位到最高位，然后一次 $+1$ 相当于将左右儿子互换，然后递归到左子树继续，$-1$ 的话只需要将递归左子树改为递归右子树即可。

先考虑重剖，我们考虑在 lca 点 $p$ 处统计所有儿子子树间的贡献，对于轻子树中的点 $u$，$u$ 对其他点的贡献是确定的 $f(dep[p]+u)$，所以只需要将 $p$ 子树内的所有点加上这个贡献，其中 $u$ 所在的轻子树不加。

接下来，对于重儿子，你考虑用 trie 来计算它产生的总答案，假设 $trie_x$ 表示的是 $p$ 的重儿子 $x$ 在以 $x$ 为 lca 时的 trie，那么其实其贡献形式为 $\sum\limits_{v \in tree_x} f(v+dep[x])$，trie 对应的集合 $\{v+dep[x] \mid v \in tree_x \}$，而 $dep[x]=dep[p]+1$，所以我们可以进行上述的 trie 全局 $-1$，得到 $x$ 子树在以 $p$ 为 lca 时的贡献。 

对于一棵 trie，我们的贡献可以自底向上算，假设 $u$ 节点的深度为 $d$，具体来说 $sum[u]=sum[ch[u][0]] \times a[0][d]+sum[ch[u][1]] \times a[1][d]$，每次插入，$-1$ 后上传答案即可，根节点的 $sum$ 就是这个集合对应的 $\sum f(x)$。

时间复杂度是 $O(n \log^2 n)$，需要卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define maxn 200005
#define maxm 4000005
#define ll long long
#define frp freopen
#define fio(in,out) frp(in,"r",stdin),frp(out,"w",stdout)
inline void bug(){cout<<endl;}
template<typename TS,typename ... T>
inline void bug(TS p,T ... x){cout<<p<<" ";bug(x...);}
template<class T=int>
inline T read()
{
	T res=0,f=1;char c;
	for(;(c=getchar())<'0' || c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9')res=(res<<3)+(res<<1)+(c^48),c=getchar();
	return res*f;
}
int n,rt,mod,sz[maxn],a[2][21],ti,dfn[maxn],ed[maxn],dep[maxn],son[maxn],NUM;
vector<int>g[maxn];
vector<int>p[maxn];
ll s[maxn],ans,res[maxn<<1];
int lp(ll x,ll y){return x+y>=mod?x+y-mod:x+y;}
void pl(ll &x,ll y){x=lp(x,y);}
struct tree{
	#define lbt(x) (x&-x)
	ll tr[maxn];
	void add(int l,int r,ll x){pl(tr[l],x);if(r<n)pl(tr[r+1],mod-x);}
	void init(){int i;for(i=1;i<=n;++i)pl(tr[i],tr[i-1]);}
}t;
ll f(int x){
	ll ret=1;
	for(int i=0;i<=20;++i)ret=ret*a[x>>i&1][i]%mod;
	return ret;
}
struct trie
{
	int tr[maxm][2],tot=1,st[maxn];
	ll s[maxm];
	void clear(int o)
	{
		if(!o)return;
		tot=1,s[o]=0;
		clear(tr[o][0]),clear(tr[o][1]);
		tr[o][0]=tr[o][1]=0;
	}
	void upd(int p,int d){
		s[p]=0;
		if(tr[p][0])s[p]=s[tr[p][0]]*a[0][d]%mod;
		if(tr[p][1])pl(s[p],s[tr[p][1]]*a[1][d]%mod);
	}
	void insert(int x){
		int i,p=1,k;
		for(i=0;i<=20;++i){
			k=x>>i&1,st[i]=p;
			if(!tr[p][k])tr[p][k]=++tot;
			p=tr[p][k];
		}
		s[p]=1;
		for(i=20;~i;--i)upd(st[i],i);
	}
	void dec(int p=1,int d=0){
		if(!p)return;
		if(d==21)return;
		swap(tr[p][0],tr[p][1]);
		dec(tr[p][1],d+1);
		upd(p,d);
	}
	
}tr;
void dfs1(int u,int fa)
{
	sz[u]=1,dfn[u]=++ti,dep[u]=dep[fa]+1,son[u]=0;
	for(int v:g[u])if(v!=fa){
		dfs1(v,u),sz[u]+=sz[v];
		if(sz[son[u]]<sz[v])son[u]=v;
	}
	ed[u]=ti;
}
void dfs(int u,int fa,bool fl)
{
	p[u].clear();
	p[u].push_back(u);
	t.add(dfn[u],ed[u],res[dep[u]+u]);
	for(int v:g[u])if(v!=fa&&v!=son[u])dfs(v,u,1);
	if(son[u])dfs(son[u],u,0),tr.dec(),s[u]+=tr.s[1];
	for(int v:g[u])if(v!=fa&&v!=son[u]){
		for(auto o:p[v]){
			p[u].push_back(o);
			int l=dfn[v]-1,r=ed[v]+1,L=dfn[u],R=ed[u];
			if(L<=l)t.add(L,l,res[dep[u]+o]);
			if(r<=R)t.add(r,R,res[dep[u]+o]);
			s[o]+=tr.s[1];
		}
	}
	if(fl)tr.clear(1);
	else for(auto t:p[u])tr.insert(t+dep[u]);
	if(p[u].size()<p[son[u]].size())swap(p[u],p[son[u]]);
	for(auto t:p[son[u]])p[u].push_back(t);
//	printf("%d : ",u);
//	for(auto t:p[u])printf("%d ",t);puts("");
}
int main()
{
//	fio("tree.in","tree.out");
	int i,u,v,T;
	n=read();
	for(i=1;i<n;++i)u=read(),v=read(),g[u].push_back(v),g[v].push_back(u);
	T=read();
	while(T--)
	{
		rt=read(),mod=read(),ti=0;
		memset(s,0,sizeof(s));
		memset(t.tr,0,sizeof(t.tr));
		tr.clear(1);
		for(i=1;i<=n;++i)p[i].clear();
		for(i=0;i<=20;++i)a[0][i]=read();
		for(i=0;i<=20;++i)a[1][i]=read();
		for(i=0;i<=2*n;++i)res[i]=f(i);
		dfs1(rt,0),dfs(rt,0,0);
		ans=0;t.init();
//		for(i=1;i<=n;++i)bug("i=",i,"s=",(s[i]+t.ask(dfn[i]))%mod);
		for(i=1;i<=n;++i)ans^=(s[i]+t.tr[dfn[i]]+mod)%mod*i;
		printf("%lld\n",ans);
	}
	return 0;
}

```
