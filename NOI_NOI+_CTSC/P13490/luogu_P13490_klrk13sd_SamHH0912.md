::::info[题意]

- 有一个 $N\times M$ 的网格，格子分为三类：蓝格子、白格子、未染色格子。需要将未染色格子染成蓝色或白色之一。
- 染完后，染色的得分按如下方式计算：
  - 初始得分为 $4\ \times$ 蓝色格子数。
  - 枚举每个蓝色格子，将得分减去其蓝色邻居数（网格外不算邻居）。一个格子的邻居是与该格子有公共边的格子。
- 求最后得分的最大值。
- $N,M\le 50$。

::::

::::info

- 考虑先把未染色格子都染成蓝色，不考虑所有蓝色格子的蓝色邻居……？

::::

::::success[正解]

根据提示，考虑最小割。

首先，原图是一个**网格图**，可以黑白间隔染色。这样，原图就变成了一个**二分图**的样子，每个点和其邻居一定在不同的部。左部点和源点 $s$ 连边，右部点和汇点 $t$ 连边。

初始收益为蓝色点和未染色节点个数和 $\times\ 4$。我们只需让损失的收益最小即可。

考虑按如下割边方式刻画染色方案：

- 如果一个点直接连到源点或汇点的边被割掉，则这个点被染成了白色，否则被染成了蓝色。特别地，已染成蓝色的点连到源点或汇点的边一定不能割，已染成白色的点连到源点或汇点的边一定被割掉。如果一个未染色点被染白，则会损失 $4$ 的收益。
- 如果有一条边连接两个蓝色节点，那么这两个点连到源点或汇点的边一定没有被割，故这条边一定需要被割，损失 $2$ 的收益（两边都要减）。

故该图的最小割就是最小损失收益。原始收益减去该值即为答案。

::::

::::success[AC Code]

由于 `BFS()` 初始化没有写 `dis[s]=0;` 获得了 $0$ 分的好成绩。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define LL long long

#define N 2507
#define N0 57
#define inf 1000007

struct E{int v,nxt,w,f;};
struct G{
	int n,cnt,s,t,head[N],cur[N];
	E edge[N<<5];
	inline void init(int _n){
		n=_n,cnt=1,s=_n-1,t=_n;
		for(int i=1;i<=n;i++) head[i]=0;
	}
	inline void AddE(int u,int v,int w){
		edge[++cnt]={v,head[u],w,0};
		head[u]=cnt;
	}
	int dis[N];
	inline bool BFS(){
		for(int i=1;i<=n;i++){
			if(i!=s) dis[i]=inf;
			cur[i]=head[i];
		}
		queue<int>q;
		dis[s]=0;q.push(s);
		while(!q.empty()){
			int u=q.front();q.pop();
			for(int i=head[u];i;i=edge[i].nxt){
				int v=edge[i].v;
				if(dis[v]==inf && edge[i].w>edge[i].f) dis[v]=dis[u]+1,q.push(v);
			}
		}
		return dis[t]<inf;
	}
	inline int dfs(int u,int flow){
		if(u==t||!flow) return flow;
		int res=0;
		for(int i=cur[u];i && flow!=res;i=edge[i].nxt){
			cur[u]=i;
			int v=edge[i].v,w=edge[i].w,f=edge[i].f;
			if(dis[v]==dis[u]+1 && w>f){
				int now=dfs(v,min(flow-res,w-f));
				res+=now,edge[i].f+=now,edge[i^1].f-=now;
			}
		}
		if(!res) dis[u]=inf;
		return res;
	}
	inline int Dinic(){
		int res=0;
		while(BFS()) res+=dfs(s,inf*1000);
		return res;
	}
}G;

int n,m;
inline int ID(int x,int y){return x*m+y+1;}
char s[N0][N0];

inline void solve(){
	cin>>n>>m;
	G.init(n*m+2);//图初始化
	for(int i=0;i<n;i++) cin>>s[i];
	int Ans0=0;
	for(int i=0;i<n;i++)
		for(int j=0;j<m;j++){
			int w=s[i][j]=='#'?inf:4;//能不能被割
			if(s[i][j]!='.'){//与源点或汇点的连边
				if(!((i+j)&1)) G.AddE(G.s,ID(i,j),w),G.AddE(ID(i,j),G.s,0);
				else G.AddE(ID(i,j),G.t,w),G.AddE(G.t,ID(i,j),0);
			}
			if(i<n-1){//与右边点的连边
				if(!((i+j)&1)) G.AddE(ID(i,j),ID(i+1,j),2),G.AddE(ID(i+1,j),ID(i,j),0);
				else G.AddE(ID(i+1,j),ID(i,j),2),G.AddE(ID(i,j),ID(i+1,j),0);
			}
			if(j<m-1){//与下边点的连边
				if(!((i+j)&1)) G.AddE(ID(i,j),ID(i,j+1),2),G.AddE(ID(i,j+1),ID(i,j),0);
				else G.AddE(ID(i,j+1),ID(i,j),2),G.AddE(ID(i,j),ID(i,j+1),0);
			}
			Ans0+=(s[i][j]!='.')*4;//初始收益
		}
	cout<<Ans0-G.Dinic()<<'\n';
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	
	int T;
	cin>>T;
	for(int i=1;i<=T;i++){
		cout<<"Case #"<<i<<": ";
		solve();
	}
	
	return 0;
}
```

::::
