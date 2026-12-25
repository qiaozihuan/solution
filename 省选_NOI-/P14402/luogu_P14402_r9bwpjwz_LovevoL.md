# Solution

考虑图论建模。

首先容易想到对于点 $(x,y)$，向其向东南西北走一次能到达的点连一条长度为 $1$ 的边。

还要考虑留下的这个障碍的作用。我们发现，如果这个障碍有用，一定是从某个地方走过来撞到这个留下的障碍，并且最终位置是这个留下障碍的相邻位置。

又因为如果要走到某个留下障碍的相邻位置，一定是向某个方向走一次然后又走回来是最优的，所以代价为 $2$，故向每个格子 $(x,y)$ 的相邻格子连一条长度为 $2$ 的边即可。

:::info[关于正确性的小问题]
有人可能会问，有没有可能之前留下的障碍把后面挡住了呢？

显然是不会的，因为有一个留下来的障碍就意味着经过了该位置，如果路线被这个障碍挡住了，那么这条路线一定劣于在障碍位置的时候直接向当前方向走
:::

然后跑单源最短路即可在 $O(m\log m)$ 的时间复杂度内解决该问题，这里 $m$ 和 $n^2$ 同阶。

# Code

```cpp line-numbers
#include<bits/stdc++.h>
#define int long long 
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e18
#define endl '\n'
#define mod 998244353
#define frein freopen("Demarcation.in","r",stdin);
#define freout freopen("Demarcation.out","w",stdout);
#define pii pair<int,int>
using namespace std;
const int maxn=1e3+10;

int R,C,Left[maxn*maxn],Right[maxn*maxn],Up[maxn*maxn],Down[maxn*maxn],dis[maxn*maxn],sx,sy,ex,ey; bool vis[maxn*maxn],a[maxn][maxn]; string s;

inline int Pos(int x,int y){return (x-1)*C+y;}

struct Node{
	int to,w;
	friend bool operator <(Node i,Node j){return i.w>j.w;}
}; vector<Node> edge[maxn*maxn];

void Addedge(){
	for(int i=1;i<=R;i++)
		for(int j=1;j<=C;j++){
			int pos=Pos(i,j);
			if(a[i][j])continue;
			if(!a[i-1][j])edge[pos].push_back({Pos(i-1,j),2});
			if(!a[i+1][j])edge[pos].push_back({Pos(i+1,j),2});
			if(!a[i][j-1])edge[pos].push_back({Pos(i,j-1),2});
			if(!a[i][j+1])edge[pos].push_back({Pos(i,j+1),2});
			edge[pos].push_back({Left[pos],1});
			edge[pos].push_back({Right[pos],1});
			edge[pos].push_back({Up[pos],1});
			edge[pos].push_back({Down[pos],1});
		}
}

int Dijkstra(){
	memset(dis,0x3f,sizeof(dis));
	priority_queue<Node> q;
	int epos=Pos(ex,ey);
	dis[Pos(sx,sy)]=0,q.push({Pos(sx,sy),0});
	while(q.size()){
		Node u=q.top(); q.pop();
		if(u.to==epos)return u.w;
		if(vis[u.to])continue;
		vis[u.to]=true;
		for(Node v:edge[u.to])
			if(dis[v.to]>dis[u.to]+v.w)dis[v.to]=dis[u.to]+v.w,q.push({v.to,dis[v.to]});
	}
	return -1;
}

signed main(){
	YUANSHEN QIDONG
//	frein freout
	cin>>R>>C;
	for(int i=1;i<=R;i++){cin>>s; for(int j=0;j<C;j++)a[i][j+1]=(s[j]=='#');}
	cin>>sx>>sy>>ex>>ey;
	int las=0;
	for(int i=1;i<=R;i++)
		for(int j=1;j<=C;j++)if(a[i][j])las=j; else Left[Pos(i,j)]=Pos(i,las+1);
	for(int i=1;i<=R;i++)
		for(int j=C;j;j--)if(a[i][j])las=j; else Right[Pos(i,j)]=Pos(i,las-1);
	for(int j=1;j<=C;j++)
		for(int i=1;i<=R;i++)if(a[i][j])las=i; else Up[Pos(i,j)]=Pos(las+1,j);
	for(int j=C;j;j--)
		for(int i=R;i;i--)if(a[i][j])las=i; else Down[Pos(i,j)]=Pos(las-1,j);
	Addedge();
	cout<<Dijkstra();
	return 0;
}
```
