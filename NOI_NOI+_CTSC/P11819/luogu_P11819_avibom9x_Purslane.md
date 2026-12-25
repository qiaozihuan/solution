# Solution

不要分析问题性质！不要分析问题性质！不要分析问题性质！

本题最难的地方是想到第二个 Floyd 是没啥非常好用的特殊结构的，要硬做。

设 $ok_{i,j}$ 为，第二种 Floyd 目前是否把 $(i,j)$ 算对了。

则转移是：

$$
ok_{i,j} = \bigcup_{k} ok_{i,k} ok_{k,j} \text{check}(i,k,j)
$$

其中 $\text{check}(i,j,k)$ 的含义是：是否有 $dis_{i,j} + dis_{j,k} = dis_{i,k}$。

考虑给定 $i$ 的时候，满足 $\text{check(i,k,j)}=1$ 的 $(k,j)$。可以用最短路图维护（做 $O(nm)$ 次大小为 $O(n)$ 的 `bitset` 运算，绰绰有余）

动态维护 $S_i = \{k \mid ok_{i,k} = 1\}$ 和 $T_i = \{k \mid ok_{k,i}=1 \}$ 即可。

无压力通过。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e3+10,INF=0x3f3f3f3f;
int n,m,ok[MAXN][MAXN],dis[MAXN][MAXN];
bitset<MAXN> chk[MAXN],s[MAXN],t[MAXN];
vector<pair<int,int>> G[MAXN],g[MAXN];
struct Node {int u,dis;};
bool operator <(Node A,Node B) {return A.dis>B.dis;}
int vis[MAXN],tdis[MAXN];
void solve(int u) {
	memset(vis,0,sizeof(vis)),memset(tdis,0x3f,sizeof(tdis));
	vis[u]=0,tdis[u]=0;
	priority_queue<Node> q;
	q.push({u,0});
	while(!q.empty()) {
		int u=q.top().u;
		q.pop();
		if(vis[u]) continue ;
		vis[u]=1;
		for(auto pr:G[u]) {
			int to=pr.first,w=pr.second;
			if(tdis[u]+w<tdis[to]) tdis[to]=tdis[u]+w,q.push({to,tdis[to]});
		}
	}
	ffor(i,1,n) dis[u][i]=tdis[i];
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,m) {
		int u,v,w;
		cin>>u>>v>>w,G[u].push_back({v,w}),g[v].push_back({u,w}); 
	}
	ffor(i,1,n) solve(i);
	ffor(u,1,n) ok[u][u]=s[u][u]=t[u][u]=1;
	ffor(u,1,n) for(auto pr:G[u]) if(dis[u][pr.first]==pr.second) ok[u][pr.first]=1,s[u][pr.first]=t[pr.first][u]=1;
	ffor(u,1,n) {
		ffor(i,1,n) chk[i].reset(),chk[i][i]=1;
		vector<pair<int,int>> st;
		ffor(v,1,n) st.push_back({dis[u][v],v});
		sort(st.begin(),st.end());
		ffor(id,1,n) {
			int v=st[id-1].second;
			for(auto pr:g[v]) if(dis[u][v]==dis[u][pr.first]+pr.second) chk[v]|=chk[pr.first];
		}
		ffor(v,1,n) if((s[u]&t[v]&chk[v]).count()) ok[u][v]=s[u][v]=t[v][u]=1;
	}
	int ans=0;
	ffor(i,1,n) ffor(j,1,n) if(dis[i][j]<INF&&!ok[i][j]) ans++;
	cout<<ans;
	return 0;
}
```
