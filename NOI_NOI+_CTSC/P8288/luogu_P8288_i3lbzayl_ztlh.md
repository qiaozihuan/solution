题外话：不知道高二还有没有机会参赛，我不想提前退役啊，，，

## Solution

将不属于任何一个系列的每个烟花单独视为一个系列，且自身为主烟花。

考虑每个不为主烟花的烟花 $p$（采用题面中的记法）：

- $p$ 对应烟花属于 $S_1$，则可将 $v_{p_1}$ 加上 $v_{i_p} - b_{i_p}$ 并去掉 $p$
- $p$ 对应烟花属于 $S_2$，则可将 $v_{i_p}$ 和 $b_{i_p}$ 加到 $p_1$ 的对应数值上并去掉 $p$

于是只需考虑所有主烟花，记为 $s_1,...,s_t$。$s_i$ 对应 $v_i$，$a_i$（取原 $a_i$ 所属系列的主烟花为新的 $a_i$）和 $b_i$。

若 $a_i=s_i$，令最终答案加上 $v_i - b_i$ 即可。

否则从 $s_i$ 向 $a_i$ 连边，边权为 $b_i$。注意到可以将边视为无向的，并合并反向边（如果存在）。不难发现边数小于等于点数，所以这是一个基环树+树的森林，连通块之间相互独立。目标是选取若干个点使得导出子图的点权和减边权和最大。

考虑任一个度数为 $1$ 的点 $s_i$，它仅有的一条边连向 $s_j$。

- 若 $s_j$ 被选择，则 $s_i$，$s_j$ 和边 $(s_i,s_j)$ 的最大贡献为 $x=v_j+\max(0,v_i-b_i)$
- 若 $s_j$ 未被选择，则 $s_i$，$s_j$ 和边 $(s_i,s_j)$ 的最大贡献为 $y=\max(0,v_i)$

将最终答案加上 $y$，并将 $v_j$ 替换为 $x - y$，就可消除 $s_i$ 的影响。

于是树的情况解决了，基环树被转化为一个简单环。对于每个环，任选一个点钦定它的状态（选或不选），再破环成链，类似上面树的情况计算最大答案，两种情况取较大值即可。

时间复杂度 $\mathcal{O}(n\log n)$，瓶颈在于同系列烟花合并时的并查集。

## Code

C++14 不吸氧平均每个点 $494.2\text{ms}$，C++20 吸氧平均每个点 $319.3\text{ms}$。但是有一说一码风很烂（

```cpp
#include<bits/stdc++.h>
#define N 500005
#define ll long long
using namespace std;
int n,m,t=0;
struct Fire {ll v,b; int a,c,f;} fr[N];
struct Node {ll val; int dg,vis;} nd[N];
struct Edge{
	int u,v; ll w;
	Edge(int u=0,int v=0,ll w=0): u(u),v(v),w(w) {}
};
vector<Edge> g[N];
inline void add(int u,int v,ll w){
	g[u].push_back(Edge(u,v,w));
	g[v].push_back(Edge(v,u,w));
}
int fa[N];
int find(int u){
	if(u==fa[u]) return u;
	return fa[u]=find(fa[u]);
}
int qu[N],tl;
ll ed[N];
ll ans=0;
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%lld%d%lld",&fr[i].v,&fr[i].a,&fr[i].b);
		fr[i].c=i; fr[i].f=0;
	}
	for(int i=1,k,p,x;i<=m;i++){
		scanf("%d%d",&p,&k);
		for(int j=1;j<=k;j++){
			scanf("%d",&x);
			fr[x].c=p;
		}
	}
	for(int i=1;i<=n;i++){
		if(fr[i].c==i){
			fr[i].f=++t;
			continue;
		}
		if(fr[i].c==fr[fr[i].a].c){
			fr[i].v-=fr[i].b;
			fr[i].b=0;
		}
		else if(fr[fr[i].a].c!=fr[fr[fr[i].c].a].c) fr[i].b=0;
		fr[fr[i].c].v+=fr[i].v; fr[fr[i].c].b+=fr[i].b;
	}
	for(int i=1;i<=t;i++){
		fa[i]=i;
		nd[i].dg=nd[i].vis=0;
	}
	for(int i=1;i<=n;i++){
		if(fr[i].c!=i) continue;
		if(fr[fr[i].a].c==i){
			fr[i].v-=fr[i].b;
			fr[i].b=0;
		}
		nd[fr[i].f].val=fr[i].v;
		if(fr[i].b){
			if(fr[fr[fr[fr[i].a].c].a].c==i){
				fr[i].b+=fr[fr[fr[i].a].c].b;
				fr[fr[fr[i].a].c].b=0;
			}
			add(fr[i].f,fr[fr[fr[i].a].c].f,fr[i].b);
			nd[fr[i].f].dg++; nd[fr[fr[fr[i].a].c].f].dg++;
			if(find(fr[i].f)!=find(fr[fr[fr[i].a].c].f))
				fa[find(fr[i].f)]=find(fr[fr[fr[i].a].c].f);
		}
	}
	ll x_,y_,tmp1,tmp2,w_,z_;
	for(int i=1,u;i<=t;i++){
		if(nd[i].vis==1) continue;
		if(nd[i].dg==0){
			ans+=nd[i].val;
			nd[i].vis=1;
			continue;
		}
		if(nd[i].dg>1) continue;
		u=i; x_=nd[i].val; y_=0; nd[u].vis=1;
		while(1){
			for(int j=1;j<g[u].size();j++){
				if(nd[g[u][j].v].vis==0){
					swap(g[u][0],g[u][j]);
					break;
				}
			}
			w_=g[u][0].w; nd[g[u][0].v].dg--; u=g[u][0].v;
			tmp1=x_; tmp2=y_;
			x_=nd[u].val+max(tmp2,tmp1-w_); y_=max(tmp1,tmp2);
			if(nd[u].dg>=2){
				ans+=y_; nd[u].val=x_-y_;
				break;
			}
			else if(nd[u].dg==0){
				ans+=max(x_,y_);
				nd[u].vis=1;
				break;
			}
			else nd[u].vis=1;
		}
	}
	Edge vv;
	for(int i=1;i<=t;i++){
		if(nd[i].vis==1) continue;
		qu[tl=1]=i; nd[i].vis=1;
		while(1){
			vv.v=-1;
			for(Edge v:g[qu[tl]]){
				if(nd[v.v].vis==0){
					vv=v;
					break;
				}
				else if(v.v==qu[1]) ed[tl]=v.w;
			}
			if(vv.v==-1) break;
			ed[tl]=vv.w; qu[++tl]=vv.v;
			nd[vv.v].vis=1;
		}
		w_=nd[qu[1]].val; z_=0; x_=nd[qu[2]].val; y_=0;
		for(int j=3;j<=tl;j++){
			tmp1=x_; tmp2=y_;
			x_=nd[qu[j]].val+max(tmp1-ed[j-1],tmp2);
			y_=max(tmp1,tmp2);
		}
		z_+=max(x_,y_);
		nd[qu[2]].val-=ed[1];
		nd[qu[tl]].val-=ed[tl];
		x_=nd[qu[2]].val; y_=0;
		for(int j=3;j<=tl;j++){
			tmp1=x_; tmp2=y_;
			x_=nd[qu[j]].val+max(tmp1-ed[j-1],tmp2);
			y_=max(tmp1,tmp2);
		}
		w_+=max(x_,y_); ans+=max(z_,w_);
	}
	printf("%lld\n",ans);
	return 0;
}
```
