[题目传送门](https://www.luogu.com.cn/problem/P5532)
-

# 题目重现：

> 在一个 $n\times m$ 的网格中，`.` 代表空地，`#` 代表物品，相邻的 `#` 被视作一个物品，现所有物体同时开始做自由落体运动 $\dots$ 吗？（都是匀速），询问全都落地后的网格状态。（其中 $n\times m\leq 10^6$）

# 思路：

不难想到建图，我们可以把每个物品抽象成一个点来看，对于每个物品的每个 `#`，我们都暴力向下找到一个和它不属于一个物体的物品，然后连一条从下到上的，边权为下落格数的有向边。

这时候就有人要问了，该怎么建图，具体又是怎么连边的，向下找到地面又该怎么办。

让我们尝试解决一下：

首先，对于每个物品，可以 BFS 求出每个 `#` 属于第几个物品，对其打上标记；对于连边，我使用的是 `vector`（正常的数组开不下）；最后地面可以作为“根”节点，单开一个就好。

这时候又有人要问了，你这么做的逻辑在哪里，为什么地面当作“根”节点，为什么就不能从上到下连边或干脆连成无向边？这就不得不提到我接下来的思路了。

其实在连完边之后，这个东西其实跟树的形状差不多了，差别就是会有很多冗余的边，并且一个节点可能有多个父节点。可这并没有什么关系，注意到此题的空间限制极为大，所以多存一点也不会炸掉，并且不会影响后面的一些操作。

我选择地面当作“根”节点，其实是连完边之后我跑了一遍 Dijkstra，就是为了计算每个物品要下落多少个格子，然后直接将原位置和该下落到的位置交换即可。

这里可以证明的是，这个方法并不会导致物体掉出界外的情况，而且不会出现两个不同位置的 `#` 会交换到一起去。

# 代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define CLOSE ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
using namespace std;
const int N=1e6+5;
int n,m;
int cnt;//物品数量
int dx[]={-1,0,1,0},dy[]={0,1,0,-1};
vector<int> G[N],belongs[N],vis[N];//G：原图信息，belongs：每个#位置属于第几个物品，vis：bfs的正常vis标记 
vector<pair<int,int> > edge[N];//edge：Dij需要的图 
vector<int> visit;
vector<int> dis;
priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > pq;
void bfs(int x,int y,int cnt){
	queue<pair<int,int> > q;
	q.push(make_pair(x,y));
	vis[x][y]=1;
	belongs[x][y]=cnt;
	while(!q.empty()){
		pair<int,int> a=q.front();
		q.pop();
		for(int i=0;i<4;i++){
			int xx=a.first+dx[i],yy=a.second+dy[i];
			if(xx>=1&&yy>=1&&xx<=n&&yy<=m){
				if(!vis[xx][yy]&&G[xx][yy]){
					q.push(make_pair(xx,yy));
					vis[xx][yy]=1;
					belongs[xx][yy]=cnt;
				}
			}
		}
	}
}
void init(int i,int m){
	belongs[i].resize(m+1);
	vis[i].resize(m+1);
}
void dij(int s){
    dis[s]=0;
    pq.push(make_pair(0,s));
    while(!pq.empty()){
        pair<int,int> f=pq.top();
        pq.pop();
        int d=f.first,u=f.second;
        visit[u]=1;
        for(auto i:edge[u]){
            int v=i.first,w=i.second;
            if(visit[v]) continue;
            if(dis[v]>dis[u]+w){
                dis[v]=dis[u]+w;
                pq.push(make_pair(dis[v],v));
            }
        }
    }
}
signed main(){
	CLOSE
    cin>>n>>m;
    for(int i=1;i<=n;i++){
    	init(i,m);
    	G[i].push_back(-1);
        for(int j=1;j<=m;j++){
            char s;
            cin>>s;
            if(s=='.') G[i].push_back(0);
            else G[i].push_back(1);
        }
    }
    for(int i=1;i<=n;i++){
    	for(int j=1;j<=m;j++){
    		if(G[i][j]&&!vis[i][j]) bfs(i,j,++cnt);
		}
	}
	dis.assign(cnt+1,0x3f3f3f3f);
	visit.resize(cnt+1);
	for(int i=n;i>=1;i--){
		for(int j=1;j<=m;j++){
			if(i==n){
				edge[0].push_back(make_pair(belongs[i][j],0));
			}else if(G[i][j]){
                int k=i+1;
                while(k<=n&&G[k][j]==0) k++;
                if(k<=n&&G[k][j]==1&&belongs[k][j]!=belongs[i][j]) edge[belongs[k][j]].push_back(make_pair(belongs[i][j],k-i-1));
				else edge[0].push_back(make_pair(belongs[i][j],n-i));
			}
		}
	}
	dij(0);
	for(int i=n;i>=1;i--){
		for(int j=1;j<=m;j++){
			if(G[i][j]&&dis[belongs[i][j]]!=0x3f3f3f3f) swap(G[i][j],G[i+dis[belongs[i][j]]][j]);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(G[i][j]) cout<<"#";
			else cout<<".";
		}
		cout<<"\n";
	}
    return 0;
}
```
ps：一些存图操作从 $1$ 开始。
