正解好像很简单，但我太菜了，打了一个 6KB 的无脑算做法。

算出答案，就是要把每个点距离每个起点与终点的和的最大值算出来。考虑如何快速维护这个东西。设起点为 $s_i$，终点为 $t_i$。

设我们计算的点为 $u$。

## Part 1

计算起点终点均在 $u$ 子树内。设这东西为 $mn_u$。这非常好统计，只需要在 $\operatorname{lca}(s_i,t_i)$ 的位置计算一下 $s_i$ 至 $t_i$ 的距离，转移：

$mn_u = \max\{\max\{mn_v+w\times 2\},\max\{\operatorname{dist}(s_i,t_i)\times [\operatorname{lca}(s_i,t_i)=u]\}\}$

$w$ 就是 $u,v$ 的边权。

但是一定要注意如果子树内什么都没有时一定要将值赋为 $-\inf$。

## Part 2

计算起点或终点有一个在 $u$ 子树内。显然 $s_i$ 到 $t_i$ 的路径一定经过 $u$，它的贡献就是 $\operatorname{dist}(s_i,t_i)$。这个可以用树链剖分维护。

## Part 3

考虑起点终点均在 $u$ 子树外的。我们在 dfs 的时候记录下祖先的答案，这样在进入 $u$ 的时候只用统计所有**经过 $father_u$ 或 $father_u$ 的其他儿子（不包括 $u$）并不进入 $u$ 子树的路径**。

再次分讨。

设 $x$ 为 $father_u$ 的其他儿子。

- 起点终点都在自己子树内的答案非常好算，就是 $mn_x$。

- 过 $x$ 且起点或终点有一个在 $x$ 子树内。这个东西可以在树链剖分的时候，对于 $s_i,t_i$，将除了 $\operatorname{lca}(s_i,t_i)$ 以及 $\operatorname{lca}(s_i,t_i)$ 下面的两个不能标记以外，将剩下的标上一个 $\operatorname{dist}(s_i,t_i)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/wsy29qj4.png)

（标红的位置）

- 对于在这些位置的点 $x$ 来说，$s_i,t_i$ 路径是一定过 $x,father_u$，且一定不会进入 $u$ 的子树。也就是说，统计了 lca 是 $father_u$ 的祖先且进入 $x$ 子树的答案。

手玩一下，发现现在我们已统计了所有 lca 在除了 $father_u$ 以外的所有 $s_i,t_i$。考虑如何计算 lca 在 $father_u$ 的呢？

对于 $s_i,t_i$，lca 在 $father_u$，那它的答案只有在计算 $s_i$ 所在子树或 $t_i$ 所在子树时不能被统计答案。那我们用一个 `std::set` 记录当前 lca 在 $father_u$ 的可选的路径长度，把 $s_i$ 或 $t_i$ 在当前子树内的从 `std::set` 里面暂时删除，这样就可以综合上前面两条计算的以及从祖先遗传下来的答案，得到 $u$ 的答案。

因为一共只有 $m$ 条路径，在用 `std::set` 统计时一共只会 `insert` 或 `erase` $4$ 次，再算上树剖，一共是 $\mathcal{O}(m\log m+n \log^2 n)=\mathcal{O}(n \log^2 n)$ 的。虽然复杂度不如点分治，但却可以统计所有的答案。

## AC code

