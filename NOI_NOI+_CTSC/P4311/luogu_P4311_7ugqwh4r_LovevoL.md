## Solution

:::warning[容易想到的费用流错解]

错解如下：

- 从每个士兵向其所在的行列连一条容量为 $1$，费用为 $0$ 的边。
- 从超源向每个士兵连一条容量为 $2$，费用为 $1(0.5)$ 的边。
- 从每个行和列向超汇连一条容量为 $L_i(C_j)$，费用为 $0$ 的边。

然后跑最小费用最大流，结果阳历都过不去。

为啥是错的呢？

因为有容量为 $2$ 的边！这会导致这条边可能只流 $1$ 单位的流量，但在题目的设定中，要么不流要么流满，只流 $1$ 单位相当于只对行或列产生了贡献，显然是不合法的。

:::

### 正解

根据上面的惨痛教训，费用好像不好做（当然我想不到不代表不可以用费用流做），考虑最大流。

题目要求我们求最小放置数，自然想到反向思考：最小放置数即为放满时的个数减去最多能去掉士兵的个数。

如何表示删除一个士兵对行列的影响？ 

**令边的流量表示去掉士兵的数量**。

令点表示行列，建一组超源超汇，从超源向每个表示行的点连一条容量为这一行无障碍格数减 $L_i$，（即这行最多可以去掉士兵的个数）；从超汇向每个表示列的点连一条容量为这一列无障碍格数减 $C_i$，（即这列最多可以去掉士兵的个数）。 

对于每个无障碍的点 $(x,y)$，从 $x$ 到 $y$ 连一条容量为 $1$ 边，这条边流满时则表示去掉 $(x,y)$ 的士兵，$(x,y)$ 这个点少放 $1$ 个士兵（$x,y$ 去掉士兵的数量加 $1$）。

此时跑最大流就能得到最多能去掉多少个士兵，拿无障碍格总数减去之即为答案。

## Code

别忘了判无解。

```cpp
#include<bits/stdc++.h>
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);cout.tie(0);
#define int long long 
#define endl '\n'
#define inf 1e18
using namespace std;
const int maxn=4e5+10;

int head[maxn],tot=1,cur[maxn],dis[maxn],s,t,n,m,k,L[maxn],C[maxn],Lq[maxn],Cq[maxn];

bool vi[101][101]; 

struct node{int to,nex,w;}edge[maxn];

void add(int u,int v,int w){
	edge[++tot]={v,head[u],w};
	head[u]=tot;
	edge[++tot]={u,head[v],0};
	head[v]=tot;
}

bool bfs(){
	for(int i=1;i<=t;i++)dis[i]=0,cur[i]=head[i];
	queue<int> q;
	q.push(s);
	dis[s]=1;
	while(q.size()){
		int u=q.front(); q.pop();
		for(int i=head[u];i;i=edge[i].nex){
			int v=edge[i].to;
			if(!dis[v] && edge[i].w){
				dis[v]=dis[u]+1;
				q.push(v);
			}
		}
	}
	return dis[t]!=0;
}

int dfs(int u,int minn){ // Dinic 求解最大流
	if(u==t)return minn;
	int detel=minn;
	for(int i=cur[u];i;i=edge[i].nex){
		cur[u]=i;
		int v=edge[i].to;
		if(dis[v]!=dis[u]+1 || !edge[i].w)continue;
		int d=dfs(v,min(detel,edge[i].w));
		detel-=d; 
		edge[i].w-=d; edge[i^1].w+=d;
		if(!detel)break;
	}
	return minn-detel;
}

int ans=0;

void solve(){
	while(bfs())ans-=dfs(s,inf);
	cout<<ans;
}

signed main(){
	YUANSHEN QIDONG
	cin>>m>>n>>k;
	for(int i=1;i<=m;i++){cin>>L[i]; Lq[i]=n-L[i];}
	for(int i=1;i<=n;i++){cin>>C[i]; Cq[i]=m-C[i];}
	for(int i=1;i<=k;i++){int x,y;cin>>x>>y;Lq[x]--,Cq[y]--;vi[x][y]=true;}
	s=m+n+1,t=s+1;
	/* 下面是建图 */
	for(int i=1;i<=m;i++)add(s,i,Lq[i]); // L_i:这行最多可以去掉士兵的个数
	for(int i=1;i<=n;i++)add(i+m,t,Cq[i]); // C_i:这列最多可以去掉士兵的个数
	for(int i=1;i<=m;i++){
		int sumh=0;
		for(int j=1;j<=n;j++)if(!vi[i][j])add(i,j+m,1),ans++,sumh++;
		if(sumh<L[i]){cout<<"JIONG!"; return 0;} //行无解
	}
	for(int i=1;i<=n;i++){
		int suml=0;
		for(int j=1;j<=m;j++)if(!vi[j][i])suml++;
		if(suml<C[i]){cout<<"JIONG!"; return 0;} //列无解
	}
	solve();
	return 0;
}
```
