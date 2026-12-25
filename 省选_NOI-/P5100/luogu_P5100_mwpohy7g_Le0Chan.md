这篇题解里有对做题思路的详细阐述，对于其他题解中分各种各样层图的思路来源进行了小小的总结。

方便起见，称原题中的 $H,W$ 为 $n,m$。

首先考虑什么样的策略是最优的。一个球员多次控球显然不优。换句话说，他要多次把球踢出去然后追上再踢出去，浪费了踢出去后比他离球近的球员。

也就是说，我们可以大致刻画出收球的过程：

$1$ 号踢出球/运球到某个地方。

$\to$ 离这个地方最近的球员跑步到球这里，然后踢出球/运球到某个地方。

$\to \dots$

$\to$ 球自己滚/被运到终点，注意不一定是 $n$ 号球员的位置，因为 $n$ 号球员可能去接球了，不在他本来的位置。

也就是说每个球员拿到球后只有 **两种** 本质不同的选择：运球和踢球。从球的角度看，球也只有**两种**本质不同的选择：自己滚和被运，其中被运和上面球员运球是一样的。

综上，考虑建三层图：一层表示球员在运球，一层表示球员在跑步，一层表示球在滚。

考虑第一层如何连边：第一层是球员运球，走一步消耗 $C$，所以任意相邻两点连权值为 $C$ 的边。

第二层是球员跑步，同理任意相邻两点连权值为 $C$ 的边。

第三层是球自己滚，任意相邻两点连权值 $A$ 的边。

发现第一层和第二层权值一样，不如合并，这样就成了两层图。

整理一下：

第一层表示球员在**控球**/球员在跑步，任意相邻两点连权值 $C$ 的边。

第二层表示球在自己滚，任意相邻两点连权值 $A$ 的边。

第一层向第二层走是什么呢？球从被人拿捏到自己滚，不就是被踢出去了吗？所以，同一个地点，第一层向第二层连权值为 $B$ 的边。

第二层向第一层走是什么呢？球从自己滚到被球员抓住，不就是离这个点最近的球员跑过来接住了球吗？所以：同一个地点，第一层向第二层连权值为 $mn_{i,j}\times C$ 的边。这里的 $mn_{i,j}$ 表示到 $(i,j)$ 最近的球员到 $(i,j)$ 的曼哈顿距离。（就是球员跑过来的距离）

$mn_{i,j}$ 怎么求呢，考虑 bfs。先将所有球员加进队列。然后向四个方向拓展，跑边权为 $1$ 的 bfs。每个点只会被算到 $1$ 遍，时间复杂度 $O(nm)$。

然后是不是在分层图上跑最短路就行了呢？戳啦，再看看第二层，球自己滚，但是球一次只能朝一个方向滚，如果只建一层相当于球一次可以四个方向随便乱滚。

那怎么办？把第二层图拆成四层（代表四个方向）？当然可以，但是仔细想想，只拆成两层行不行呢？上下滚拆一层，左右滚拆一层。

这样真的是对的吗？实际上是对的，因为这样做可能不对的原因是球滚**回头路**，比如在一次滚动中先向前滚，再向后滚。但是这样一定**不如**直接滚优啊！我们跑的是**最短路**！所以就可以放心的把第二层拆成两层就好啦！

一共 $nm$ 个点。（实际上是 $(n+1)(m+1)$ 个，下标从 $0$ 开始）相邻两个都要连，一共三层图，层与层也要连。总的边数是 $nm$ 级别的。如果使用堆优化的 dijkstra，时间复杂度是 $O(nm\log_2{nm})$

我比较菜，代码实现很丑陋，建议学习别的大佬的题解。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define mk make_tuple
#define tii tuple<int,int,int>
#define LL long long
#define PII pair<int,LL>
#define pii pair<int,int>
#define fi first
#define se second

const LL inf=4e18;
const int K=1e5+5;
const int N=505;

