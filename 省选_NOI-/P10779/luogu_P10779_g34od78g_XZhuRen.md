仙人掌最大独立集板子，感觉应该降蓝。

状态同没有上司的舞会，考虑类似 Tarjan 的 dfs 方式。

由于仙人掌图的特性，由 $u$ 遍历到一个遍历过的点 $v$ 就说明两点在一个环上，且两点之间的所有点恰好构成了这个环。

不需要真的像 Tarjan 那样缩点找出点双，直接在遇到一个环的时候，强制钦定当前点 $u$，**选**或**不选**（不选不用钦定），从环底 $v$ 开始重新 DP 就好。

每个环被访问一次，最多有约 $2n$ 次访问，时间复杂度线性。

Code：


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
//仙人掌最大独立集
//考虑树上DP
//环顶端强制钦定分讨
//其他正常DP
//没了
//最多 2n 次访问，时间线性
struct edge{
	int u,v,nxt;
}E[N*2];
int head[N],tote=0;
void ae(int u,int v){
	E[++tote]=(edge){u,v,head[u]};
	head[u]=tote;
}
int n,m;
namespace tarjan{
	int fa[N];
	int dfn[N],low[N],tdfn=0;
	int f[N][2];
	bool vis[N];
	int g[N][2];//tmp
	int solve(int top,int bot){
		int u=fa[bot];
		int lst=bot;
		while(lst!=top){
			g[u][0]=f[u][0]-max(f[lst][0],f[lst][1]);
			g[u][1]=f[u][1]-f[lst][0];
			lst=u,u=fa[u];
		}
		g[bot][0]=f[bot][0];
		g[bot][1]=-N;
		lst=bot,u=fa[bot];
		while(lst!=top){
			g[u][0]+=max(g[lst][0],g[lst][1]);
			g[u][1]+=g[lst][0];
			lst=u,u=fa[u];
		}
		return g[top][1];
	}//返回f[u][1]的值
	void Tarjan(int u,int Fa){
		fa[u]=Fa;
		dfn[u]=low[u]=++tdfn;
		vis[u]=1;
		f[u][0]=0,f[u][1]=1;
		for(int e=head[u],v;e;e=E[e].nxt){
			v=E[e].v;if(v==Fa)continue;
			if(!vis[v]){
				Tarjan(v,u);
				low[u]=min(low[u],low[v]);
				f[u][0]+=max(f[v][0],f[v][1]);
				f[u][1]+=f[v][0];
			}else{
				low[u]=min(low[u],dfn[v]);
				if(dfn[v]>dfn[u])//返祖边
					f[u][1]=solve(u,v);
			}
		}
	}
}
void init(){
	int u,v;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++){
		scanf("%d%d",&u,&v);
		ae(u,v);ae(v,u);
	}
}
void work(){
	tarjan::Tarjan(1,0);
	printf("%d\n",max(tarjan::f[1][0],tarjan::f[1][1]));
}
int main(){
	init();
	work();
	return 0;
}
```
