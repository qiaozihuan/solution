经典套路缝合题。

先考虑如何求出所有 $f_r$ 的初始值。本质上 $f_r$ 表示以 $r$ 为根时，满足 $1\le i<j \le n$ 且 $a_j$ 是 $a_i$ 祖先的数量。对于树上任意一对存在祖孙关系的节点 $u,v$，如果 $pos_u>pos_v$ 就会产生贡献。固定根节点时其实就是树上逆序对问题，用树状数组可以简单维护。

接下来考虑如何快速求出所有初始的 $f_r$。我们先钦定节点 $1$ 为根求出 $f_1$，然后用换根 DP 的思路求出其他点的值。具体操作：当 $u$ 换根到 $w$ 时，我们失去的危险度为：$\sum_{x\in subtree(w)}[pos_u>pos_x]$，新增的危险度为：$\sum_{y \notin subtree(w)}[pos_w>pos_y]$。这部分我们可以转化为经典树上扫描线，即预处理出所有需要交换的 $u,v$，离线成询问的形式再跑一遍 DFS 求出。

最后是交换操作的处理。我们设每次交换的节点为 $u,v$,要影响的根节点为 $r$，由于本身 $u,v$ 的访问顺序相邻，所以对其他节点不产生影响，只需要考虑 $u,v$ 本身：

当 $v$ 是 $u$ 的祖先时，交换前 $pos_u<pos_v$，交换后 $pos_v<pos_u$，产生的影响为 $\Delta f_r=-1$。

当 $u$ 是 $v$ 的祖先时，交换前不产生危险度，交换后产生，$\Delta f_r=1$。

当 $u,v$ 没有祖孙关系时，不产生影响。

于是我们只需要考虑什么样的 $r$ 可以让 $v$ 成为 $u$ 的祖先。当 $v$ 本身在原树上不是 $u$ 祖先时，只有 $subtree(v)$ 部分。当 $v$ 是 $u$ 祖先时，设 $w$ 为 $v$ 靠近 $u$ 一侧的儿子，则会影响的是整棵树去掉 $subtree(w)$ 部分。$w$ 我们可以用预处理倍增 LCA 的方式快速求出。

最终，我们可以对换根 DP 求出的 $f$ 数组建线段树，然后用区间修改维护每次交换操作即可。每次询问的答案即为根节点的最小值。总时间复杂度为 $O((n+q)\log n)$。

::::info[我是代码]
```cpp line-numbers
#include<bits/stdc++.h> 
const int N=2e5+5;
using ll=long long;
int n,q,a[N],p[N],t[N],ff[N][19];
std::vector<int> e[N];
int dfn[N],id[N],sz[N],ncnt,dep[N];
ll f[N],delta[N];

inline void add(int x,int v){
	for(;x<=n;x+=x&-x) t[x]+=v;
}
inline int sum(int x){
	int r=0;for(;x;x-=x&-x) r+=t[x];return r;
}
inline int queryrange(int l,int r){
	if(l>r) return 0;
	return sum(r)-sum(l-1); 
}

struct Query{
	int l,r,w;
};
std::vector<Query> Q[N];

void predfs(int x,int fa){
	dfn[x]=++ncnt;id[ncnt]=x;
	sz[x]=1;ff[x][0]=fa;dep[x]=dep[fa]+1;
	for(int i=1;i<=18;i++) ff[x][i]=ff[ff[x][i-1]][i-1];
	for(auto v:e[x]) if(v^fa){
		predfs(v,x);
		sz[x]+=sz[v];
		if(p[v]>1) Q[p[v]-1].push_back({dfn[v],dfn[v]+sz[v]-1,v});
		if(p[x]>1) Q[p[x]-1].push_back({dfn[v],dfn[v]+sz[v]-1,v});
		delta[v]+=p[v]-1;
	}
}

void dfs(int x,int fa){
	f[1]+=queryrange(p[x],n);
	add(p[x],1);
	for(auto v:e[x]) if(v^fa)
		dfs(v,x);
	add(p[x],-1);
}

void dfs2(int x,int fa){
	for(auto v:e[x]) if(v^fa){
		f[v]=f[x]+delta[v];
		dfs2(v,x);
	}
}

inline bool isfur(int x,int y){
	return dfn[x]<=dfn[y]&&dfn[y]<=dfn[x]+sz[x]-1;
}
inline int getchild(int anc,int y){
	for(int i=18;~i;i--){
		if(dep[anc]+(1<<i)<dep[y]) y=ff[y][i];
	}
	return y;
}

ll mi[N<<2],lz[N<<2];
#define mid (l+r>>1)
#define ls (x<<1)
#define rs (x<<1|1)

inline void pushup(int x){
	mi[x]=std::min(mi[ls],mi[rs]);
}
inline void tag(int x,int v){
	mi[x]+=v;lz[x]+=v;
}

inline void pushdown(int x){
	if(lz[x]){
		tag(ls,lz[x]);
		tag(rs,lz[x]);
		lz[x]=0;
	}
}

void build(int x,int l,int r){
	if(l==r) return mi[x]=f[id[l]],void();
	build(ls,l,mid);
	build(rs,mid+1,r);
	pushup(x);
}

void update(int x,int l,int r,int ql,int qr,int val){
	if(ql<=l&&r<=qr) return tag(x,val),void();
	pushdown(x);
	if(ql<=mid) update(ls,l,mid,ql,qr,val);
	if(qr>mid) update(rs,mid+1,r,ql,qr,val);
	pushup(x);
}


inline void update_com(int x,bool issub,int exchild,int val){
	if(issub) update(1,1,n,dfn[x],dfn[x]+sz[x]-1,val);
	else{
		if(dfn[exchild]>1)
			update(1,1,n,1,dfn[exchild]-1,val);
		if(dfn[exchild]+sz[exchild]<=n)
			update(1,1,n,dfn[exchild]+sz[exchild],n,val);
	}
}


int main(){
	std::ios::sync_with_stdio(0);std::cin.tie(0);
	std::cin>>n>>q;
	for(int i=1;i<=n;i++) std::cin>>a[i],p[a[i]]=i;
	for(int i=1,u,v;i<n;i++){
		std::cin>>u>>v;
		e[u].push_back(v);e[v].push_back(u);
	}
	predfs(1,1);
	for(int i=1;i<=n;i++){
		int u=a[i];
		add(dfn[u],1);
		for(auto qr:Q[i]){
			delta[qr.w]-=queryrange(qr.l,qr.r);
		}
	}
	std::fill(t,t+n+1,0);
	dfs(1,0);
	dfs2(1,0);
	build(1,1,n);
	std::cout<<mi[1]<<"\n";
	while(q--){
		int idx;std::cin>>idx;
		int u=a[idx],v=a[idx+1];
		if(isfur(u,v)){
			int w=getchild(u,v);
			update_com(u,0,w,1);
			update_com(v,1,0,-1);
		}else if(isfur(v,u)){
			int w=getchild(v,u);
			update_com(v,0,w,-1);
			update_com(u,1,0,1);
		}else{
			update_com(u,1,0,1);
			update_com(v,1,0,-1);
		}
		std::swap(a[idx],a[idx+1]);
		std::swap(p[u],p[v]);
		std::cout<<mi[1]<<"\n";
	}
}
```
::::