```cpp
#include<bits/stdc++.h>
#define int long long
#define f(i,j,n) for(int i=j;i<=n;i++)
#define F(i,n,j) for(int i=n;i>=j;i--)
#define updmax(a,b) a=max(a,b)
#define updmin(a,b) a=min(a,b)
#define pb push_back
#define XQZ
using namespace std;
namespace fsd{
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,MAXSIZE,stdin),p1==p2)?EOF:*p1++)
	const int MAXSIZE=1<<20;
	char buf[MAXSIZE],*p1,*p2;
	inline int read(){
		int ak=0,ioi=1;char c=gc();
		while(!isdigit(c)){if(c=='-')ioi=-1;c=gc();}
		while(isdigit(c))ak=ak*10+(c^48),c=gc();
		return ak*ioi;
	}
}
using namespace fsd;


const int N=1e5+10;
int n,m;
vector<pair<int,int> >h[N];
int dfn[N],cnt,mn[N],dp[N][20],dpw[N][20],dep[N],hs[N],siz[N];
int ans=LLONG_MAX/2;
int to[N];
struct aaa{int a,b,c;};
vector<aaa>sp[N];
int nx[N];
vector<pair<int,int> > go[N];
int nm[N],rr[N];
int up[N],tb[N];


void dfs0(int k,int prt,int dpe){
	siz[k]=1;
	dp[k][0]=prt;
	dep[k]=dpe;
	for(auto [v,p]:h[k]){
		if(v==prt)continue;
		dpw[v][0]=p;
		dfs0(v,k,dpe+1);
		if(siz[hs[k]]<siz[v])hs[k]=v;
		siz[k]+=siz[v];
	}
}
void dfs1(int k,int prt,int u){
	dfn[k]=++cnt;
	up[k]=u;
	if(hs[k])dfs1(hs[k],k,u);
	for(auto [v,p]:h[k]){
		if(v==prt||v==hs[k])continue;
		dfs1(v,k,v);
	}
}
void init(){
	dfs0(1,0,1);
	dfs1(1,0,1);
	f(j,1,19){
		f(i,1,n)dp[i][j]=dp[dp[i][j-1]][j-1],dpw[i][j]=dpw[i][j-1]+dpw[dp[i][j-1]][j-1];
	}
}


struct Mst{
	struct abc{
		int l,r,maxn=0,tg=0;
#define mid (((r-l)>>1)+l)
	}Tree[N*4];
	void build(int k,int l,int r){
		Tree[k].l=l,Tree[k].r=r;
		Tree[k].maxn=LLONG_MIN/4;
		if(l==r)return;
		build(k*2,l,mid),build(k*2+1,mid+1,r);
	}
	void upd(int k,int v){
		Tree[k].maxn=max(Tree[k].maxn,v);
		Tree[k].tg=max(Tree[k].tg,v);
	}
	void pushdown(int k){
		if(Tree[k].tg){
			upd(k*2,Tree[k].tg),upd(k*2+1,Tree[k].tg),Tree[k].tg=0;
		}
	}
	void modify(int k,int ll,int rr,int v){
		if(Tree[k].l>rr||Tree[k].r<ll)return;
		if(Tree[k].l>=ll&&Tree[k].r<=rr){upd(k,v);return;}
		pushdown(k);
		modify(k*2,ll,rr,v);
		modify(k*2+1,ll,rr,v);
	}
	int ask(int k,int p){
		if(Tree[k].l>p||Tree[k].r<p)return 0;
		if(Tree[k].l==Tree[k].r)return Tree[k].maxn;
		pushdown(k);
		return ask(k*2,p)+ask(k*2+1,p);
	}
}_mst,_mst1;
struct LC{
	void modify(int l,int r,int v){
		if(up[l]==up[r]){_mst.modify(1,min(dfn[l],dfn[r]),max(dfn[r],dfn[l]),v);return;}
		if(dep[up[l]]>dep[up[r]]){
			_mst.modify(1,dfn[up[l]],dfn[l],v);
			l=dp[up[l]][0];
		}else{
			_mst.modify(1,dfn[up[r]],dfn[r],v);
			r=dp[up[r]][0];
		}
		modify(l,r,v);
	}
}_t;
struct LC1{
	void modify(int l,int r,int v){
		if(up[l]==up[r]){_mst1.modify(1,min(dfn[l],dfn[r]),max(dfn[r],dfn[l]),v);return;}
		if(dep[up[l]]>dep[up[r]]){
			_mst1.modify(1,dfn[up[l]],dfn[l],v);
			l=dp[up[l]][0];
		}else{
			_mst1.modify(1,dfn[up[r]],dfn[r],v);
			r=dp[up[r]][0];
		}
		modify(l,r,v);
	}
}_t1;


pair<int,int> getl(int a,int b){
	if(dep[a]<dep[b])swap(a,b);
	int w=0;
	F(j,19,0){
		if(dep[dp[a][j]]>=dep[b])w+=dpw[a][j],a=dp[a][j];
	}
	if(a==b)return {a,w};
	F(j,19,0){
		if(dp[a][j]!=dp[b][j])w+=dpw[a][j]+dpw[b][j],a=dp[a][j],b=dp[b][j];
	}
	return {dp[a][0],w+dpw[a][0]+dpw[b][0]};
}
pair<int,int> getl2(int a,int b){
	if(dep[a]<dep[b])swap(a,b);
	int w=0;
	F(j,19,0){
		if(dep[dp[a][j]]>=dep[b])w+=1<<j,a=dp[a][j];
	}
	if(a==b)return {a,w};
	F(j,19,0){
		if(dp[a][j]!=dp[b][j])w+=1<<(j+1),a=dp[a][j],b=dp[b][j];
	}
	return {dp[a][0],w+dpw[a][0]+dpw[b][0]};
}
pair<int,int> getl3(int a,int b){
	if(a==b)return {0,0};
	if(dep[a]<dep[b])swap(a,b);
	int w=0;
	F(j,19,0){
		if(dep[dp[a][j]]>dep[b])w+=dpw[a][j],a=dp[a][j];
	}
	if((dep[a]==dep[b]?a:dp[a][0])==b)return {a,0};
	if(dep[a]!=dep[b])a=dp[a][0];
	F(j,19,0){
		if(dp[a][j]!=dp[b][j])w+=dpw[a][j]+dpw[b][j],a=dp[a][j],b=dp[b][j];
	}
	return {a,b};
}
int getll(int a,int b){
	F(j,19,0){
		if((1<<j)<=b){
			a=dp[a][j],b-=(1<<j);
		}
	}
	return a;
}


void dfs2(int k,int prt){
	tb[k]=_mst1.ask(1,dfn[k]);
	for(auto [v,p]:h[k]){
		if(v==prt)continue;
		dfs2(v,k);
		updmax(mn[k],mn[v]+p*2);
	}
}
void dfs(int k,int prt,int u){
	int thi=max(u,mn[k]);
	int q=_mst.ask(1,dfn[k]);
	thi=max(thi,q);
	updmin(ans,thi);
	int aa=LLONG_MIN/4;
	int ls=0;
	for(auto [v,p]:h[k]){
		if(v==prt)continue;
		updmax(to[v],aa);
		updmax(aa,mn[v]+p*2);
		updmax(aa,tb[v]);
		if(ls)nx[ls]=v,nm[v]=nm[ls]+1;
		ls=v;
	}
	aa=LLONG_MIN/4;
	for(int i=(int)h[k].size()-1;i>=0;i--){
		auto [v,p]=h[k][i];
		if(v==prt)continue;
		updmax(to[v],aa);
		updmax(aa,mn[v]+p*2);
		updmax(aa,tb[v]);
	}
	set<pair<int,int> > s;
	int i=0;
	for(auto [l,r,lon]:sp[k]){
		i++;
		pair<int,int> p=getl3(l,r);
		if(p.second)go[nx[p.second]].push_back({lon,i});
		if(p.first)go[nx[p.first]].push_back({lon,i});
		if(p.first)go[p.first].push_back({-lon,i});
		if(p.second)go[p.second].push_back({-lon,i});
		s.insert({lon,i});
	}
	updmax(u,rr[k]);
	for(auto [v,p]:h[k]){
		if(v==prt)continue;
		int nw=max(u,to[v]);
		for(auto [q,j]:go[v]){
			if(q<0){
				set<pair<int,int> >::iterator it=s.lower_bound({-q,j});
				if((*it).first==-q&&(*it).second==j)s.erase(it);
			}else{
				s.insert({q,j});
			}
		}
		if(!s.empty())updmax(nw,(*s.rbegin()).first);
		dfs(v,k,nw+p*2);
	}
}
void gs(){
	n=read(),m=read();
	f(i,1,n)rr[i]=tb[i]=mn[i]=to[i]=LLONG_MIN/4;
	_mst.build(1,1,n);
	_mst1.build(1,1,n);
	f(i,1,n-1){
		int p=read(),q=read(),v=read();
		h[p].push_back({q,v}),h[q].push_back({p,v});
	}
	init();
	f(i,1,m){
		int l=read(),r=read();
		pair<int,int> s=getl(l,r);
		_t.modify(l,r,s.second);
		if(s.first!=l)updmax(rr[l],s.second);
		if(s.first!=r)updmax(rr[r],s.second);
		updmax(mn[s.first],s.second);
		sp[s.first].push_back({l,r,s.second});
		int lca=s.first,le=s.second;
		s=getl2(l,lca);
		if(s.second>=2)_t1.modify(l,getll(l,s.second-2),le);
		s=getl2(r,lca);
		if(s.second>=2)_t1.modify(r,getll(r,s.second-2),le);
	}
	dfs2(1,0);
	dfs(1,0,LLONG_MIN/4);
	printf("%lld\n",ans);
}
signed main(){
	gs();
	return 0;
}
```
