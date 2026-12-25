你考虑建图跑一遍缩点，但由于一个点只能选一种转化所以 SCC 内并非单纯的无穷多。可以描述为以下情况：

考虑一个有值的点：若其存在一种转化生成至少两个本 SCC 的点，那么本 SCC 可以到达无穷；若其存在一种转化生成一个本 SCC 的点和若干外界点，则这些外界点及它们的可达点均可到达无穷；剩下的转化只有两种，要么全部连向外界点，要么只有一条边并连向本 SCC 的点。

考虑维护每个 SCC 内的点能否无限生成，额外打一个标记即可，直接按上述规则更新，同时将其所有后继均设作无限，每个点只会被打一次。此外，若不可无限生成，其只会经过“全部连向外界点”的转移，对此建图逆拓扑序 DP 维护 $f(i,j)$ 表示一个 $i$ 能生成几个 $j$，同时动态维护 $h(x)$ 表示不考虑无限前提下 $x$ 的生成个数，在一个 SCC 确定后用其 $f$ 更新所有点的 $g$ 即可。

要开 `__int128`。复杂度 $O(n^2m)$。

```cpp
const int N=105,M=1005;

int n,m;
int c[N],s[N];
struct node{int a,k;vec<int> b;}ns[M];

vec<int> g[N];

int dcnt,dfn[N],low[N];
int stk[N],top,ins[N];
int scnt,scc[N];
void tarjan(int x){
	dfn[x]=low[x]=++dcnt;
	stk[++top]=x,ins[x]=1;
	for(auto y:g[x])
		if(!dfn[y])tarjan(y),chmin(low[x],low[y]);
		else if(ins[y])chmin(low[x],dfn[y]);
	if(low[x]>=dfn[x]){
		++scnt;
		while(1){
			int u=stk[top--];
			ins[u]=0,scc[u]=scnt;
			if(u==x)break;
		}
	}
}
int cif[N],dif[N];
vec<int> tif[N],pif[N];
vec<int> G[N];int dg[N];

int q[N],hd=1,tl=0;
i128 f[N][N],h[N];

il void check(int x){
	sto int q[N],hd,tl;hd=1,tl=0;
	if(dif[x]||!h[x])return;
	if(cif[x])dif[q[++tl]=x]=1;
	for(auto y:tif[x])if(!dif[y])dif[q[++tl]=y]=1;
	while(hd<=tl){
		int x=q[hd++];
		for(auto y:pif[x])if(!dif[y])dif[q[++tl]=y]=1;
		for(auto y:tif[x])if(!dif[y])dif[q[++tl]=y]=1;
	}
}

vec<int> zs[N];

void INIT(){}
void MAIN(){
	read(n,m);
	rep(i,1,n)read(c[i]);
	rep(i,1,m){
		read(ns[i].a,ns[i].k);
		ns[i].b.resize(ns[i].k);
		repl(j,0,ns[i].k)read(ns[i].b[j]),g[ns[i].a].pub(ns[i].b[j]);
	}
	rep(i,1,n)if(!dfn[i])tarjan(i);
	rep(i,1,m){
		int cnt=0;zs[scc[ns[i].a]].pub(i);
		for(auto b:ns[i].b)if(scc[ns[i].a]==scc[b])++cnt;
		if(!cnt){
			for(auto b:ns[i].b)G[scc[b]].pub(scc[ns[i].a]),++dg[scc[ns[i].a]],pif[scc[ns[i].a]].pub(scc[b]);
		}else if(cnt==1){
			for(auto b:ns[i].b)if(scc[b]!=scc[ns[i].a])tif[scc[ns[i].a]].pub(scc[b]);
		}else{
			cif[scc[ns[i].a]]=1;
			for(auto b:ns[i].b)if(scc[b]!=scc[ns[i].a])pif[scc[ns[i].a]].pub(scc[b]);
		}
	}
	rep(i,1,n)s[scc[i]]+=c[i];
	rep(i,1,scnt)if(!dg[i])q[++tl]=i;
	while(hd<=tl){
		int x=q[hd++];f[x][x]=1;
		for(auto i:zs[x]){
			int cnt=0;
			for(auto b:ns[i].b)if(scc[ns[i].a]==scc[b])++cnt;
			sto i128 tf[N];rep(j,1,scnt)tf[j]=0;
			if(!cnt){
				for(auto b:ns[i].b)
					if(!dif[scc[b]])rep(j,1,scnt)tf[j]+=f[scc[b]][j];
				rep(j,1,scnt)chmax(f[x][j],tf[j]);
			}
		}
		rep(y,1,scnt)h[y]+=s[x]*f[x][y],check(y);
		for(auto y:G[x])if(!--dg[y])q[++tl]=y;
	}
	rep(i,1,n)dif[scc[i]]?put("infinity"):put(h[scc[i]]);
}
```
