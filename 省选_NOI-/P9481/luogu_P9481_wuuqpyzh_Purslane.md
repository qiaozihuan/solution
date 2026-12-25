# Solution

写一篇正经题解。感觉这题比去年 NOIp T3 简单的多，评蓝色是合理的。 /cf

考虑最友好的暴力是直接 Dijkstra。但是这样太慢了，每个点被跑了 $2^n-1$ 次最短路。我们应该先观察最终路径的性质。

我们设要求出 $\sum_{v=1}^{2^n-1} dis(u,v)$。对于 $u$ 到 $1$ 这条链上的 $v$，最短路肯定是树边。其他的点我们肯定要从 $u$ 一直往上爬到某个节点，然后从这条链上跳下来，然后尝试继续往上爬。注意，我们不可能再爬回链上，因为这样肯定会更劣。

考虑我们求出了 $u$（暂时不管是那种方法），如何求出 $u$ 的儿子 $h$ 的答案？对于 $h$ 子树外的点，我们不可能比 $u$ 求解的时候多走任何边，除了 $h$ 到 $u$。因此，我们记录 $h$ 子树外的在求解 $u$ 时的答案，再对所有**能到达的点**加上 $a_h$。不过我们多了一种选择：直接从 $h$ 跳下去。这样可能会对 $h$ 的子树产生影响。

我们先将 $h$ 子树中关于 $u$ 的最短路值加上 $a_h$，这是可能的最短路值。我们再令 $h$ 的最短路值为 $0$，再以 $h$ 子树节点构成的子图中跑 Dijkstra 暴力重构。看起来复杂度逆天，但实际上每个点最多被做 $n$ 次 Dijkstra。

这样我们知道，我们从 $1$ 开始递归求解的过程是：

1. 将所有点的 $dis$ 加上 $a_u$ 后令 $dis_u=0$。
2. 暴力对 $u$ 的子树跑 Dijkstra，求出 $u$ 子树内的答案，子树外的答案是在递归过程中下传的，并且还记录了有多少个点能到达。
3. 记录左子树中点的答案和点的数量，递归右子树求解；记录右子树中点的答案和点的数量，递归左子树求解。注意这个记录必须再两次递归之前先完成，否则最短路会被改变你还得花额外的空间记录。

总体复杂度为 $O(n^2(m+2^n))$，因为每个点被做一次 Dijkstra 对计算量的贡献是 $O((1+\deg) \log 2^n)=O(n(1+\deg))$，这样每条边每个点都要产生 $n^2$ 的贡献。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=(1<<18)+10,MOD=998244353,INF=0x3f3f3f3f3f3f3f3f;
int n,m,res,a[MAXN],dis[MAXN],vis[MAXN];
vector<pair<int,int>> G[MAXN];
#define lson (u<<1)
#define rson (u<<1|1)
struct Node {int u,dis;};
bool operator <(Node A,Node B) {return A.dis>B.dis;}
void add(int u,int v) {
	if(u>n) return ;
	dis[u]=dis[u]+v,vis[u]=0;
	if(dis[u]>INF) dis[u]=INF;
	add(lson,v),add(rson,v);
	return ;	
}
void insert(int u,priority_queue<Node>& q) {
	if(u>n) return ;
	q.push({u,dis[u]});
	insert(lson,q),insert(rson,q);
	return ;
}
void add_to_ans(int u,int& ans,int &out) {
	if(u>n) return ;
	if(dis[u]<INF) ans=(ans+dis[u])%MOD,out++;
	add_to_ans(lson,ans,out),add_to_ans(rson,ans,out);
	return ;	
}
void dfs(int u,int f,int out,int ans) { //ans 是目前已有子树外的答案 out 是目前已有子树外非零个数 
	ans=(ans+out*a[u]%MOD)%MOD;
	add(u,a[u]),dis[u]=0;
	priority_queue<Node> q;
	insert(u,q);
	while(!q.empty()) {
		int id=q.top().u; q.pop();
		if(vis[id]) continue; vis[id]=1;
		for(auto pr:G[id]) {
			int v=pr.first,w=pr.second;
			if(dis[id]+w<dis[v]) dis[v]=dis[id]+w,q.push({v,dis[v]});
		}
		int v=id>>1;
		if(v>=u) if(dis[id]+a[id]<dis[v]) dis[v]=dis[id]+a[id],q.push({v,dis[v]});	
	}
	int mzx; int tmpans=ans;
	add_to_ans(u,tmpans,mzx);
	res=(res+tmpans)%MOD;
	int lans=ans,rans=ans,lout=out+1,rout=out+1;
	if(lson>n) return ;
	add_to_ans(lson,lans,lout);
	add_to_ans(rson,rans,rout);
	dfs(lson,u,rout,rans);
	dfs(rson,u,lout,lans);
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	memset(dis,0x3f,sizeof(dis));
	cin>>n>>m,n=(1<<n)-1;
	ffor(i,2,n) cin>>a[i];
	ffor(i,1,m) {
		int u,v,w; cin>>u>>v>>w;
		G[u].push_back({v,w});	
	}
	dfs(1,0,0,0);
	cout<<res;
	return 0;
}

```
