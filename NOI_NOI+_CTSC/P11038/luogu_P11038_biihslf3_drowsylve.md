平衡树优化 dp，我找你找的好苦啊 /tt。

形式化体面：对于每个点，可以选择删掉 $k$ 条连向子树的边，求从根节点到所有叶子节点的权值和的最大值。分别回答 $k=[0,n-1]$ 时的答案。

设 $f_u$ 为 $u$ 子树中的答案，不难发现删掉 $f_v+w$ 前 $k$ 大的 $w$ 是优的，取第 $k+1$ 大就行了，容易得到

$$ f_u= \max_{v \in son_u }(f_v) $$
$$ f_u= \max (f_u,(k+1)_{th} \{f_v+w\}) $$

发现如果 $k+1 \ge son_u$ 那这个点是没有意义的，相当于所有边都能删掉，继承子节点最大的就行了。于是尝试往虚树的角度考虑，每次树的大小和点的度数有关，其实是 $O(n)$ 级别的。

现在遍历树的复杂度是对的了。这里注意虚树上 dp 的时候考虑子节点 v，应该向上跳到原树中 u 的某个儿子，使得这个儿子是 v 的祖先，我们要考虑的也应该是这个儿子到 u 的边权 w。次过程不难用倍增实现。

此外，虚树中仍然可能有已经无意义的点，对于这些点，答案直接取虚树上子节点的 $\max$ 就行了。

但是瓶颈仍然在取第 $(k+1)$ 大？对每个节点开一个平衡树先维护所有的 $w$，考虑在虚树上如果某个儿子的子树中有虚树上的点，那么替换 $w$ 为 $f_v+w$，查询排名后还原即可，操作次数与虚树上的儿子个数有关，也是 $O(n)$ 级的。

实现无其他题解的聪明优化，无 pbds，纯虚树板子和 fhq 板子，朴实无华。


