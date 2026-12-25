为啥去年 D1T2 不考这个题啊？？

贪心考虑，所有点要么选择随机跳，要么选择移动向更靠近 $v$ 的点。于是我们发现这本质只和 $u,v$ 距离有关，距离相等的点是等效的。

再思考一下从 $x$ 跳和从 $y$ 跳也是等效的，因为它们结果都是随机到某个点。于是我们可以把所有选择跳的点归为一类，它们的期望到达步数是一样的。进一步思考，到 $v$ 点距离小于这个期望步数的点自然就不跳了。那么所有点可以分为两类，$v$ 的距离 $d$ 领域之内的点（设为集合 $S$），和之外的点。其中 $d$ 为期望步数下取整。

假设我们知道了 $d$ 和 $d$ 领域之内的点的个数 $|S|$。

选择跳跃的期望步数 $F=1+\dfrac{n-|S|}{n} F+\dfrac{\sum\limits_{x\in S}dis(x,v)}{n}$。

解得：$F=\dfrac{n+\sum\limits_{x\in S}dis(x,v)}{|S|}$。

暴力做法就是对于每个 $v$，枚举 $d$，算出最优距离。时间复杂度 $O(n^2+q)$。

优化就是我们知道了 $d$ 是 $F$ 下取整之后的结果，最小化 $F$ 也就是最小化 $d$。缩小 $d$ 的时候只要保证算出来的 $F'<d+1$ 就是合法的，可以不断缩小。如果 $d$ 选的太小，必然会导致算出来的 $F'\ge d+1$，这就不对了。所以我们可以套一个二分上去省略枚举 $d$ 的过程。直接写发现对了，也没细想严谨证明。

严谨一点的想法是，考虑 $|S|$ 比较小的时候分母中的 $n$ 这一项占据主导，$|S|$ 逐渐增大的时候，$n$ 不变这个式子会变小。但是由于 $|S|$ 每变化 $1$，新加入的 $dis$ 是越来越大的，所以 $|S|$ 充分大后，$dis$ 会占据主导，最后这个式子是变大的。所以 $F$ 关于 $d$ 单谷，可以二分。


对于二分后的数点，我们可以点分树解决。时间复杂度 $O(n\log^2 n+q)$。

