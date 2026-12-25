模拟赛时做法，做烦了勿喷。

设 $ans_u$ 为以 $u$ 节点为领导的答案，最终第一问取 $ans_u$ 中最大值，第二问是 $ans_u-c_u$，$c_u$ 为 $u$ 子树内与 $u$ 颜色相同的点的个数。

我们要知道 $u$ 子树内每个 $dep$ 的节点个数，以及对于整棵树每个 $dep$，$l_v=l_u$ 的 $v$ 的数量，然后对于每层取 $\min$ 相加。

前者使用长剖不难求出，后者直接全局 `map`，问题在于合并。发现如果有 $u$ 是 $v$ 的祖先，选 $u$ 一定强于选 $v$，我们只用计算 $u$ 的答案，并且我们只需要枚举存在 $l_v=l_u$ 的深度。

复杂度浅证一下，因为对于一个拥有 $x$ 个点的颜色，我们至多产生 $x^2$ 个枚举，而我们只用算最浅的点，各个点的子树互不相交，所以真正枚举的数量是 $\min(x^2,n)$，那么当 $k=x=\sqrt n$ 取复杂度上界 $O(n\sqrt n)$。

子树内数颜色直接 dfs 序加主席树，总复杂度 $O(n\log n+n\sqrt n)$。

但是好像不取最浅点也可以过，不知道是数据弱了还是复杂度也是对的。

```cpp
#include<bits/stdc++.h>
#define mid (l+r>>1)
using namespace std;
const int N=2e5+5,F=1e9;
int n,k,a[N],fa[N];
int dep[N],len[N],son[N];
int vc[N],isp[N],ans[N],ans1,ans2=F;
int f[N*10],*g[N],*G=f;
int dfn[N],nfd[N],cnt,rt[N],tot;
struct node{int l,r,w;}t[10000000];
vector<int> e[N];
vector<pair<int,int> >c[N];
map<int,int> col[N];
void upd(int&p,int lp,int l,int r,int x){
	t[p=++tot]=t[lp],++t[p].w;if(l==r)return;
	if(x<=mid)upd(t[p].l,t[lp].l,l,mid,x);
	else upd(t[p].r,t[lp].r,mid+1,r,x);
}int ask(int p,int q,int l,int r,int x){
	if(l==r)return t[q].w-t[p].w;
	if(x<=mid)return ask(t[p].l,t[q].l,l,mid,x);
	return ask(t[p].r,t[q].r,mid+1,r,x);
}void dfs(int u){
	++col[a[u]][dep[u]];
	if(!vc[a[u]])isp[u]=1;
	++vc[a[u]],dfn[u]=++cnt;
	upd(rt[dfn[u]],rt[dfn[u]-1],1,k,a[u]);
	for(int v:e[u])if(v!=fa[u]){
		dep[v]=dep[u]+1,dfs(v);
		if(len[v]>len[son[u]])son[u]=v;
	}len[u]=len[son[u]]+1;
	--vc[a[u]],nfd[u]=cnt;
}void dfs1(int u){
	++g[u][0];
	if(son[u])g[son[u]]=g[u]+1,dfs1(son[u]);
	for(int v:e[u])if(v!=fa[u]&&v!=son[u]){
		g[v]=G,G+=len[v]*2,dfs1(v);
		for(int i=0;i<=len[v];++i)
			g[u][i+1]+=g[v][i];
	}if(!isp[u])return;
	auto x=lower_bound(c[a[u]].begin(),c[a[u]].end(),make_pair(dep[u],0));
	while(x!=c[a[u]].end()){
		if((*x).first-dep[u]>len[u])break;
		ans[u]+=min(g[u][(*x).first-dep[u]],(*x).second);
		++x;
	}
}signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;++i)
		cin>>a[i],++a[i];
	for(int i=2;i<=n;++i)
		cin>>fa[i],++fa[i],
		e[fa[i]].push_back(i);
	dfs(1);
	for(int i=1;i<=k;++i)
		for(map<int,int>::iterator it=col[i].begin();it!=col[i].end();++it)
			c[i].push_back({it->first,it->second});
	g[1]=G,G+=len[1]*2,dfs1(1);
	for(int i=1;i<=n;++i){
		if(ans[i]>ans1)ans1=ans[i],ans2=ans[i]-ask(rt[dfn[i]-1],rt[nfd[i]],1,k,a[i]);
		else if(ans[i]==ans1)ans2=min(ans2,ans[i]-ask(rt[dfn[i]-1],rt[nfd[i]],1,k,a[i]));
	}cout<<ans1<<' '<<ans2<<'\n';
	return 0;
}
```
