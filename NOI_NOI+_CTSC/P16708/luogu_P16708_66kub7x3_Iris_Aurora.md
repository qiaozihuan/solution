> 给定 $n$ 个点 $m$ 条边的无向连通图，定义每个点 $u$ 的颜色为 $d_u=\mathrm{dist}(1,u)$，即从 $1$ 号点到 $u$ 的最短路长度。
>
> 现在要从点 $A$ 走到点 $B$，求一条 $A\to B$ 路径，使得路径上出现的不同颜色数量最少。
>
> $2\le n\le 5\times 10^6,1\le m\le 5\times 10^6,1\le A,B\le n,A\not=B$，保证无重边，无自环。

据同学说 2log 可以过。

注：下文的所有点为 1-index。

设图中的一条边为 $(u,v)$，那么根据最短路的松弛，显然 $|d_u-d_v|\le 1$，那么图上的边只有两类：连接同一层的点、连接相邻两层的点。

然后考虑一条路径上的层数 $d_{v_0},d_{v_1},\cdots,d_{v_k}$，设路径上最小层数为 $L$ 最大层数为 $R$，由于每次层数变化量绝对值不超过 $1$，所以路径上经过的所有层一定构成区间 $[L,R]$。

定义 $G(L,R)$ 为只保留满足 $d_{u}\in [L,R]$ 的点以及这些点之间的边后得到的导出子图。

那么原问题等价于，找到长度最小的层数区间 $[L,R]$，使得 $A$ 和 $B$ 在 $G(L,R)$ 中连通，答案就是 $R-L+1$。

不妨设 $d_{A}\le d_{B}$，记 $s=d_{A},t=d_{B}$，一定有 $L\le s\le t\le R$。

也就是说左端点只能往 $s$ 以下拓展，右端点只能往 $t$ 以上拓展。

于是考虑对 $R$ 做扫描线，先固定 $R=t$ 求出最优的 $L$，再依次增加 $R$ 维护最优的 $L$。

令 $E_{1,d}=\{(u,v)|d_u=d_v=d\},E_{2,d}=\{(u,v)|d_u=d,d_{v}=d+1\}$。

考虑求 $R=t$ 时最优的 $L$：

我们希望记录不同层的每一次合并，于是定义 $nxt_x$ 表示第 $i+1$ 层中根为 $x$ 的连通块，加入第 $i$ 层后，合并到的连通块的根。

把所有 $x\to nxt_{x}$ 拉出来会形成一棵合并树（显然 $x,nxt_x$ 在不同的层且 $d_{nxt_x}=d_{x}-1$）。

我们维护两个并查集 $S,T$，其中 $S$ 只合并同一层内部的边，$T$ 在扫描到第 $i$ 层时维护 $G[i,t]$ 中的连通块。

考虑加入第 $i$ 层，先让 $S,T$ 均合并第 $i$ 层内部的边，然后再加入第 $i$ 层到第 $i+1$ 层的边，其中 $d_u=i,d_v=i+1$，我们把 $v$ 的连通块挂到 $u$ 下，这样每个连通块的根都在最低层。

令 $n_A$ 表示 $A$ 在 $G(s,t)$ 中连通块的根（这个根一定在最低层的点，也就是在第 $s$ 层，为什么不取同层因为 $[s,t]$ 在所有方案中都是可用的），$n_B$ 表示 $B$ 在 $G(t,t)$ 中连通块的根，先把 $n_B$ 跳 $d_B-d_A$ 次 $nxt$ 跳到 $n_A$ 所在层，如果 $n_A=n_B$ 那么已经合并成功，否则同时往下跳 $nxt$ 直到相等。

我们记录 $V_1,V_2$ 表示从第 $s/t$ 层走向相遇点前经过的节点（不包括相遇点），显然 $|V_2|\ge |V_1|$，设相遇于第 $L$ 层，初始答案就是 $ans=t-L+1=|V_2|+1$。

然后此时我们拓展 $R$：

此时最高层 $R$ 的点/边可能提前合并合并树上的一些节点，于是定义 $id_x$ 可以连通到的原合并树中的节点编号，对于 $d$ 不超过 $t$ 的点 $x$，令 $id_x=x$，而对于新加入的高层连通块 $x$，初始令 $id_x=0$。

同样维护两个集合 $S,T$，初始设 $T$ 等于原本的 $S$，即 $T$ 维护当前所有同层连通块，现在的 $S$ 维护原合并树节点在新路径作用下发生的合并，即哪些深度状态等价。

当扫描到右端点 $R=i$ 时，我们将第 $i$ 层内部的边加入 $T$，然后处理第 $i-1$ 层和第 $i$ 层之间的边，设 $u$ 为第 $i-1$ 层的连通块，$v$ 为新加入的第 $i$ 层连通块。

若 $id_v=0$，那么 $id_v$ 等于 $S$ 中 $id_u$ 所属连通块的根，否则 $id_v\not=0\land id_u\not=id_v$，那么新加入的高层连通块连通了原合并树的 $id_u,id_v$ 节点。

