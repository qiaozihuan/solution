## 题意描述
给定一棵 $n$ 个点的树，以 $1$ 为根，以及 $n$ 的排列 $s$ 表示点权。每天树根将消失，根的儿子中点权最大的点成为新根。

$q$ 次询问，每次给定点 $v$，求出若将恰好一个点拉黑（即将其的点权变成 $0$）后，点 $v$ 成为树根的最小天数。

$n\le 3\times10^5$。

## 题解
首先我们预处理出，如果没有拉黑，每个点将在几天后成为树根，并将等待时间记作排名 $rk_i$。这可以用大根堆来维护。每次把堆顶取出，并将其儿子压入堆中即可。

考虑拉黑会产生什么影响。拉黑一个点后，以该点为根的子树将会被强制放到最后几天才能成为树根。也就是说，如果点 $u$ 拉黑了点 $v$，点 $u$ 能提早「子树 $v$ 内排名比 $u$ 靠前的点的个数」天成为树根。但是，点 $u$ 不能拉黑从根到 $u$ 的路径上的点（除非没有其他点能拉黑了），否则拉黑也会影响到 $u$。

形式化地说，现在题意就成了这样：
> 给定一棵 $n$ 个点的树，以 $1$ 为根，以及 $n$ 的排列 $rk$ 表示点权。对于每个 $u$，求
> $$rk_u-\max_{v不是u的祖先}\sum_{w属于子树v}[rk_w<rk_u]$$
> $n\le 3\times10^5$。

直接做是 $O(n^2q)$ 的，可以获得 $32$ 分。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,p[300010],s[300010],rk[300010],cnt,x,ans;
vector<int> e[300010];
priority_queue<pair<int,int> > pq;
int dfs(int u,int val){
	int res=(rk[u]<val);
	for(int v:e[u])
		res+=dfs(v,val);
	return res;
}
int main(){
	scanf("%d%d",&n,&q);
	for(int i=2;i<=n;i++){
		scanf("%d",&p[i]);
		e[p[i]].push_back(i);
	}
	for(int i=1;i<=n;i++) scanf("%d",&s[i]);
	pq.push({s[1],1});
	while(!pq.empty()){
		int u=pq.top().second;
		rk[u]=cnt++;
		pq.pop();
		for(int v:e[u]) pq.push({s[v],v});
	}
	while(q--){
		scanf("%d",&x);
		ans=0;
		int u=x;
		while(u!=1){
			int fa=p[u];
			for(int v:e[fa])
				if(v!=u)
					ans=max(ans,dfs(v,rk[x]));
			u=fa;
		}
		printf("%d ",rk[x]-ans);
	}
}
```

## 树链剖分优化
我们发现上面做法瓶颈在于，$\sum_{w属于子树v}[rk_w<rk_u]$ 很难统计，思考如何转换。

考虑离线询问。设 $f_v=\sum_{w属于子树v}[rk_w<rk_u]$。我们按 $rk$ 从小到大的顺序访问每个点，这样在当前节点 $u$ 之前访问的 $w$ 都满足 $rk_w<rk_u$。访问完点 $u$ 后，把它到根的路径上每个点的 $f$ 都加 $1$。

还有一个问题，在询问 $f$ 的最大值时我们应该排除掉所有 $u$ 的祖先。这好办，只需要在询问前临时把从 $u$ 到根路径上所有 $f$ 减去 $\infin$，询问后再加回来就好了。

时间复杂度 $O(n\log^2n+q)$，可以获得 $100$ 分。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct seg{
	seg *ls,*rs;
	int l,r,lazy,mx;
	seg(int L,int R):ls(0),rs(0),l(L),r(R),lazy(0),mx(0){}
	bool in(int L,int R){
		return L<=l&&r<=R;
	}
	bool out(int L,int R){
		return R<l||L>r;
	}
	void tag(int val){
		lazy+=val;
		mx+=val;
	}
	void pushdown(){
		if(!ls){
			int mid=l+r>>1;
			ls=new seg(l,mid);
			rs=new seg(mid+1,r);
		}
		ls->tag(lazy),rs->tag(lazy);
		lazy=0;
	}
	void upd(int L,int R,int val){
		if(L>R) swap(L,R);
		if(out(L,R)) return;
		if(in(L,R)) tag(val);
		else{
			pushdown();
			ls->upd(L,R,val),rs->upd(L,R,val);
			mx=max(ls->mx,rs->mx);
		}
	}
	int query(){
		return mx;
	}
};
#define N 300010
int n,q,p[N],s[N],rk[N],cnt,x,ans[N],inf=0x3f3f3f3f;
priority_queue<pair<int,int> > pq;
int siz[N],dep[N],son[N],dfn[N],dfsclc,top[N];
vector<int> e[N];
seg *root;
void dfs1(int u){
	siz[u]=1;
	for(int v:e[u]){
		dep[v]=dep[u]+1;
		dfs1(v);
		siz[u]+=siz[v];
		if(siz[v]>siz[son[u]]) son[u]=v;
	}
}
void dfs2(int u,int top){
	dfn[u]=++dfsclc;
	::top[u]=top;
	if(son[u]) dfs2(son[u],top);
	for(int v:e[u])
		if(v!=son[u])
			dfs2(v,v);
}
void upd_chain(int u,int v,int val){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		root->upd(dfn[top[u]],dfn[u],val);
		u=p[top[u]];
	}
	root->upd(dfn[u],dfn[v],val);
}
int main(){
	scanf("%d%d",&n,&q);
	for(int i=2;i<=n;i++){
		scanf("%d",&p[i]);
		e[p[i]].push_back(i);
	}
	dfs1(1);
	dfs2(1,1);
	root=new seg(1,n);
	for(int i=1;i<=n;i++) scanf("%d",&s[i]);
	pq.push({s[1],1});
	while(!pq.empty()){
		int u=pq.top().second;
		rk[u]=cnt++;
		pq.pop();
		for(int v:e[u]) pq.push({s[v],v});
		upd_chain(1,u,-inf);
		ans[u]=rk[u]-max(0,root->query());
		upd_chain(1,u,inf+1);
	}
	while(q--){
		scanf("%d",&x);
		printf("%d ",ans[x]);
	}
}
```
