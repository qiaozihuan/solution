[![](https://img.shields.io/badge/Luogu-P4311-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P4311)

## Solution

拿到这道题的一瞬间，我会了！简单的行列拆点，然后源点向行连的边边权是 $L_i$，列同理。然后跑一遍最小费用最大流就可以了。  
然后就死了。

为什么呢？因为 $L_i$ 的意思是至少的，而不是至多的。因此两种思路，一种是我不会的上下界网络流，另一种是更简单的，把流过这条边看成不选，然后 $m-L_i$ 就成至多不选有多少条边，就可做了。然后记得扣掉障碍。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
const int N=205;
struct node{int u,v,w,c;};
int n,m,k,x,y,s,t=201,q[N],flag[N],dis[N],tot,ans,a[N/2],b[N/2];
bool pd[N/2][N/2],vis[N];
vector<node> edges;
vector<int> e[N];
void add(int u,int v,int w,int c){
	edges.push_back({u,v,w,c});
	edges.push_back({v,u,0,-c});
	e[u].push_back(edges.size()-2);
	e[v].push_back(edges.size()-1);
}
bool SPFA(){
	memset(dis,0x3f,sizeof dis);
	q[(tot=1)]=s,dis[s]=0;
	while(tot){
		int u=q[tot--];
		vis[u]=0;
		for(auto to:e[u]){
			int v=edges[to].v;
			if(dis[v]>dis[u]+edges[to].c&&edges[to].w){
				dis[v]=dis[u]+edges[to].c;
				if(!vis[v]) q[++tot]=v,vis[v]=1;
			}
		}
	}
	return dis[t]<1e9;
}
int dfs(int u,int flow){
	if(u==t) return flow;
	int sum=0;
	vis[u]=1;
	for(int i = flag[u];i<e[u].size();i++){
        flag[u]=i;
		int v=edges[e[u][i]].v;
		if(!vis[v]&&dis[v]==dis[u]+edges[e[u][i]].c&&edges[e[u][i]].w){
			int tmp=dfs(v,min(flow,edges[e[u][i]].w));
			sum+=tmp,flow-=tmp,edges[e[u][i]].w-=tmp,edges[e[u][i]^1].w+=tmp,ans+=edges[e[u][i]].c*tmp;
			if(!flow) break;
		}
	}
	if(!sum) dis[u]=-1;
	vis[u]=0;
	return sum;
}
int dinic(){
	while(SPFA()){
		memset(flag,0,sizeof flag);
		dfs(s,1e9);
	}
	return ans;
}
int main(){
	cin>>n>>m>>k,ans=n*m-k;
	for(int i = 1;i<=n;i++) cin>>x,a[i]=m-x;
	for(int i = 1;i<=m;i++) cin>>x,b[i]=n-x;
	while(k--) cin>>x>>y,a[x]--,b[y]--,pd[x][y]=1;
	for(int i = 1;i<=n;i++)
		if(a[i]<0) return cout<<"JIONG!",0;
		else add(s,i,a[i],0);
	for(int i = 1;i<=m;i++)
		if(b[i]<0) return cout<<"JIONG!",0;
		else add(i+n,t,b[i],0);
	for(int i = 1;i<=n;i++)
		for(int j = 1;j<=m;j++)
			if(!pd[i][j])
				add(i,n+j,1,-1);
	cout<<dinic();
	return 0;
}
