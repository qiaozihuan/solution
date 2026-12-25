本题正常做法是传递闭包后转化为不交路径点覆盖或者最大权闭合子图做法。

本题解给出另一种不用求传递闭包的傻子写法：

由于求最小可交路径覆盖，是相对于点的，考虑相对于边的覆盖：

拆点成边，钦定每个点 `In->Out` 的边流量至少为 $1$，原图的边无限制，上下界最小流即可。

省去了求传递闭包，可以跑 $n=10^4,m=10^5$ 以上的数据。

正确性显然。

```cpp

#include<bits/stdc++.h>
using namespace std;
const int inf=1e9+7;
const int N=5e5+5;
const int M=5e5+5;
struct edge{
	int u,v,nxt;
	int c;
};
int col[N],tc=0,m;
namespace graph1{
	edge g[M];
	int head[N],tote=0;
	void ae(int u,int v,int op){g[++tote]=(edge){u,v,head[u],op};head[u]=tote;}
	int dfn[N],low[N],tdfn=0;
	int stk[N],top=0;
	void Tarjan(int u){
		dfn[u]=low[u]=++tdfn;
		stk[++top]=u;
		for(int e=head[u],v;e;e=g[e].nxt){
			v=g[e].v;
			if(!dfn[v])Tarjan(v),low[u]=min(low[u],low[v]);
			else if(!col[v])low[u]=min(low[u],dfn[v]);
		}
		if(low[u]==dfn[u]){
			col[u]=++tc;
			while(stk[top]!=u)
				col[stk[top--]]=tc;
			top--;
		}
	}
}
int totn=0;
namespace graph2{
	edge g[M];
	int head[N],tote=1;
	void ae(int u,int v,int c){g[++tote]=(edge){u,v,head[u],c};head[u]=tote;}
	void Ae(int u,int v,int c){ae(u,v,c),ae(v,u,0);}
	int totn=0;
	int S,T;
	int dep[N],thead[N],que[N],hd=1,tl=0;
	bool bfs(){
		for(int i=1;i<=totn;i++)thead[i]=head[i],dep[i]=0;
		int u;
		dep[S]=1,que[hd=tl=1]=S;
		while(hd<=tl){
			u=que[hd++];
			for(int e=head[u],v;e;e=g[e].nxt){
				v=g[e].v;if(dep[v]||!g[e].c)continue;
				dep[v]=dep[u]+1,que[++tl]=v;
			}
		}
		return dep[T];
	}
	int dfs(int u,int F){
		if(!F||u==T)return F;
		int rf=0,tmp;
		for(int e=thead[u],v;F&&e;e=g[e].nxt){
			v=g[e].v;thead[u]=e;if(!g[e].c||dep[v]!=dep[u]+1)continue;
			tmp=dfs(v,min(F,g[e].c)),F-=tmp,rf+=tmp,g[e].c-=tmp,g[e^1].c+=tmp;
		}
		return rf;
	}
	int dinic(){
		int res=0;
		while(bfs())res+=dfs(S,inf);
		return res;
	}
	int inflow[N],outflow[N];
	int te=0;
	int s,t;
#define In(x) (x)
#define Out(x) (x+tc)
	bool V[N];
	void init(){
		totn=(tc<<1)+2;
		s=(tc<<1)+1,t=(tc<<1)+2;
		for(int c1,c2,u,v,e=1;e<=m;e++){
			u=col[graph1::g[e].u],v=col[graph1::g[e].v];
			if(u==v)V[u]=1;
		}
		for(int i=1,u,v,c1,c2;i<=tc;i++){//拆点连边
			u=In(i),v=Out(i);
			c1=0,c2=inf;
			if(V[i])c1=1;
			Ae(u,v,c2-c1);
			inflow[v]+=c1;
			outflow[u]+=c1;
			Ae(s,In(i),inf);
			Ae(Out(i),t,inf);
		}
		for(int c1,c2,u,v,e=1;e<=m;e++){
			u=col[graph1::g[e].u],v=col[graph1::g[e].v];
			if(u==v)continue;
			u=Out(u),v=In(v);
			c1=0,c2=inf;
			if(graph1::g[e].c)c1=1;
			Ae(u,v,c2-c1);
			inflow[v]+=c1;
			outflow[u]+=c1;
		}
		Ae(t,s,inf);
		te=tote;
		S=++totn,T=++totn;
		for(int u=1,dif;u<=tc*2+2;u++){
			dif=inflow[u]-outflow[u];
			if(dif>=0)Ae(S,u,dif);
			else Ae(u,T,-dif);
		}
	}
	void work(){
		dinic();
		int res=g[te].c;
		for(int e=te-1;e<=tote;e++)g[e].c=0;
		S=t,T=s;
		res-=dinic();
		printf("%d",res);
	}
}
int n;
void init(){
	int u,v,op;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++){
		scanf("%d%d",&u,&v);
		op=0;
		graph1::ae(u,v,op);
	}
	for(int i=1;i<=n;i++){
		u=v=i;
		op=1;
		graph1::ae(u,v,op);
	}
	m+=n;
	for(int i=1;i<=n;i++)
	if(!graph1::dfn[i])graph1::Tarjan(i);
}
void work(){
	graph2::init();
	graph2::work();
}
int main(){
	init();
	work();
	return 0;
}

```
