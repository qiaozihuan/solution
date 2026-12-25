洛股文 $\operatorname{lca}$ 要用 `\operatorname`？

重构树是一个好东西。

建出重构树后考虑重构树上所有有关 $\forall l\le u,v \le r,(u,v)$ 的连接都作废，即 $\operatorname{lca}(u,v)$ 的权值归零。

即求虚数点权和，可以用回滚莫队，也可以用 dsu on tree，求出所有支配对后对右端点维护某个 lca 最近的出现位置。

dsu on tree 和 BIT 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll1;
#define mkp make_pair
#define pri pair<int,int>
const int N=2e6+5;
int n,m,q;
//虚树 LCA 权值和
vector<int> son[N];
int val[N];
int tn=1;
ll1 SE=0;
namespace dsu{
	int fa[N];
	void init(){for(int i=1;i<(n<<1);i++)fa[i]=i;}
	int find(int x){return fa[x]=fa[x]==x?x:find(fa[x]);}
}
struct edge{
	int u,v,w;
	bool operator <(const edge&o)const{
		return w<o.w;
	}
}tr[N];
void buildtree(){
	dsu::init();
	sort(tr+1,tr+1+m);
	tn=n;
	for(int e=1;e<=m;e++){
		auto [u,v,w]=tr[e];
		u=dsu::find(u),v=dsu::find(v);
		if(u==v)continue;
		val[++tn]=w;SE+=w;
		dsu::fa[u]=dsu::fa[v]=tn;
		son[tn].emplace_back(u),
		son[tn].emplace_back(v);
	}
}
vector<pri>pnts[N];
int sz[N],hs[N];
void dfs1(int u){
	sz[u]=(u<=n),hs[u]=0;
	for(auto v:son[u]){
		dfs1(v);
		sz[u]+=sz[v];
		if(sz[v]>sz[hs[u]])hs[u]=v;
	}
}
set<int>S;
set<int>::iterator iter1,iter2;
int LCAS;
void solve1(int u){
	if(u<=n){
		int v;
		iter1=S.upper_bound(u);
		if(iter1!=S.end()){
			v=*iter1;
			pnts[v].emplace_back(mkp(u,LCAS));
		}
		if(iter1!=S.begin()){
			iter2=--S.upper_bound(u);
			v=*iter2;
			pnts[u].emplace_back(mkp(v,LCAS));
		}
	}
	for(auto v:son[u])solve1(v);
}
void getins(int u){
	if(u<=n)S.insert(u);
	for(auto v:son[u])getins(v);
}
void solve(int u){
	for(auto v:son[u]){
		if(v==hs[u])continue;
		solve(v),S.clear();
	}
	if(hs[u])solve(hs[u]);
	if(u<=n)S.insert(u);
	LCAS=u;
	for(auto v:son[u]){
		if(v==hs[u])continue;
		solve1(v);
		getins(v);
	}
}
vector<pri>qrs[N];
void init(){
	scanf("%d%d%d",&n,&m,&q);
	for(int e=1,u,v,w;e<=m;e++){
		scanf("%d%d%d",&u,&v,&w);
		u++,v++;
		tr[e]=(edge){u,v,w};
	}
	buildtree();
	dfs1(tn),solve(tn);
	for(int i=1,l,r;i<=q;i++){
		scanf("%d%d",&l,&r);
		l++,r++;
		qrs[r].emplace_back(mkp(l,i));
	}
}
namespace BIT{
	#define lowbit(x) (x&-x)
	ll1 bit[N];
	void add(int x,int y){x=n-x+1;for(;x<=n;x+=lowbit(x))bit[x]+=y;}
	ll1 qry(int x){ll1 res=0;x=n-x+1;for(;x;x-=lowbit(x))res+=bit[x];return res;}
}
int mxr[N];
ll1 Ans[N];
void work(){
	for(int r=1;r<=n;r++){
		for(auto [l,lca]:pnts[r]){
			if(l<=mxr[lca])continue;
			if(mxr[lca])BIT::add(mxr[lca],-val[lca]);
			mxr[lca]=l;
			BIT::add(mxr[lca],val[lca]);
		}
		for(auto [l,id]:qrs[r])Ans[id]=SE-BIT::qry(l);
	}
	for(int i=1;i<=q;i++)
		printf("%lld\n",Ans[i]);
}
int main(){
	init();
	work();
	return 0;
}
```
