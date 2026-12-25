## 题意

给一个 01 矩阵，1 是墙，0 是空地。

可以向上下左右四个方向移动，一次移动撞到墙才会停止。

每次移动后移动的起始点变成 1。

给定起终点，求最小移动步数。

## 题解

tag：图论建模，最短路。

图论建模：

- 初始时每个点能去的位置是固定的（上下左右四个点），向这四个点连边权为 1 的边。

- 然后再向起始点相邻的位置连边权为 2 的边，这样子就能回来。

具体的，像这样：

```
#######
#..e..#
#.....#
#.s...#
#.....#
#.....#
#######
```

我们只需要向右移动一次，再向左回来，花费两步，再向上走就能到达终点，总计三步。

而如果我们只连了一号边，我们就回不来了。

建模完成后直接跑一遍最短路就行啦！

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
constexpr int N = 1010;
constexpr int M = 1000010;
struct Edge{
	int to,w,nxt;
}e[10*M];int tot=0;
int head[M],dis[M],sx,sy,ex,ey;
int n,m,cnt,a[N][N],L1[N][N],R1[N][N],L2[N][N],R2[N][N];
void add(int u,int v,int w){
	e[++tot].to=v;
	e[tot].w=w;
	e[tot].nxt=head[u];
	head[u]=tot;
}
int get(int x,int y){return (x-1)*m+y;}
struct Dij{
	int v,w;
	bool operator < (const Dij &x)const{
		return x.w<w;
	}
};
priority_queue<Dij> que;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			char c;cin>>c;
			a[i][j]=(c=='#');
		}
	}
	cin>>sx>>sy>>ex>>ey;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]) continue;
			int k=j;
			while(k<=m && !a[i][k]) k++;
			k--;
			for(int kk=j;kk<=k;kk++){
				L1[i][kk]=j-1;
				R1[i][kk]=k+1;
			}
			j=k;
		}
	}
	for(int j=1;j<=m;j++){
		for(int i=1;i<=n;i++){
			if(a[i][j]) continue;
			int k=i;
			while(k<=n && !a[k][j]) k++;
			k--;
			for(int kk=i;kk<=k;kk++){
				L2[kk][j]=i-1;
				R2[kk][j]=k+1;
			}
			i=k;
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]) continue;
			int p=R1[i][j];
			if(j<p-1) add(get(i,j),get(i,p-1),1);
			if(j<p-1) add(get(i,j),get(i,j+1),2);
			p=L1[i][j];
			if(p+1<j) add(get(i,j),get(i,p+1),1);
			if(p+1<j) add(get(i,j),get(i,j-1),2);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]) continue;
			int p=R2[i][j];
			if(i<p-1) add(get(i,j),get(p-1,j),1);
			if(i<p-1) add(get(i,j),get(i+1,j),2);
			p=L2[i][j];
			if(i+1>p) add(get(i,j),get(p+1,j),1);
			if(i+1>p) add(get(i,j),get(i-1,j),2);
		}
	}
	memset(dis,0x3f,sizeof(dis));
	que.push({get(sx,sy),0});dis[get(sx,sy)]=0;
	while(!que.empty()){
		int u=que.top().v;que.pop();
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].to,w=e[i].w;
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				que.push({v,dis[v]});
			}
		}
	}
	cout << (dis[get(ex,ey)]==0x3f3f3f3f ? -1 : dis[get(ex,ey)]) << '\n';
	return 0;
}

```
