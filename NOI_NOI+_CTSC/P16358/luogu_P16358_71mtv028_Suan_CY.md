[题目传送门](https://www.luogu.com.cn/problem/P16358)
-

# 题目重现：

在一个 $n \times n$ 的网格图中，`#` 代表陆地，`.` 代表海洋，所有的陆地和海洋保证四连通。网格的第一行、最后一行、第一列和最后一列均只包含 `.`。$q$ 次询问，每次给定两个陆地格子，从第一个格子出发，在只经过陆地格子的前提下，到达第二个格子所需的最少步数是多少？

# 思路：

首先想到 BFS。但注意到 $n \le 1000$ 并且 $q\le 10^5$，于是发现这个思路拿不到全分。

然后开始考虑一些最短路之类的算法。注意到题目中给出的一个性质：所有的陆地都是四连通的，于是我们就可以把两个点之间的最短路分解成**行移动**与**列移动**。顾名思义，行移动指的是从一行移动到另一行，列移动同上。那么，如果有这么一种算法，让它单次查询的时间复杂度为 $O(n)$ 或者更优，那么我们就可以比较轻松的解决这道题。

我们注意到，由于题目给出的连通性，我们可以按照行来缩点，也就是左右二连通的陆地视作一个点，列缩点亦然。缩点的思路其实和[这道题](https://luogu.com.cn/problem/P5532)的思路有点像，都是跑 BFS 来给每个 `#` 打上标记。然后我们会惊奇的发现，两个点之间的最短距离正好就是行缩点图上的 LCA 加上列缩点上的 LCA，而且单次查询的平均时间复杂度为极为优秀的 $O(\log n)$，那么窝们就可以愉快的过掉这道题了：

# 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+5,M=1e6+5,maxk=20;
int n,q,G[N][N],belongs1[N][N],belongs2[N][N],cntt=1,cnttt=1,head1[M],dis1[M],fa1[M][maxk+1],deep1[M],head2[M],dis2[M],fa2[M][maxk+1],deep2[M],cnt1,cnt2;
bool vis[N][N],viss[N*N];
int dx[2][2]={{-1,1},{0,0}};
int dy[2][2]={{0,0},{-1,1}};
struct node{
	int to,w,nxt;
	node(int _to=0,int _w=0,int _nxt=0){to=_to,w=_w,nxt=_nxt;}
}edge1[M*2],edge2[M*2];
void add1(int u,int v,int w){
    edge1[cntt]=node(v,w,head1[u]);
    head1[u]=cntt++;
}
void add2(int u,int v,int w){
    edge2[cnttt]=node(v,w,head2[u]);
    head2[u]=cnttt++;
}
void bfs1(int x,int y,int cnt){
	queue<pair<int,int> > q;
	q.push(make_pair(x,y));
	vis[x][y]=1;
	belongs1[x][y]=cnt;
	while(!q.empty()){
		pair<int,int> a=q.front();
		q.pop();
		for(int i=0;i<2;i++){
			int xx=a.first+dx[0][i],yy=a.second+dy[0][i];
			if(xx>=1&&yy>=1&&xx<=n&&yy<=n){
				if(!vis[xx][yy]&&G[xx][yy]){
					q.push(make_pair(xx,yy));
					vis[xx][yy]=1;
					belongs1[xx][yy]=cnt;
				}
			}
		}
	}
}
void bfs2(int x,int y,int cnt){
	queue<pair<int,int> > q;
	q.push(make_pair(x,y));
	vis[x][y]=1;
	belongs2[x][y]=cnt;
	while(!q.empty()){
		pair<int,int> a=q.front();
		q.pop();
		for(int i=0;i<2;i++){
			int xx=a.first+dx[1][i],yy=a.second+dy[1][i];
			if(xx>=1&&yy>=1&&xx<=n&&yy<=n){
				if(!vis[xx][yy]&&G[xx][yy]){
					q.push(make_pair(xx,yy));
					vis[xx][yy]=1;
					belongs2[xx][yy]=cnt;
				}
			}
		}
	}
}
void BELONGS(){
	for(int i=1;i<=n;i++){
    	for(int j=1;j<=n;j++){
    		if(G[i][j]&&!vis[i][j]) bfs1(i,j,++cnt1);
		}
	}
	memset(vis,0,sizeof vis);
	for(int i=1;i<=n;i++){
    	for(int j=1;j<=n;j++){
    		if(G[i][j]&&!vis[i][j]) bfs2(i,j,++cnt2);
		}
	}
}
void graph(){
	for(int i=1;i<=n;i++){
    	for(int j=1;j<=n;j++){
    		char s;
    		cin>>s;
    		if(s=='.') G[i][j]=0;
    		else G[i][j]=1;
		}
	}
}
void Graph(){
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(G[i][j]&&G[i][j+1]){
				add1(belongs1[i][j],belongs1[i][j+1],1);
				add1(belongs1[i][j+1],belongs1[i][j],1);
			}
			if(G[i][j]&&G[i+1][j]){
				add2(belongs2[i][j],belongs2[i+1][j],1);
				add2(belongs2[i+1][j],belongs2[i][j],1);
			}
		}
	}
}
void dfs1(int u){
	for(int i=head1[u];i!=0;i=edge1[i].nxt){
		int v=edge1[i].to;
		if(deep1[v]==0){
			dis1[v]=dis1[u]+edge1[i].w;
			deep1[v]=deep1[u]+1;
			fa1[v][0]=u;
			dfs1(v);
		}
	}
	return;
}
void prelca1(int root){
	deep1[root]=1;dfs1(root);
	for(int k=1;k<=maxk;k++){
		for(int i=1;i<=cnt1;i++){
			fa1[i][k]=fa1[fa1[i][k-1]][k-1];
		}
	}
	return;
}
int LCA1(int x,int y){
	if(deep1[x]<deep1[y]) swap(x,y);
	int dd=deep1[x]-deep1[y];
	for(int k=0;k<=maxk;k++){
		if(1<<k&dd) x=fa1[x][k];
	}
	if(x==y) return x;
	for(int k=maxk;k>=0;k--){
		if(fa1[x][k]!=fa1[y][k]) x=fa1[x][k],y=fa1[y][k];
	}
	return fa1[x][0];
}
void dfs2(int u){
	for(int i=head2[u];i!=0;i=edge2[i].nxt){
		int v=edge2[i].to;
		if(deep2[v]==0){
			dis2[v]=dis2[u]+edge2[i].w;
			deep2[v]=deep2[u]+1;
			fa2[v][0]=u;
			dfs2(v);
		}
	}
	return;
}
void prelca2(int root){
	deep2[root]=1;dfs2(root);
	for(int k=1;k<=maxk;k++){
		for(int i=1;i<=cnt2;i++){
			fa2[i][k]=fa2[fa2[i][k-1]][k-1];
		}
	}
	return;
}
int LCA2(int x,int y){
	if(deep2[x]<deep2[y]) swap(x,y);
	int dd=deep2[x]-deep2[y];
	for(int k=0;k<=maxk;k++){
		if(1<<k&dd) x=fa2[x][k];
	}
	if(x==y) return x;
	for(int k=maxk;k>=0;k--){
		if(fa2[x][k]!=fa2[y][k]) x=fa2[x][k],y=fa2[y][k];
	}
	return fa2[x][0];
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    graph();
    BELONGS();
	Graph();
	prelca1(1);
	prelca2(1);
	while(q--){
		int r1,c1,r2,c2;
		cin>>r1>>c1>>r2>>c2;
		int x1=belongs1[r1][c1],x2=belongs2[r1][c1];
		int y1=belongs1[r2][c2],y2=belongs2[r2][c2];
		cout<<(dis1[x1]+dis1[y1]-2*dis1[LCA1(x1,y1)])+(dis2[x2]+dis2[y2]-2*dis2[LCA2(x2,y2)])<<"\n";
	}
    return 0;
}
```
