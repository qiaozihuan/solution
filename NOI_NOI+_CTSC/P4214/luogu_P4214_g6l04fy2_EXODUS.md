# Part 1：前言

本文同时作为我的最小割树笔记，很抱歉笔者由于实力不够，并不能给出一个自然的想到最小割树的推导方式，而是通过介绍过程—证明正确性的方式给出最小割树的构建方式。

在这里评价一下最小割树：遇强则强，速度不详/kx。

# Part 2：正文

## 最小割树的定义

对于一张图 $G$，我们定义一颗有边权树 $T$ 为图 $G$ 的最小割树当且仅当其满足对于**任意**一对点对 $(u,v)$，其在 $T$ 上的简单路径上**边权最小值**为其在 $G$ 上的最小割。

## 最小割树的构造

最小割树以递归的方式构造。下文中，我们设当前的处理到的点集为 $V$，初始时，$V$ 为 $1$ 到 $n$ 中的全部点。

在每一步中，我们将在 $V$ 中任意选择两个不同的点 $(u,v)$，以 $u$ 为源点，$v$ 为汇点，求出其在 $G$ 中两点之间的最小割 $cut(u,v)$。然后我们在树 $T$ 中 $(u,v)$ 间连接一条边权为 $cut$ 的边，并将能从起点 $u$ 通过在残量网络上**未被割掉**的边到达的点划分到 $V_s$ 中，其余的划分到 $V_t$ 中，并递归构建 $V_s,V_t$。边界条件为 $|V|=1$。

容易发现，这样做连接出的一定是一颗树，证明可以考虑从边界倒序构建。

## 最小割树的证明

现在的问题转为，如何证明按上文中的方式构建的 $T$ 满足最小割树的性质。

> Lemma1：在一步划分中，设当前选中的的两个点为 $u,v$，对于任意两个点 $u'\in V_s,v'\in V_t$，一定有 $cut(u,v)\ge cut(u',v')$。

证明是容易的。若 $cut(u,v)<cut(u',v')$，则此时 $u'$ 和 $v'$ 一定没有被完全割断。这违反了 $V_s$ 和 $V_t$ 之间的点不能通过在残量网络上未被割掉的边到达的性质。

> Lemma2：对于任意三个点 $u,v,w$，有 $cut(u,v)\ge \min(cut(u,w),cut(w,v))$。

更加容易证明。利用最小割等于最大流这一性质，我们发现从 $u$ 到 $v$ 的最大流一定有一种流法是 $u\rightarrow w\rightarrow v$， 也就是说  $cut(u,v)\ge \min(cut(u,w),cut(w,v))$。

> Lemma3：对于任意 $n$ 个点 $p_1,p_2,\cdots,p_n$，有 $cut(p_1,p_n)\ge \min\limits_{i=1}^{n-1}cut(p_i,p_i+1)$。

本质上是对 Lemma2 的多次使用。

现在我们可以开始证明了。设 $u,v$ 为树上任意不同两点，$u',v'$ 为树上 $u,v$ 简单路径上的边权最小值的边的两端点，且 $u,v$ 间有边相连。首先使用 Lemma3，我们有 $cut(u,v)\ge cut(u',v')$。而根据 Lemma1 和最小割树的构建方式，我们知道做完最小割后一定有 $cut(u,v)\leq cut(u',v')$，故 $cut(u,v)=cut(u',v')$。

## 最小割树的时间复杂度

考虑每一条边都需要跑一次网络流，边有 $n-1$ 条，那么复杂度应当是 $O(n^3m)$，但这只是理论上界，由于网络流大部分跑不满，而且随机选点使得难以定向构造一张图卡掉，故这个东西跑的速度一般很快。

同时这个题也做完了，最小割树建出来后从每个点 bfs 求出最小割即可，时间复杂度 $O(n^3m)$。

尽管这个复杂度不怎么对，但是实测最慢点只有 1.5s。