（发现 $id_v=0$ 时，被赋值到的 $id_u$，$u$ 都是第 $t$ 层的节点，所以所有 $id_u,id_v$ 都在同一层）。

然后我们从 $id_u,id_v$ 往下走 $nxt$ 进行合并，若 $id_u,id_v$ 连通，那么它们的父亲 $nxt_{id_u},nxt_{id_v}$ 也连通，不断合并 $id_u,id_v$，然后令 $id_u\to nxt_{id_u},id_v\to nxt_{id_v}$ 继续做，直到 $id_u=id_v$。

注意 $S$ 中不同层的节点始终不会合并，为了保证判断的正确性。

因为并查集的合并次数最多为 $n-1$，所以 $Upd$ 往上跳的总复杂度为 $\mathcal{O}(n)$。

然后我们检查 $V_1,V_2$ 最后加入的节点，如果它们已经在 $S$ 中连通，说明 $A,B$ 不需要到达原来的相遇点就能连通，将 $V_1,V_2$ 的末尾弹出。

当前答案就是 $|V_2|+(i-t)+1$，和 $ans$ 取 $\min$ 即可。

时间复杂度 $\mathcal{O}((n+m)\alpha(n))$。

```c++
#include"trip.h"
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 5e6 + 10;

int n,m,St,Ed,mxd=0;
int dis[MAXN],nxt[MAXN],id[MAXN];
vector<int>G[MAXN];
vector<int>V1,V2;
vector<PII>E1[MAXN],E2[MAXN];

struct DSU{
	int fa[MAXN];
	void init(){
		FL(i,1,n) fa[i]=i;
	}
	int find(int x){
		if(!x) return 0;
		int y=x;
		while(fa[y]!=y) y=fa[y];
		while(x!=y){
			int z=fa[x];
			fa[x]=y;
			x=z;
		}
		return y;
	}
	void merge(int x,int y){
		x=find(x),y=find(y);
		if(x==y) return ;
		fa[x]=y;
	}
}S,T;

void Upd(int u,int v){
	while(u&&v&&u!=v){
		int fu=S.find(nxt[u]),fv=S.find(nxt[v]);
		S.merge(u,v);
		u=fu,v=fv;
	}
}

int min_distinct(int N,int M,int A,int B,vector<int> U,vector<int> V){
	n=N,m=M,St=A+1,Ed=B+1;
	FL(i,0,m-1){
		int u=U[i]+1,v=V[i]+1;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	FL(i,1,n) dis[i]=-1;
	queue<int>q;
	dis[1]=1,q.push(1);
	while(!q.empty()){
		 int u=q.front();
		 q.pop();
		 for(int v:G[u])
		 	if(dis[v]==-1)
		 		dis[v]=dis[u]+1,q.push(v);
	}
	FL(i,1,n) mxd=max(mxd,dis[i]);
	if(dis[St]>dis[Ed]) swap(St,Ed);
	FL(i,0,m-1){
		int u=U[i]+1,v=V[i]+1;
		if(dis[u]>dis[v]) swap(u,v);
		if(dis[u]==dis[v]) E1[dis[u]].push_back({u,v});
		else E2[dis[u]].push_back({u,v});
	}
	S.init(),T.init();
	int nS=St;
	FR(i,dis[Ed],1){
		for(auto it:E1[i]){
			int u=it.first,v=it.second;
			S.merge(u,v),T.merge(u,v);
		}
		if(i!=dis[Ed]){
			for(auto it:E2[i]){
				int u=it.first,v=it.second;
				T.merge(v,u);
			}
			for(auto it:E2[i]){
				int u=it.first,v=it.second;
				nxt[S.find(v)]=T.find(u);
			}
		}
		if(i==dis[St]) nS=T.find(St);
	}
	int nT=S.find(Ed);
	FL(i,dis[St],dis[Ed]-1) V2.push_back(nT),nT=nxt[nT];
	while(nS!=nT)
		V1.push_back(nS),V2.push_back(nT),nS=nxt[nS],nT=nxt[nT];
	int ans=((int)V2.size()+1);
	T=S;
	FL(i,1,n) if(dis[i]<=dis[Ed]) id[i]=i;
	FL(i,dis[Ed]+1,mxd){
		for(auto it:E1[i]){
			int u=it.first,v=it.second;
			T.merge(u,v);
		}
		for(auto it:E2[i-1]){
			int u=it.first,v=it.second;
			u=T.find(u),v=T.find(v);
			if(!id[v])
				id[v]=S.find(id[u]);
			else if(S.find(id[v])!=S.find(id[u]))
				Upd(S.find(id[v]),S.find(id[u]));
		}
		while(!V1.empty()&&S.find(V1.back())==S.find(V2.back())) V1.pop_back(),V2.pop_back();
		ans=min(ans,((int)V2.size()+1)+i-dis[Ed]);
	}
	return ans;
}
```