```cpp
bool M1;
#include<bits/stdc++.h>
using namespace std;
#define look_memory cerr<<abs(&M2-&M1)/1024.0/1024<<'\n'
#define look_time cerr<<(clock()-ST)*1.0/CLOCKS_PER_SEC<<'\n'
//#define int long long
//#define double long double
#define ll long long
#define db double
#define pb push_back
#define pii pair<int,int>
#define mkp make_pair
#define fr first
#define sc second
template<typename T> void ckmin(T &x,T y){x=min(x,y);}
template<typename T> void ckmax(T &x,T y){x=max(x,y);}
mt19937 rnd(time(0));
const int N=200005;
const int inf=1e9;
const int mod=1000000007;
int n;
int rt[N],tot;
struct Fhq{
	struct node{
		int ls,rs,w,siz;
		ll v;
	}c[N*10];
	int crt(ll v){
		tot++;
		c[tot].v=v;c[tot].w=rnd();c[tot].siz=1;
		return tot;
	}
	void pu(int p){
		c[p].siz=c[c[p].ls].siz+c[c[p].rs].siz+1;
	}
	void splt(int p,ll v,int &x,int &y){
		if(!p) return x=y=0,void();
		if(c[p].v<=v) x=p,splt(c[p].rs,v,c[p].rs,y);
		else y=p,splt(c[p].ls,v,x,c[p].ls);
		pu(p);
	}
	int mge(int x,int y){
		if(!x||!y) return x+y;
		if(c[x].w>c[y].w) return c[x].rs=mge(c[x].rs,y),pu(x),x;
		else return c[y].ls=mge(x,c[y].ls),pu(y),y;
	}
	void ins(int u,ll p){
		int x,y;
		splt(rt[u],p,x,y);
		rt[u]=mge(mge(x,crt(p)),y);
	}
	void era(int u,ll p){
		int x,y,z;
		splt(rt[u],p,x,z);
		splt(x,p-1,x,y);
		y=mge(c[y].ls,c[y].rs);
		rt[u]=mge(mge(x,y),z);
	}
	ll qryk(int p,int k){
		if(k<=c[c[p].ls].siz) return qryk(c[p].ls,k);
		else if(k==c[c[p].ls].siz+1) return c[p].v;
		else return qryk(c[p].rs,k-c[c[p].ls].siz-1);
	}
}trp;
int cnte,to[N<<1],nxt[N<<1],val[N<<1],head[N];
inline void add(int u,int v,int w){
	to[++cnte]=v;
	val[cnte]=w;
	nxt[cnte]=head[u];
	head[u]=cnte;
}
int dep[N],siz[N],son[N],fa[N][21],top[N],deg[N],up[N];
void dfs1(int u,int ft){
	int hson=-1;
	siz[u]=1;
	for(int i=head[u];i;i=nxt[i]){
		int v=to[i],w=val[i];
		if(v==ft) continue;
		deg[u]++;
		fa[v][0]=u,dep[v]=dep[u]+1,up[v]=w;
		trp.ins(u,w);
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>hson) son[u]=v,hson=siz[v];
	}
}
int dfn[N];
void dfs2(int u,int tp){
	top[u]=tp;
	dfn[u]=++dfn[0];
	if(son[u]) dfs2(son[u],tp);
	for(int i=head[u];i;i=nxt[i]){
		int v=to[i];
		if(v==fa[u][0]||v==son[u]) continue;
		dfs2(v,v);
	}
}
int glca(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fa[top[u]][0];
	}
	if(dep[u]<dep[v]) swap(u,v);
	return v;
}
int gson(int v,int u){
	for(int i=19;i>=0;i--)
		if(dep[fa[v][i]]>dep[u]) v=fa[v][i];
	return v;
}
ll f[N];
int del[N],o[N],stk[N];
vector<int> E[N];
void dfs(int u,int k){
	f[u]=0;
	for(int v:E[u]) dfs(v,k);
	if(del[u]){
		for(int v:E[u]) ckmax(f[u],f[v]);
		return;
	}
	vector<int> vec;
	for(int v:E[u]){
		int su=gson(v,u);
		vec.pb(su);
		ckmax(f[u],f[v]);
		trp.era(u,up[su]);
		trp.ins(u,f[v]+up[su]);
	}
	ckmax(f[u],trp.qryk(rt[u],deg[u]-k));
	for(int i=0;i<E[u].size();i++){
		int v=E[u][i],su=vec[i];
		trp.ins(u,up[su]);
		trp.era(u,f[v]+up[su]);
	}
}
bool M2;
signed main(){
//	look_memory;
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v,w;cin>>u>>v>>w;
		add(u,v,w),add(v,u,w);
	}
	dep[1]=1;
	dfs1(1,0);
	dfs2(1,1);
	for(int j=1;j<=19;j++)
		for(int i=1;i<=n;i++)
			fa[i][j]=fa[fa[i][j-1]][j-1];
	for(int i=1;i<=n;i++) o[i]=i;
	sort(o+1,o+1+n,[](int x,int y){return deg[x]<deg[y];});
	int p=1;
	for(int i=0;i<n;i++){
		while(p<=n && deg[o[p]]<=i) del[o[p]]=1,p++;
		if(p>n){cout<<"0 ";continue;}
		vector<int> pt;
		for(int j=p;j<=n;j++) pt.pb(o[j]);
		sort(pt.begin(),pt.end(),[](int x,int y){return dfn[x]<dfn[y];});
		int tp=1;
		stk[tp]=1;
		E[1].clear();
		for(int u:pt){
			if(u==1) continue;
			int lca=glca(u,stk[tp]);
			if(lca!=stk[tp]){
				while(dfn[lca]<dfn[stk[tp-1]]){
					E[stk[tp-1]].pb(stk[tp]);
					tp--;
				}
				if(lca!=stk[tp-1]){
					E[lca].clear();
					E[lca].pb(stk[tp]);
					stk[tp]=lca;
				}else{
					E[lca].pb(stk[tp]);
					tp--;
				}
			}
			E[u].clear();
			stk[++tp]=u;
		}
		for(int j=1;j<tp;j++) E[stk[j]].pb(stk[j+1]);
		dfs(1,i);
		cout<<f[1]<<" ";
	}
	return 0;
}
```
