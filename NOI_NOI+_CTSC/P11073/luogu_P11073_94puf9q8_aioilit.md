首先 SCC 缩点，得到一个有向无环图。我们思考在 DAG 上怎样的点是满足条件的。将题目限制转化一下，我们建出正图与反图，若某个点在两个图中能够到达的点集的并集为全集，则该点满足条件。具体地，我们跑正反图上分别跑一次拓扑排序，维护未进过栈的点集，记点 $x$ 在两次拓扑排序中维护的点集为 $A$ 和 $B$，若该点是当前栈中唯一的点，并且这两个点集和点 $x$ 能够覆盖整张图，则它是合法点。由于我们只关心点集的大小，所以不需要哈希集合内点的编号，直接简单处理即可。实现较为容易，时间复杂度线性。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define getchar()(p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<21],*p1=buf,*p2=buf;
inline int read()
{
    char c=getchar();int x=0;bool f=0;
    for(;!isdigit(c);c=getchar())f^=!(c^45);
    for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);
    if(f)x=-x;return x;
}
const int N=1000005,M=3000005;
int n,m;
struct Edge{
	int u,v;
}e[M<<1]; 
int cnt;
int siz[N];
int scc[N],dfn[N],low[N],scc_cnt,ck;
int stk[N],top;
vector<int> g[N];
void Tarjan(int u){
	dfn[u]=low[u]=++ck;
	stk[++top]=u;
	for(auto v:g[u]) {
		if(scc[v]) continue;
		if(!dfn[v]) Tarjan(v);
		low[u]=min(low[u],low[v]);
	} 
	if(low[u]^dfn[u]) return ;
	++scc_cnt;
	int it;
	do{
		scc[it=stk[top--]]=scc_cnt;
		++siz[scc_cnt];
	}while(it^u);
}
int deg[N];
vector<int> g2[N];
int ans;
int ok1[N],ok2[N],h1[N],h2[N];
void Solve(int *ok,int *h){
	top=0;
	for(int i=1;i<=scc_cnt;i++) if(!deg[i]) stk[++top]=i;
	int sum=n;
	while(top) {
		int u=stk[top--];
		sum-=siz[u];
		h[u]=sum;
		if(!top) ok[u]=1;
		for(auto v:g2[u])
			if(!--deg[v]) stk[++top]=v;
	}
}
int main(){
	n=read(); m=read();
	for(int i=1;i<=m;i++){
		e[i].u=read(),e[i].v=read();
		int u=e[i].u; int v=e[i].v;
		g[u].push_back(v);
	}
	for(int i=1;i<=n;i++) if(!dfn[i]) Tarjan(i);
	for(int i=1;i<=m;i++) {
		int u=e[i].u; int v=e[i].v;
		u=scc[u]; v=scc[v];
		if(u==v) continue;
		g2[u].push_back(v); 
		++deg[v];
	}
	Solve(ok1,h1);
	for(int i=1;i<=n;i++) g2[i].clear(),deg[i]=0;
	for(int i=1;i<=m;i++) {
		int u=e[i].u; int v=e[i].v;
		u=scc[u]; v=scc[v];
		if(u==v) continue;
		g2[v].push_back(u);
		++deg[u];
	}
	Solve(ok2,h2);
	for(int i=1;i<=scc_cnt;i++) if(ok1[i]&&ok2[i]&&h1[i]+h2[i]+siz[i]==n) ans+=siz[i];
	printf("%d",ans);
	return 0;
}
```
