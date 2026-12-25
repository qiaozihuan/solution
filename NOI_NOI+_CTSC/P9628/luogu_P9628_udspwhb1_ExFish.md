一道恶心题。给你一个棋盘，你需要计算出翻转任意一个棋子后有多少死的**白子**。

我们考虑对棋盘建图，将 `.` 当作一个超级原点 $0$，其他白点建树，当一个点无法与 $0$ 点连通，就是死点。具体的我们考虑在这个图上以 $0$ 点为起点跑一遍 `Tarjan`，这样我们还可以考虑找到这个图的**割点**，并记录割点可以断开的点数 $cc$，就能记录出翻转这个点造成的死子个数了。

我们根据刚刚记录的数据，直接记录出没任何操作之前，白子的死子个数 $death$。之后我们分类讨论考虑不同的操作。

首先考虑黑变白，这样有可能救活几颗死子，也可能无能为力，还有可能一己之力凭空添加一个死子。我们用 $haveOxy$ 记录附近是否有棋子有气，用 $redead$ 记录附近棋子连通块的总共子数。当然，连通块需要考虑一个情况：**多个方向是同一个连通块**。所以我们用 `set` 直接记录四个方向的连通块代表节点 $find(p)$ 是否在前面的统计中出现过。当一个新的**失活**连通块统计，我们直接将连通块大小加入 $redead$。注意一开始就是活的连通块是**无法对答案产生贡献**的。最后，当 $haveOxy$ 有气时，对答案的贡献就是 $-redead$，否则就是自己又死了，贡献是 $+1$。

然后考虑较为容易的白变黑，这样可能会让死子变少，也可能堵住棋子唯一的活路，造成更多的死子。我们发现，一个作为图上**割点**的节点才会堵住活路，而它堵住的子数 $cc_{i,j}$ 我们已经统计了。只需要减少死子的情况了。当一个点是死子，也就是 $id_{i,j}=0$（无法通过空地走到），那么翻转它对答案的贡献就是 $-1$。最后直接计算答案即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ONLINE_JUDGE
#define ll long long
const int DN=1e6+10;
const int NN=1e6+10;
const int N=1e3+10;
const int TN=1e6+10;
int fa[DN],dsz[DN];
void init_d(int n){
	for(int i=1;i<=n;i++)
		fa[i]=i,
		dsz[i]=1;
	return;
}
int find(int x){
	return(fa[x]^x?fa[x]=find(fa[x]):x);
}
void join(int u,int v){
	u=find(u),v=find(v);
	if(!(u^v)) return;
	dsz[u]+=dsz[v];
	fa[v]=u;
	return;
}
int n;
char a[N][N];
vector<int>e[NN];
int dx[4]={0,1,0,-1},
	dy[4]={1,0,-1,0};
int to(int x,int y){
	return(x-1)*n+y;
}
void init_g(){
	for(int i=0;i<=n*n;i++)	
		e[i].clear();
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++){
		if(a[i][j]=='x') continue;
		int p=to(i,j);
		if(a[i][j]=='.') // Super Start Point [0]
			e[0].push_back(p),
			e[p].push_back(0);
		for(int dr=0;dr<4;dr++){
			int x=i+dx[dr],y=j+dy[dr];
			if(x<1||x>n||y<1||y>n) continue;
			if(a[x][y]=='x') continue;
			e[p].push_back(to(x,y));
			if(a[x][y]=='o'&&a[i][j]=='o')
				join(p,to(x,y));
		}
	}
	return;
}
int id[TN],low[TN],dfn,cc[TN],sz[TN];
void init_t(int n){
	dfn=0;
	for(int i=0;i<=n;i++)
		id[i]=0,
		low[i]=0,
		cc[i]=0;
	return;
}
void dfs(int p){
	id[p]=low[p]=++dfn;
	sz[p]=1;	
	for(auto v:e[p]){
		if(!id[v]){
			dfs(v);
			sz[p]+=sz[v];
			low[p]=min(low[p],low[v]);
			if(low[v]>=id[p])
				cc[p]+=sz[v];
		}else
			low[p]=min(low[p],id[v]);
	}
}
const ll P=1e9+7,J=1e6+7;
ll ans,death,redead;
bool haveOxy;
set<int>S;
void solve(){
	ans=0;
	death=0;
	cin>>n;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			cin>>a[i][j];
	init_d(n*n);
	init_t(n*n);
	init_g();
	dfs(0);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			if(a[i][j]=='o'&&!id[to(i,j)])	
				++death;
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++){
		int p=to(i,j);
		if(a[i][j]=='x'){
			S.clear();
			haveOxy=0;
			redead=0;
			for(int dr=0;dr<4;dr++){
				int x=i+dx[dr],y=j+dy[dr];
				if(x<1||y<1||x>n||y>n) continue;
				if(id[to(x,y)])
					haveOxy=1;
				else if(a[x][y]=='o'){
					int q=find(to(x,y));
					if(!S.count(q)){
						redead+=dsz[q];
						S.insert(q);
					}
				}
			}
			cc[p]=haveOxy?-redead:1;	
		}else if(a[i][j]=='o'&&!id[p]) 
			cc[p]=-1;
		if(a[i][j]!='.')
			ans=(ans*J+death+cc[p])%P;
	}
	cout<<ans<<"\n";
	return;
}
int main(){
	#ifndef ONLINE_JUDGE
		freopen("go.in","r",stdin);
		freopen("go.out","w",stdout);
	#endif
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int T;
	cin>>T;
	while(T--)
		solve();	
	return 0;
}
```
