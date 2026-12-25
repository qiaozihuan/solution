# [P5168 xtq玩魔塔](https://www.luogu.com.cn/problem/P5168)
## Description
给定一个 $n$ 个点，$m$ 条边的简单无向连通图。  
边 $(u,v)$ 有边权 $w$，点 $u$ 有颜色 $a_u$。

有 $q$ 次操作，分为三种类型。  
1. 修改一个点的颜色。
2. 查询 $u,v$ 所有路径上最大边权的最小值。
3. 查询从 $u$ 出发，只走权值 $\leq x$ 的边，能到达的连通块中所有点的颜色种类数。
## Solution
分析操作 2、3，最大边权最小以及只走权值 $\leq x$ 的边的连通块，容易想到建出来 Kruskal 最小重构树。

这样问题就变成了求两点在重构树上 LCA 的点权以及查询重构树一个子树的颜色种类数。

把重构树建出来，求 LCA 是简单的。  

对于操作 3，查询的子树的根节点是 $u$ 满足点权 $\leq x$ 的祖先中深度最小的一个，可以挂到节点上离线做。  
具体地，在重构树上 dfs 的时候维护到根路径的一个栈，处理点上面的询问直接在栈上面二分就行。

找到子树之后就是带修子树数颜色，用 dfs 序拍到区间上就是带修区间数颜色，直接 cdq 即可。

时间复杂度 $O(m \log m+(n+q) \log^2 (n+q))$。   
空间复杂度 $O(n+m+q)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=2e5+5,M=3e5+5,V=4e5+5,T=1.5e6+5;
int n,m,q;
int a[N];
int ope[N],ox[N],oy[N];
int anc[N];
int ans[N];
int b[V],tot;
struct edge{
	int u,v,w;
}e[M];
int cnt;
int se[N];
int find(int x){
	return x==se[x]?x:se[x]=find(se[x]);
}
int ls[N],rs[N];
int col[N];
int wt[N];
int in[N],out[N],dfn;
int fa[N],dep[N],sz[N];
int stk[N],tp;
int top[N];
vector<pair<int,int>> qry[N];
struct op{
	int p,x,typ,id;
}o[T];
int ct;
int pre[N];
set <int> s[V];
void upd(int p){
	int x=col[p];
	o[++ct]={p,pre[p],-1,0};
	auto it=s[x].lower_bound(p);
	if(it==s[x].begin()) pre[p]=0;
	else pre[p]=*--it;
	o[++ct]={p,pre[p],1,0};
}
void dfs(int u){
	in[u]=dfn+1;
	dep[u]=dep[fa[u]]+1;
	sz[u]=1;
	stk[++tp]=u;
	if(!ls[u]&&!rs[u]){
		++dfn;
		int x=a[u];
		col[dfn]=x;
		pre[dfn]=s[x].empty()?0:*prev(s[x].end());
		s[x].insert(dfn);
		o[++ct]={dfn,pre[dfn],1,0};
		for(auto [x,i]:qry[u]){
			int L=1,R=tp+1;
			while(L<R){
				int mid=(L+R)>>1;
				if(wt[stk[mid]]<=x) R=mid;
				else L=mid+1;
			}
			anc[i]=stk[L];
		}
	}
	else{
		dfs(ls[u]);
		dfs(rs[u]);
		sz[u]+=sz[ls[u]]+sz[rs[u]];
	}
	stk[tp--]=0;
	out[u]=dfn;
}
int lca(int u,int v){
	while(top[u]!=top[v]) dep[top[u]]>dep[top[v]]?u=fa[top[u]]:v=fa[top[v]];
	return dep[u]<dep[v]?u:v;
}
int t[N];
void add(int p,int x){
	++p;
	while(p) t[p]+=x,p&=p-1;
}
int sum(int p){
	++p;
	int res=0;
	while(p<=dfn) res+=t[p],p+=p&-p;
	return res;
}
void cdq(int l,int r){
	if(l==r) return;
	int mid=(l+r)>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	int j=l;
	rep(i,mid+1,r){
		while(j<=mid&&o[j].p<=o[i].p){
			if(o[j].typ) add(o[j].x,o[j].typ);
			++j;
		}
		if(o[i].id) ans[o[i].id]-=sum(o[i].x);
	}
	rep(i,l,j-1) if(o[i].typ) add(o[i].x,-o[i].typ);
	inplace_merge(o+l,o+mid+1,o+r+1,[](const op &x,const op &y){return x.p<y.p;});
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	rep(i,1,n) cin>>a[i],b[++tot]=a[i];
	rep(i,1,m) cin>>e[i].u>>e[i].v>>e[i].w;
	sort(e+1,e+m+1,[](edge x,edge y){return x.w<y.w;});
	rep(u,1,n*2) se[u]=u;
	cnt=n;
	rep(i,1,m){
		int u=find(e[i].u),v=find(e[i].v),w=e[i].w;
		if(u==v) continue;
		fa[u]=fa[v]=se[u]=se[v]=++cnt;
		ls[cnt]=u,rs[cnt]=v;
		wt[cnt]=w;
	}
	rep(i,1,q){
		cin>>ope[i]>>ox[i]>>oy[i];
		if(ope[i]==1) b[++tot]=oy[i];
		if(ope[i]==3) qry[ox[i]].push_back({oy[i],i});
	}
	sort(b+1,b+tot+1);
	rep(u,1,n) a[u]=lower_bound(b+1,b+tot+1,a[u])-b;
	rep(i,1,q) if(ope[i]==1) oy[i]=lower_bound(b+1,b+tot+1,oy[i])-b;
	dfs(cnt);
	top[cnt]=cnt;
	per(u,cnt,n+1){
		int h,l;
		if(sz[ls[u]]>sz[rs[u]]) h=ls[u],l=rs[u];
		else h=rs[u],l=ls[u];
		top[h]=top[u];
		top[l]=l;
	}
	rep(i,1,q){
		int u=ox[i],x=oy[i];
		if(ope[i]==1){
			int p=in[u],y=col[p];
			s[y].erase(p);
			auto it=s[y].upper_bound(p);
			if(it!=s[y].end()) upd(*it);
			y=col[p]=x;
			s[y].insert(p);
			upd(p);
			it=s[y].upper_bound(p);
			if(it!=s[y].end()) upd(*it);
		}
		else if(ope[i]==2) ans[i]=wt[lca(u,x)];
		else{
			int y=anc[i];
			if(y) o[++ct]={out[y],in[y],0,i},ans[i]=out[y]-in[y]+1;
		}
	}
	cdq(1,ct);
	rep(i,1,q) if(ope[i]!=1) cout<<ans[i]<<'\n';
	return 0;
}
```
