考虑到行走过程中会产生的冰块很难整，这类在地图上的最优化问题应当想到**图论建模**。

具体地，我们发现，从一个格子移到相邻的一个格子，在没有冰块作为辅助的前提下，所需要的最小花费是 $2$ 步。这个结论的正确性是显然的，因为沿别的轨道走出一个 “U” 形也至少需要 $3$ 步。

进一步，我们发现，在不依赖地图内部已经存在的冰块的基础上，这种 “向相邻格子挪动” 的移动方式**构成了我们移动的基础**。不管起点和终点在什么位置，我们都只能通过一步步挪动走到终点。

所以第一种连边就是每个格子向相邻格子连边权为 $2$ 的边。

第二种连边是显然的，就是每个格子向上下左右能**一步走到**的在冰块旁边的格子连边，边权为 $1$。

连边后跑最短路即可。

::::info[注意边数在 $8\times10^6$ 左右]
```cpp
#include<bits/stdc++.h>
#define il inline
using namespace std;

constexpr int dx[4]{0,1,0,-1},dy[4]{1,0,-1,0}; 
constexpr int MAXN=1e6+5,MAXM=8e6+5;
int n,m,head[MAXN],tot,r1,c1,r2,c2;
bool a[1005][1005];
struct{
	int v,to,w;
}e[MAXM];
il void addedge(int u,int v,int w){
	e[++tot]={v,head[u],w};
	head[u]=tot;
}
il int id(int x,int y){
	return (x-1)*m+y;
}
int dis[MAXN];
bool vis[MAXN];
priority_queue<pair<int,int>>q;
il void dijkstra(int s){
	memset(dis,0x3f,sizeof dis);
	dis[s]=0;
	q.emplace(0,s);
	while(!q.empty()){
		int u=q.top().second;
		q.pop();
		if(vis[u]) continue;
		vis[u]=1;
		for(int i=head[u],v;i;i=e[i].to)
			if(dis[v=e[i].v]>dis[u]+e[i].w){
				dis[v]=dis[u]+e[i].w;
				q.emplace(-dis[v],v);
			}
	}
}

int main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		string s;
		cin>>s;
		for(int j=1;j<=m;j++) a[i][j]=s[j-1]=='#';
	}
	cin>>r1>>c1>>r2>>c2;
	if(r1==r2&&c1==c2) return cout<<"0\n",0;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			if(!a[i][j])
				for(int k=0;k<4;k++){
					int x=i+dx[k],y=j+dy[k];
					if(x<1||x>n||y<1||y>m||a[x][y]) continue;
					addedge(id(i,j),id(x,y),2);
				}
	for(int i=1;i<=n;i++)
		for(int j=1,lst=0;j<=m;j++)
			if(a[i][j]) lst=j;
			else if(lst+1<j) addedge(id(i,j),id(i,lst+1),1);
	for(int i=1;i<=n;i++)
		for(int j=m,lst=0;j;j--)
			if(a[i][j]) lst=j;
			else if(lst-1>j) addedge(id(i,j),id(i,lst-1),1);
	for(int j=1;j<=m;j++)
		for(int i=1,lst=0;i<=n;i++)
			if(a[i][j]) lst=i;
			else if(lst+1<i) addedge(id(i,j),id(lst+1,j),1);
	for(int j=1;j<=m;j++)
		for(int i=n,lst=0;i;i--)
			if(a[i][j]) lst=i;
			else if(lst-1>i) addedge(id(i,j),id(lst-1,j),1);
	dijkstra(id(r1,c1));
	cout<<(dis[id(r2,c2)]==0x3f3f3f3f?-1:dis[id(r2,c2)])<<'\n';
	return 0;
}
```
::::
