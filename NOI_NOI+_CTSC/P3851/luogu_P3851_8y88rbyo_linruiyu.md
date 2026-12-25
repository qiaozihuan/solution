## 题意
给出一个矩阵图，给出一些起点与终点，起点上有人，每一个终点在一单位时间内只能被一个人通过，给出时限 $T$，求能在时限内通过终点的人的最大数量。
## 解题思路
在矩阵上考虑这一件事是困难的，不如把它转化为图。直接连接每一个起点与可达的终点。但是发现这样没办法刻画每一个终点在每一个单位时间内只能经过一人这一事实，那就想把终点划分为 $T$ 个，每一单位时间的终点只可被一人通过，这样就可以把单位时间的限制加入了进去。又因为每个空地可以容纳任意数量的人，所以考虑一个人最后要以一个终点结束，就可以以最短的时间到达这个终点，直接每个人跑一遍 bfs 即可算出到每个终点的最短路，不妨令到某个终点的最短路径为 $d$，则这个人可进入这个终点的时间为 $d$ 到 $T$。这样把矩阵转化为图后发现这就是一个最大匹配的问题，直接跑最大流就好。

考虑建出图，则源点向所有起点连边，容量为 $1$，表示这个点所有的最大人数，再把每个起点与其可达的终点，即这个终点的 $d$ 到 $T$ 时间所表示的点连边，容量都为 $1$，表示一个匹配，然后所有的终点连向汇点，容量为 $1$，为通过了一个人，则最大流就是答案。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define up(i,x,y) for(register int i=x;i<=y;i=-~i)
#define dn(i,y,x) for(register int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
#define pl p<<1
#define pr p<<1|1
using namespace std;
constexpr int B=20,N=400000+10,M=4000000+10,inf=0x3f3f3f3f3f3f3f3f;
constexpr double eps=1e-6;
int dir[4][2]={{1,0},{0,1},{-1,0},{0,-1}};
int n,m,T,s,t,flow,ans,d[B][B];
int mp[B][B],cnt;
char a[B][B];
bool vis[N];
int dis[N];
int to[M],val[M],cst[M],nxt[M],head[N],cur[N],tot=1;
inline bool in(int x,int y){return 1<=x&&x<=n&&1<=y&&y<=m;}
inline int id(int x,int y){return x*(m-1)+y;}
inline void add(int x,int y,int w){
	to[++tot]=y;
	val[tot]=w;
	nxt[tot]=head[x];
	head[x]=tot;
}
inline bool bfs(){
	memset(dis,0,sizeof dis);
	queue<int> q;
	q.push(s); dis[s]=1;
	while(!q.empty()){
		int x=q.front(); q.pop();
		for(int i=head[x];i;i=nxt[i]){
			int y=to[i];
			if(!dis[y]&&val[i]){
				dis[y]=dis[x]+1;
				q.push(y);
			}
		}
	}
	return dis[t]!=0;
}
inline int dfs(int x,int mf){
	if(x==t) return mf;
	int sum=0;
	for(int i=cur[x];i;i=nxt[i]){
		cur[x]=i;
		int y=to[i];
		if(dis[y]==dis[x]+1&&val[i]){
			int f=dfs(y,min(mf,val[i]));
			mf-=f; sum+=f;
			val[i]-=f;
			val[i^1]+=f;
			if(!mf) break;
		}
	}
	if(!sum) dis[x]=0;
	return sum;
}
inline void dinic(){
	flow=0;
	while(bfs()){
		memcpy(cur,head,sizeof head);
		flow+=dfs(s,inf);
	}
}
signed main(){
	cin>>n>>m>>T;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>a[i][j];
			if(a[i][j]=='O') mp[i][j]=++cnt;
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]=='P'){
				queue<pair<int,int>> q;
				memset(d,0x3f,sizeof d);
				q.push({i,j}); d[i][j]=0;
				while(!q.empty()){
					auto f=q.front(); q.pop();
					int x=f.first,y=f.second;
					for(int k=0;k<4;k++){
						int tx=x+dir[k][0];
						int ty=y+dir[k][1];
						if(in(tx,ty)&&d[tx][ty]>d[x][y]+1&&a[tx][ty]!='*'){
							d[tx][ty]=d[x][y]+1;
							q.push({tx,ty});
						}
					}
				}
				for(int k=1;k<=n;k++){
					for(int l=1;l<=m;l++){
						if(a[k][l]=='O'){
							for(int o=d[k][l];o<=T;o++){
								int cnt=mp[k][l];
								add(id(i,j),(cnt-1)*T+n*m+o,1); add((cnt-1)*T+n*m+o,id(i,j),0);
							}
						}
					}
				}
			}
		}
	}
	s=0; t=cnt*T+n*m+1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]=='P') add(s,id(i,j),1),add(id(i,j),s,0);
			if(a[i][j]=='O'){
				for(int k=1;k<=T;k++){
					int cnt=mp[i][j];
					add((cnt-1)*T+n*m+k,t,1),add(t,(cnt-1)*T+n*m+k,0);
				}
			}
		}
	}
	dinic();
	cout<<flow<<endl;
	return 0;
}
```
