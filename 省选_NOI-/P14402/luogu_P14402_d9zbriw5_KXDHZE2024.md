# 洛谷 P14402
## 简化题意
其实，题意已经很清晰了，理解题意的人可以不用看此部分的文字。

给定一个 $r \times c$ 的矩阵与起点和终点。每一次移动，可以向上下左右四个方向移动，遇到第一块冰块就要停止在冰块的前面一个位置。而且，原来的位置会竖起一块冰。求从起点到终点的最少步数。
## 思路
1. 看完题面，就考虑到搜索。因为题目已经给了地图以及起点与终点。但是，搜索时间必定会爆。
2. 求最少的步数，可以考虑动态规划，但比较难想。于是放弃了。
3. 除了以上两种，求最短路的还有 dijkstra。
4. 我们得考虑怎么建图。首先，对于每一个非冰的点都可以向它的上下左右四个方向连一条边，且边权为 $1$。因为可以通过一步到达。再考虑它竖起冰对其他点的影响，影响无非就是它相邻的点不能过去了。所以，我们要考虑该点与相邻的点建边。我们发现可以过去再回来，边权为 $2$。在考虑其他的走法，发现途径另一个点再回来的边权至少为 $2$，对答案不会有贡献。
5. 建完图后，直接在上面跑单源最短路即可。
6. 可以从上到下，从下到上，从左到右，从右到左区预处理每个点四个方向所能到达的点。
7. 把每个点转换成图上的结点编号，记左上角在图上的结点编号为1。
## AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1005,M=N*N*8,K=N*N,INF=0x3f3f3f3f;
int r,c,sr,sc,er,ec,lef[N][N],rig[N][N],up[N][N],dow[N][N],s,e,head[K],to[M],nex[M],cnt,dis[K],w[M];
bool vis[K];
char mp[N][N];
inline void add(int x,int y,int z){//新增一条边
	nex[++cnt]=head[x];
	head[x]=cnt;
	to[cnt]=y;
	w[cnt]=z;
}
inline void dijkstra(){//单源最短路
	priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> q;
	int lim=r*c;
	for(int i=1;i<=lim;i++) dis[i]=INF;
	dis[s]=0;
	q.push({0,s});
	while(!q.empty()){
		int now=q.top().second;
		q.pop();
		if(vis[now]) continue;
		vis[now]=true;
		for(int i=head[now];i;i=nex[i]){
			if(dis[to[i]]<=dis[now]+w[i]) continue;
			dis[to[i]]=dis[now]+w[i];
			q.push({dis[to[i]],to[i]});
		}
	}
}
int main(){
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>r>>c;
	for(int i=1;i<=r;i++){
		for(int j=1;j<=c;j++) cin>>mp[i][j];
	}
	cin>>sr>>sc>>er>>ec;
	s=(sr-1)*c+sc,e=(er-1)*c+ec;
	for(int i=1;i<=r;i++){
		for(int j=2;j<=c;j++){//处理左边能到的点
			if(mp[i][j]=='#') continue;
			if(mp[i][j-1]!='#') lef[i][j]=lef[i][j-1];
			else lef[i][j]=(i-1)*c+j;
		}
		for(int j=c-1;j>=1;j--){//处理右边能到的点
			if(mp[i][j]=='#') continue;
			if(mp[i][j+1]!='#') rig[i][j]=rig[i][j+1];
			else rig[i][j]=(i-1)*c+j;
		}
	}
	for(int i=1;i<=c;i++){
		for(int j=2;j<=r;j++){//处理上边能到的点
			if(mp[j][i]=='#') continue;
			if(mp[j-1][i]!='#') up[j][i]=up[j-1][i];
			else up[j][i]=(j-1)*c+i;
		}
		for(int j=r-1;j>=1;j--){//处理下边能到的点
			if(mp[j][i]=='#') continue;
			if(mp[j+1][i]!='#') dow[j][i]=dow[j+1][i];
			else dow[j][i]=(j-1)*c+i;
		}
	}
	for(int i=1;i<=r;i++){//建图
		for(int j=1;j<=c;j++){
			if(mp[i][j]=='#') continue;
			int now=(i-1)*c+j;
			if(lef[i][j]!=now) add(now,lef[i][j],1);
			if(rig[i][j]!=now) add(now,rig[i][j],1);
			if(up[i][j]!=now) add(now,up[i][j],1);
			if(dow[i][j]!=now) add(now,dow[i][j],1);
			if(i<r&&mp[i+1][j]!='#') add(now,i*c+j,2);
			if(i>1&&mp[i-1][j]!='#') add(now,(i-2)*c+j,2);
			if(j<c&&mp[i][j+1]!='#') add(now,(i-1)*c+j+1,2);
			if(j>1&&mp[i][j-1]!='#') add(now,(i-1)*c+j-1,2);
		}
	}
	dijkstra();
	cout<<(dis[e]==INF?-1:dis[e])<<'\n';
	return 0;
}
```
