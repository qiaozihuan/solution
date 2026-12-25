### 题意：
题目给定骨牌摆放位置，以及固定某骨牌代价还有 $k$ 个特殊点，初始有一个位置是空的，标为 $0$。要求求要固定一些骨牌使无论如何移动可移动骨牌都无法将特殊点露出的最小代价。
### 题目分析：
这个题的本质是阻断问题，要让可能使特殊位置露出的骨牌固定，这是一个经典的最小割问题。但直接建图可能会出现一个问题，就是一个骨牌可能被多次使用。但题目只要固定了它就永远不能动，也就是说固定一个骨牌是共享的，割断多条边我们只会算一次代价，普通最小割边的代价是独立的，我们无法处理这种情况。那么我们就要将每个骨牌本身也变成图中的节点，让所有经过它的路径都汇聚到他自生，割断这个节点的某条边，就相当于固定了骨牌。

我们现在考虑空格是如何移动的。假设骨牌覆盖一黑一白，那么除去唯一的空格剩下的黑格和白格数相等。假设 $(1,1)$ 为黑格，那么黑格比白格多一个，空格一定在黑格上移动。那么我们就可以将黑格作为图上的节点，源点是初始为空的黑格，遍历每个骨牌的白格，将能转移空格的两个位置连边，边权为固定骨牌的代价即可。我们考虑空格只会在黑格上移动，那么如果白格是特殊点，是一定不用管的，所以我们只用将位置为黑格的特殊点连向汇点即可，边权为极大值，保证不会被断掉。最后更据最小割等于最大流，跑一边最大流就做完了。

我们理解一下为什么能这么建图？我们把到达汇点的流当作能为空格的流，由于我们求最小割，那么我们将可能是空格的黑格特殊点连向汇点，就表示这些点不能有流能到达汇点，即这些点永远不为空格。我们把空格能转移的位置连接，是说明它们可能带来流。最小割会删掉一些边让这些流无法达到汇点，删边就相当于固定骨牌。
### 代码：
```cpp

#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e3+10,M=2e6+10;
const ll INF=1e18;
int n,m,k,g[N][N],tot=1,head[M],id[N][N];
ll a[M];
bool special[N][N];
struct node{
	int to,nxt;
	ll f;
}edge[M*5];
inline void add(int u,int v,ll f){
	edge[++tot]={v,head[u],f};
	head[u]=tot;
	edge[++tot]={u,head[v],0};
	head[v]=tot;
}
inline void add1(int u,int v,ll f){
	edge[++tot]={v,head[u],f};
	head[u]=tot;
	edge[++tot]={u,head[v],f};
	head[v]=tot;
}
int dep[M],cur[M],s,t;
bool vis1[M];
inline bool bfs(){
	memset(vis1,0,sizeof vis1);
	memset(dep,0,sizeof dep);
	queue<int> q;
	q.push(s);
	vis1[s]=1;
	while(!q.empty()){
		int now=q.front();
		q.pop();
		cur[now]=head[now];
		for(int i=head[now];i;i=edge[i].nxt){
			int to=edge[i].to,f=edge[i].f;
			if(!vis1[to] && f){
				dep[to]=dep[now]+1;
				vis1[to]=1;
				q.push(to);
			}
		}
	}
	return vis1[t];
}
inline ll dfs(int st,ll limit){
	if(!limit || st==t) return limit;
	ll F=0;
	for(int i=cur[st];i;i=edge[i].nxt){
		int to=edge[i].to;
		ll f=edge[i].f;
		cur[st]=i;
		if(dep[to]==dep[st]+1 && f){
			ll t=dfs(to,min(limit-F,f));
			if(t){
				F+=t;
				edge[i].f-=t;
				edge[i^1].f+=t;
			}
		}
	}
	return F;
}
inline ll dinic(){
	ll f=0,r=0;
	while(bfs()) while(r=dfs(s,INF)) f+=r;
	return f;
}
signed main(){
	// step 1、读题、声明变量
	cin.tie(0);cout.tie(0);
	ios::sync_with_stdio(false);
	// step 2、输入
	cin>>n>>m>>k;
	ll ans=0;
	for(int i=1;i<=(n*m-1)/2;i++) cin>>a[i],ans+=a[i];
    for(int i=1,x,y;i<=k;i++){
  	    cin>>x>>y;
  	    special[x][y]=1;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++) cin>>g[i][j];
	}
	// step 3、处理
	int cnt=0;
	int sx=0,sy=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if((i+j)%2==0) id[i][j]=++cnt;
			else id[i][j]=-1; 
			if(!g[i][j]) sx=i,sy=j;
		} 
	}
	s=0,t=M-10;
	add(s,id[sx][sy],INF);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(special[i][j] && (i+j)%2==0) add(id[i][j],t,INF);
		}
	}
	memset(vis1,0,sizeof vis1);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(g[i][j]==0) continue;
			if((i+j)%2==0) continue;
			int d=g[i][j];
			if(vis1[d]) continue;
			vis1[d]=1;
			int x=-1,y=-1;
			if(i+1<=n && g[i+1][j]==d) x=i+1,y=j;
			else if(i-1>=1 && g[i-1][j]==d) x=i-1,y=j;
			else if(j+1<=m && g[i][j+1]==d) x=i,y=j+1;
			else if(j-1>=1 && g[i][j-1]==d) x=i,y=j-1;
			int xx=-1,yy=-1;
			if(x==i+1) xx=i-1,yy=j;
			else if(x==i-1) xx=i+1,yy=j;
			else if(y==j-1) xx=i,yy=j+1;
			else if(y==j+1) xx=i,yy=j-1;
			if(xx>=1 && xx<=n && yy>=1 && yy<=m) add1(id[xx][yy],id[x][y],a[d]);
		}
	}
	// step 4、输出
	ans=dinic();
	if(ans>=INF) cout<<"GG";
	else cout<<ans;
	return 0;
}

```