# Part 3：代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define rep(i,l,r) for(int i(l);i<=(r);++i)
#define per(i,r,l) for(int i(r);i>=(l);--i)
#define eb emplace_back
#define Debug(...) fprintf(stderr,__VA_ARGS__)
int read(){
	int ans=0,flg=1;
	char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')flg=-1;ch=getchar();}
	while(isdigit(ch))ans=(ans<<3)+(ans<<1)+(ch^48),ch=getchar();
	return ans*flg;
}
template<typename T>
void read(T &x){
	x=0;T flg=1;
	char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')flg=-1;ch=getchar();}
	while(isdigit(ch))x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	x*=flg;
}
template<typename T,typename... Args>
void read(T &x,Args &...args){read(x),read(args...);}
const int N=3e3+7,M=2e4+7;
struct Dinic{
	struct edge{int to,nxt;int dis;}e[M<<1];
	int head[N],cur[N],dis[N],cnt,s,t;
	Dinic(){memset(head,-1,sizeof(head));cnt=0;}
	void add(int u,int v,int w){
		// Debug("%d %d %d\n",u,v,w);
		e[cnt].to=v;e[cnt].dis=w,e[cnt].nxt=head[u],head[u]=cnt++;
		e[cnt].to=u;e[cnt].dis=0,e[cnt].nxt=head[v],head[v]=cnt++;
	}
	bool bfs(){
		memset(dis,-1,sizeof(dis));dis[s]=0;
		queue<int>q;q.push(s);
		while(!q.empty()){
			int u=q.front();q.pop();
			for(int i=head[u],v;~i;i=e[i].nxt)
				if(!(~dis[v=e[i].to])&&e[i].dis)dis[v]=dis[u]+1,q.push(v);
		}return dis[t]!=-1;
	}
	int dfs(int u,int flow){
		if(u==t)return flow;
		int delta=flow;
		for(int i=cur[u],v;~i;i=e[i].nxt){
			cur[u]=e[i].nxt;v=e[i].to;
			if(dis[v]==dis[u]+1&&e[i].dis>0){
				int f=dfs(v,min(e[i].dis,delta));
				if(!f){dis[v]=-1;continue;}
				e[i].dis-=f,e[i^1].dis+=f,delta-=f;
				if(!delta)break;
			}
		}return flow-delta;
	}
	int dinic(){
		int ans=0;
		while(bfs()){
			memcpy(cur,head,sizeof(head));
			ans+=dfs(s,1e9);
		}return ans;
	}
}G;

int n,m,Q;
vector<tuple<int,int,int>>edge;
vector<pair<int,int>>g[N];
vector<int>S;
int ans[N];
set<int>res;

void solve(vector<int>&pnt){
	// for(auto u:pnt)Debug("%d ",u);Debug("\n");
	if((int)pnt.size()==1)return;
	G.s=pnt.back(),G.t=pnt.front();
	G.cnt=0;
	memset(G.head,-1,sizeof(G.head));
	for(auto [u,v,w]:edge)G.add(u,v,w),G.add(v,u,w);
	auto w=G.dinic();
	g[G.s].eb(G.t,w),g[G.t].eb(G.s,w);
	vector<int>l,r;
	for(auto x:pnt)
		if(G.dis[x]!=-1)l.eb(x);
		else r.eb(x);
	solve(l),solve(r);
}

void bfs(int s){
	memset(ans,0x3f,sizeof(ans));
	queue<int>q;q.push(s);
	while(!q.empty()){
		int u=q.front();q.pop();
		for(auto [v,w]:g[u])if(ans[v]==ans[N-1])ans[v]=min(ans[u],w),q.push(v);
	}
}


int main(){
	read(n,m);
	for(int i=1,u,v;i<=m;i++)read(u,v),edge.eb(make_tuple(u,v,1));
	for(int i=0;i<=n;i++)S.emplace_back(i);
	solve(S);
	int all=0;
	for(int u=1;u<=n;u++){bfs(u);for(int i=u+1;i<=n;i++)if(u!=i)all+=ans[i];}
	printf("%d\n",all);
	return 0;
}
```
