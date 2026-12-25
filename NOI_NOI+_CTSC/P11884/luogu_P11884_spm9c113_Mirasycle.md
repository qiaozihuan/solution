第一次独立写出紫的交互题，开心。

首先这个问题肯定是不弱于给定你 $a$ 序列然后求解最优排列的。**于是先思考确定 $a$ 序列之后的做法。**

每个点都有一个唯一的选择面条种类，$i\to p_i$。

受到 [P8095 [USACO22JAN] Cereal 2 S](https://www.luogu.com.cn/problem/P8095) 的启发，对于任意一组对应关系 $p$，我们是必定可以构造出一组解的。

于是直接去求这个最优数字就行了，然后在这个过程中可以得到每个人选择拉面种类，据此构造排列。

求解最优数字是一个很显然的网络流模型，可以用最小费用最大流。左部点为所有人记为 $id1_i$，右部点为所有种类的面条记为 $id2_j$。

构图，$(s,id1_i,1,0)$，$(id2_i,t,1,0)$ 和 $(id1_i,id2_j,1,a_{i,j})$ 即可。其中前两个数字代表点的编号，后两个数字分别代表流量和边权。其中的流量限制保证了每个人都会选择一种不同的拉面，费用限制可以求出最小代价。

跑一遍网络流，根据每条边的流量情况可以得到每个人选择的拉面方案，$i\to p_i$。并且对于 $i$，求出所有面条喜爱程度的排名 $rk_{i,j}$，这个排序一下就行了。

如何构造方案呢？我用的是拓扑排序。

题目求的是吃面的顺序，我们考虑一个一个确定。能加入 $i$ 当且仅当所有排名高于 $p_i$ 的面都已经被之前的人所选择过了，那么 $i$ 再选择的时候就必然能选到 $p_i$。

于是我们连边 $(j+n,i)$，其中 $j$ 是 $rk_{i,j}<rk_{i,p_i}$ 的所有点。并且连边 $(i,p_i)$。这样子每次选完一个 $i$ 之后就代表解锁了一种面条的约束，一个点的的所有约束被解除之后就可以选这个点了。这完美符合拓扑排序的过程。

这样子我们就做完了 $a$ 存在情况的解答。

考虑如何对于隐藏的 $a$ 数组求解？其实就是随机一些排列，对于得到的位置填一下即可。我是先把所有数字当第一个填一下，然后剩余的次数都随机。

我 ` assert ` 了一下，肯定是填不满的。但是其实如果随机了很多次都没出现的组合 $(i,j)$，说明排名序列的特性使得这些 $(i,j)$ 本来就难出现，很难出现的位置组合在最优解中显露出来的概率也很小因此是成立的，也确实能通过所有数据。其实我交了三次正解，第一次是 WA 了一个点，后两次都是 AC。

注意一下细节就是没有被填到的位置不能在网络流中连边。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
typedef vector<int> vi;
typedef vector<pair<int,int> > vii;
const int maxn=1e3+10;
const int maxm=1e4+10;
const ll inf=1e15;
vector<int> find_order(int N);
vector<pair<int, int>> query(const vector<int>& order);
struct edge{
	int from,to,Next,flow,cost;
}edges[maxm<<1];
int n,tot=0,eid[maxn][maxn]; 
vector<int> p,ans; int vis2[maxn][maxn];
struct MCMF{
	int cnt,s,t; ll d[maxn],a[maxn];
	int p[maxn],vis[maxn],head[maxn];
	void init(){ cnt=1; memset(head,0,sizeof(head)); }
	void add(int u,int v,int w,int c){//w最大流量 c费用
		eid[u][v]=cnt+1;
		edges[++cnt]=(edge){u,v,head[u],w,c}; head[u]=cnt;
		edges[++cnt]=(edge){v,u,head[v],0,-c}; head[v]=cnt;
	}
	bool Bellman_Ford(int s,int t,int &flow,ll &cost){
		memset(vis,0,sizeof(vis));
		for(int i=1;i<=tot;i++) d[i]=inf;
		d[s]=0; vis[s]=1; a[s]=inf; p[s]=0;
		queue<int> q; q.push(s);
		while(!q.empty()){
			int u=q.front(); q.pop(); vis[u]=0;
			for(int i=head[u];i;i=edges[i].Next){
				edge& e=edges[i]; int v=edges[i].to;
				if(e.flow&&d[v]>d[u]+e.cost){
					d[v]=d[u]+e.cost; p[e.to]=i;
					a[v]=min(a[u],(ll)e.flow);
					if(!vis[v]){ q.push(v); vis[v]=1; }
				}
			}
		}
		if(d[t]==inf) return false;
		flow+=a[t]; cost+=d[t]*a[t]; int u=t;
		while(u!=s){
			edges[p[u]].flow-=a[t];
			edges[p[u]^1].flow+=a[t];
			u=edges[p[u]].from;
		}
		return true;
	}
	void solve(int s,int t){
		int flow=0; ll cost=0;
		while(Bellman_Ford(s,t,flow,cost));
	}
}mcmf;
int id1[maxn],id2[maxn],match[maxn],a[maxn][maxn],cur;
vector<int> rnk[maxn],G[maxn]; int deg[maxn];
bool cmp(int x,int y){ return a[cur][x]>a[cur][y]; }
void topo(){
	queue<int> q;
	for(int i=1;i<=2*n;i++)
		if(!deg[i]) q.push(i);
	while(!q.empty()){
		int u=q.front(); q.pop();
		if(u<=n) ans.pb(u-1);
		for(auto v:G[u]){
			--deg[v]; 
			if(!deg[v]) q.push(v);
		}
	}
}
void solve(){
	int s=++tot,t=++tot; mcmf.init();
	for(int i=1;i<=n;i++) id1[i]=++tot,mcmf.add(s,id1[i],1,0); 
	for(int i=1;i<=n;i++) id2[i]=++tot,mcmf.add(id2[i],t,1,0);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			if(vis2[i][j]) mcmf.add(id1[i],id2[j],1,-a[i][j]);
	mcmf.solve(s,t);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(!vis2[i][j]) continue;
			int e=eid[id1[i]][id2[j]]; rnk[i].pb(j);
			if(!edges[e].flow) match[i]=j;
		}
		cur=i; sort(rnk[i].begin(),rnk[i].end(),cmp);
	}
	for(int i=1;i<=n;i++)
		for(auto j:rnk[i]){
			if(match[i]==j){
				G[i].pb(j+n); deg[j+n]++; break;
			}else G[j+n].pb(i),deg[i]++;
		}
	topo();
}
void modify(vii res){
	for(int i=1;i<=n;i++){
		pair<int,int> z=res[i-1];
		a[i][z.fi+1]=z.se; vis2[i][z.fi+1]=1;
	}
}
vector<int> find_order(int nn){
	n=nn; srand((unsigned)time(0));
	for(int i=1;i<=n;i++){
		p.clear(); p.pb(i-1);
		for(int j=1;j<=n;j++) 
			if(j!=i) p.pb(j-1);
		modify(query(p));
	}
	for(int i=n+1;i<=750;i++){
		random_shuffle(p.begin(),p.end());
		modify(query(p));
	}
	solve(); return ans;
}
```