```cpp
#include<bits/stdc++.h>
#include "teleport.h"
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
typedef vector<int> vi;
const int maxn=5e5+10;
const int maxlog=21;
const int maxm=1e6+10;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
int n,m,vis[maxn]; pair<ll,int> A[maxn];
vi G[maxn],cpre[2][maxn]; vector<ll> dpre[2][maxn];
struct LCA{
	int dfn[maxn],pa[maxlog][maxn];
	int dep[maxn],lg[maxn],tot=0;
	void dfs(int u,int father){
		pa[0][dfn[u]=++tot]=father; dep[u]=dep[father]+1;
		for(auto v:G[u])
			if(v!=father) dfs(v,u);
	}
	int cmp(int x,int y){ return dfn[x]<dfn[y]?x:y; }
	int lca(int u,int v){
		if(u==v) return u;
		u=dfn[u]; v=dfn[v];
		if(u>v) swap(u,v);
		u++; int k=lg[v-u+1];
		return cmp(pa[k][u],pa[k][v-(1<<k)+1]);
	}
	void init(){
		dfs(1,0); lg[1]=0; 
		for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
		for(int k=1;(1<<k)<=n;k++)
			for(int i=1;i+(1<<k)-1<=n;i++)
				pa[k][i]=cmp(pa[k-1][i],pa[k-1][i+(1<<k-1)]);
	}
	int dis(int x,int y){ return dep[x]+dep[y]-2*dep[lca(x,y)]; }
}t;
namespace DS{
	int sz,C,mxd,fa[maxn],siz[maxn];
	int calc(int u,int fa){
		int s=1,Max=0;
		for(auto v:G[u]){
			if(v==fa||vis[v]) continue;
			int tmp=calc(v,u); s+=tmp; Max=max(tmp,Max);
		}
		Max=max(Max,sz-s); if(Max<=sz/2) C=u;
		return s;
	}
	void getdep(int u,int father,int anc){//找到最大深度 
		cmax(mxd,t.dis(u,anc));
		for(auto v:G[u])
			if(v!=father&&!vis[v]) getdep(v,u,anc);
	}
	void dfs(int u,int Fa,int x){
		int d1=t.dis(u,x);
		cpre[0][x][d1]++; dpre[0][x][d1]+=d1;
		if(fa[x]){
			int d2=t.dis(u,fa[x]);
			cpre[1][x][d2]++; dpre[1][x][d2]+=d2;
		}
		for(auto v:G[u])
			if(v!=Fa&&!vis[v]) dfs(v,u,x);
	}
	int find(int u,int fa){ sz=calc(u,fa); calc(u,fa); return C; }
	void build(int u){
		vis[u]=1; mxd=0; getdep(u,0,u); siz[u]=mxd;
		int S=mxd+1; 
		cpre[0][u].resize(S); dpre[0][u].resize(S);
		if(fa[u]) cpre[1][u].resize(2*S),dpre[1][u].resize(2*S);
		dfs(u,0,u);
		for(auto v:G[u]){
			if(vis[v]) continue;
			int z=find(v,u);
			fa[z]=u; build(z);
		}
	}
	pair<ll,int> query(int x,int d){
		int cnt=0,u=x; ll sum=0;
		while(u){
			int d1=t.dis(u,x),d2=t.dis(fa[u],x),lim;
			if(d1<=d){
				lim=min(siz[u],d-d1);
				cnt+=cpre[0][u][lim];
				sum+=dpre[0][u][lim]+1ll*cpre[0][u][lim]*d1;
			}
			if(fa[u]&&d2<=d){
				lim=min((int)cpre[1][u].size()-1,d-d2);				
				cnt-=cpre[1][u][lim];
				sum-=dpre[1][u][lim]+1ll*cpre[1][u][lim]*d2;
			}
			u=fa[u];
		}
		return mp(sum+n,cnt);
	}
	void init(){
		build(find(1,0));
		for(int i=1;i<=n;i++){
			for(int j=1;j<cpre[0][i].size();j++){
				cpre[0][i][j]+=cpre[0][i][j-1];
				dpre[0][i][j]+=dpre[0][i][j-1];
			}
			for(int j=1;j<cpre[1][i].size();j++){
				cpre[1][i][j]+=cpre[1][i][j-1];
				dpre[1][i][j]+=dpre[1][i][j-1];
			}	
		}
	}
}
vector<pair<ll,int> > teleport(int C,int N,int M,vi U,vi V,vi X,vi Y){ 
	n=N; m=M; vector<pair<ll,int> > ans;
	for(int i=0;i<n-1;i++){
		G[U[i]+1].pb(V[i]+1);
		G[V[i]+1].pb(U[i]+1);
	}
	memset(vis,0,sizeof(vis));
	t.init(); DS::init();
	for(int i=1;i<=n;i++){
		A[i]=mp(n,1); int l=0,r=min(n,(int)sqrt(2*n)+1);
		while(l<r){
			int mid=(l+r)>>1;
			pair<ll,int> res=DS::query(i,mid);
			if(res.fi<1ll*(mid+1)*res.se){
				A[i]=res; r=mid;
			}else l=mid+1;
		}
		ll GCD=__gcd(A[i].fi,(ll)A[i].se);
		A[i].fi/=GCD; A[i].se/=GCD;	
	}
	for(int i=1;i<=m;i++){
		int u=X[i-1]+1,v=Y[i-1]+1;
		if(1ll*t.dis(u,v)*A[v].se<A[v].fi) ans.pb(t.dis(u,v),1);
		else ans.pb(A[v]); 
	}
	return ans;
}
```