int n,m,k,ncnt,s,t;
LL A,B,C,ans=inf;
int xx[K],yy[K],mn[N][N];
int dx[4]={-1,1,0,0};
int dy[4]={0,0,-1,1};
bool vis[N*N*4];
LL dis[N*N*4];

struct node{
	int x,y,f;LL ds;//f是层数 
	bool operator<(const node &x)const{
		return ds>x.ds;
	}
};

tii a[500*500*4];

map<tii,int> mp;

int id(int x,int y,int f){
	if(!mp[mk(x,y,f)]){
		mp[mk(x,y,f)]=++ncnt;
		a[ncnt]=mk(x,y,f);
	}
	return mp[mk(x,y,f)];
}

tii getpos(int x){
	return a[x];
}

bool ck(int x,int y){
	if(x>=0&&y>=0&&x<=n&&y<=m) return 1;
	return 0;
}

vector<PII> g[505*505*4];

void add(int x,int y,LL w){
	g[x].push_back({y,w});
}

void bfs(){//求解 mn 数组 
	queue<pii> q;
	for(int i=1;i<=k;i++){
		q.push({xx[i],yy[i]});
		mn[xx[i]][yy[i]]=0;
	}
	while(!q.empty()){
		int x=q.front().fi,y=q.front().se;q.pop();
		for(int i=0;i<4;i++){
			int nx=dx[i]+x,ny=dy[i]+y;
			if(ck(nx,ny)){
				if(mn[nx][ny]==0x3f3f3f3f){
					mn[nx][ny]=mn[x][y]+1;
					q.push({nx,ny});
				}
			}
		}
	}
}

void init(){
	for(int x=0;x<=n;x++){
		for(int y=0;y<=m;y++){
			for(int i=0;i<4;i++){
				int nx=dx[i]+x;
				int ny=dy[i]+y;
				if(ck(nx,ny)){
					add(id(x,y,0),id(nx,ny,0),C);//球员控球 
				}
			}
			for(int i=0;i<2;i++){
				int nx=dx[i]+x;
				int ny=dy[i]+y;
				if(ck(nx,ny)){
					add(id(x,y,1),id(nx,ny,1),A);//球自己前后滚 
				}
			} 
			for(int i=2;i<4;i++){
				int nx=dx[i]+x;
				int ny=dy[i]+y;
				if(ck(nx,ny)){
					add(id(x,y,2),id(nx,ny,2),A);//球自己左右滚 
				}
			}
			add(id(x,y,0),id(x,y,1),B);//球从球员脚下飞出去了 
			add(id(x,y,0),id(x,y,2),B);
			add(id(x,y,1),id(x,y,0),mn[x][y]*C);//球员跑过来接球 
			add(id(x,y,2),id(x,y,0),mn[x][y]*C);
		}
	}
}

void dijk(){
	priority_queue<node> q;
	for(int i=1;i<=ncnt;i++){
		dis[i]=inf;
	}
	dis[id(s,t,0)]=0;
	q.push((node){s,t,0,0});
	while(!q.empty()){
		int x=q.top().x,y=q.top().y,f=q.top().f;
		q.pop();
		int nm=id(x,y,f);
		if(vis[nm]) continue;
		vis[nm]=1;
		for(auto z:g[nm]){
			int y=z.fi;LL w=z.se;
			if(dis[y]>dis[nm]+w){
				dis[y]=dis[nm]+w;
				auto as=getpos(y);
				q.push({get<0>(as),get<1>(as),get<2>(as),dis[y]});
			}
		}
	}
}

signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>m>>A>>B>>C>>k;
	memset(mn,0x3f,sizeof(mn));
	for(int i=1;i<=k;i++){
		cin>>xx[i]>>yy[i];
		if(i==1) s=xx[i],t=yy[i];
	}
	bfs();
	init();
	dijk();
	ans=min(min(ans,dis[id(xx[k],yy[k],0)]),min(dis[id(xx[k],yy[k],1)],dis[id(xx[k],yy[k],2)]));
	cout<<ans<<"\n";
	return 0;
}
```
